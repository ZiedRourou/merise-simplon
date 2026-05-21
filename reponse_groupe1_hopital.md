# Sujet Groupe 1 — Gestion d'un hôpital
**Modélisation des données · Merise**

Zied - Thomas - Mounir - Willyam 
---

## 1. Dictionnaire des données

| Code mnémonique | Désignation | Type | Taille |
|---|---|---|---|
| `matricule` | Identifiant du personnel médical | AN | — |
| `nom_pm` | Nom du personnel médical | A | 30 |
| `prenom_pm` | Prénom du personnel médical | A | 30 |
| `date_embauche_pm` | Date d'embauche du personnel | Date | 10 |
| `num_tel_pm` | Numéro de téléphone du personnel | AN | 15 |
| `num_ordre_national_m` | Numéro d'identifiant du médecin | AN | — |
| `nom_specialite_m` | Nom de la spécialité exercée par le médecin | A | 30 |
| `grade_i` | Grade infirmier | A | 30 |
| `prime_i` | Prime d'astreinte infirmier | N | — |
| `nom_grade_i` | Nom du grade de l'infirmier | A | 30 |
| `code_s` | Code identifiant du service | AN | — |
| `nom_s` | Nom du service | A | 30 |
| `localisation_batiment_s` | Localisation du bâtiment | AN | 2 |
| `localisation_etage_s` | Localisation de l'étage | N | 3 |
| `nbr_lit_s` | Nombre de lits du service | N | 3 |
| `num_p` | Numéro du patient | AN | — |
| `nom_p` | Nom du patient | A | 30 |
| `prenom_p` | Prénom du patient | A | 30 |
| `date_naissance_p` | Date de naissance du patient | Date | 10 |
| `num_secu_p` | Numéro de sécurité sociale du patient | AN | 14 |
| `date_entree_p` | Date d'entrée du patient (hospitalisation) | Date | 10 |
| `date_sortie_p` | Date de sortie du patient (hospitalisation) | Date | 10 |
| `motif_p` | Motif d'hospitalisation | A | 1 000 |
| `date_heure_c` | Date et heure de la consultation | Date | 10 |
| `diag_c` | Diagnostic à la fin de la consultation | A | 1 000 |
| `code_medic` | Code du médicament | AN | — |
| `dci_medic` | Dénomination commune internationale du médicament | A | 100 |
| `dosage_medic` | Dosage du médicament (en mg) | N | 5 |
| `forme_medic` | Forme du médicament | A | 30 |
| `posologie_dose` | Posologie — dosage | AN | 50 |
| `posologie_frequence` | Posologie — fréquence | N | 3 |
| `duree_prescrip` | Durée de la prescription (en jours) | N | 3 |

---

## 2. MCD 

![img.png](img.png)
### Entités et attributs

**personnel_medical**
- `matricule` *(identifiant)*
- nom, prénom, date_embauche, num_tel

**medecin** *(spécialisation de personnel_medical — XT)*
- `num_ordre_national`

**infirmier** *(spécialisation de personnel_medical — XT)*
- *(attributs portés via grade et prime)*

**grade**
- `nom` *(identifiant)*

**prime**
- `id` *(identifiant)*
- valeur, date

**service**
- `code` *(identifiant)*
- nom, batiment, etage, nombre_lit

**patient**
- `numero` *(identifiant)*
- nom, prénom, date_naissance, numero_securite_sociale

**consultation**
- `id` *(identifiant)*
- diagnostic, date_heure

**medicament**
- `code` *(identifiant)*
- dci, dosage, forme

**specialite**
- `nom` *(identifiant)*

### Associations

| Association | Entités liées | Cardinalités | Attributs portés |
|---|---|---|---|
| **AFFECTER** | infirmier — service | 1,n — 1,n | — |
| **SUPERVISER** | service — medecin | 1,1 — 0,1 | — |
| **HOSPITALISER** | patient — service | 1,n — 0,n | date_entree, date_sortie, motif |
| **CONSULTER** | medecin — patient — consultation | 1,n — 1,n — *(ternaire)* | — |
| **PRESCRIR** | consultation — medicament | 0,n — 0,n | dose, frequence, duree |
| **POSSEDER** | medecin — specialite | 1,n — 0,n | — |
| **AVOIR** | infirmier — grade | 1,1 — 0,n | — |
| **RECEVOIR** | infirmier — prime | 0,n — 0,n | — |

---

## 3. MLD 

![img_1.png](img_1.png)

---

## 4. Analyse de normalisation (3FN / BCNF)

### 1FN -> Première forme normale
Toutes les tables ne contiennent que des valeurs atomiques, les spécialités des médecins sont dans une table dédiée (`POSSEDER`).

### 2FN -> Deuxième forme normale
- Dans `HOSPITALISER`, `motif` et `date_sortie` dépendent bien du triplet `(numero_patient, code_service, date_entree)`. 
- Dans `PRESCRIR`, `dose`, `frequence`, `duree` dépendent bien du couple `(code_medicament, id_consultation)`. 

### 3FN -> Troisième forme normale
Aucune dépendance transitive identifiée  :
- Dans `service`, `#matricule_personnel_medical` (médecin chef) est une FK directe, pas une dépendance transitive. 
- Dans `infirmier`, `#nom_grade` est une FK vers `grade`, ce qui est correct. 

### BCNF
Toutes les dépendances fonctionnelles ont pour déterminant une super-clé. 

Le MLD est en 3FN et en BCNF. Aucune correction nécessaire.

---

## 5. Extrait MPD — SQL DDL
(Fait avec looping)
```sql


CREATE TABLE personnel_medical (
    matricule       VARCHAR(20)  PRIMARY KEY,
    nom             VARCHAR(30)  NOT NULL,
    prenom          VARCHAR(30)  NOT NULL,
    date_embauche   DATE         NOT NULL,
    num_tel         VARCHAR(15)
);

CREATE TABLE medecin (
    matricule_personnel_medical  VARCHAR(20)  PRIMARY KEY,
    num_ordre_national           VARCHAR(20)  NOT NULL UNIQUE,
    CONSTRAINT fk_medecin_pm
        FOREIGN KEY (matricule_personnel_medical)
        REFERENCES personnel_medical(matricule)
        ON DELETE CASCADE
);

CREATE TABLE service (
    code            VARCHAR(10)  PRIMARY KEY,
    nom             VARCHAR(30)  NOT NULL,
    batiment        VARCHAR(2)   NOT NULL,
    etage           INTEGER      NOT NULL,
    nombre_lit      INTEGER      NOT NULL CHECK (nombre_lit > 0),
    matricule_chef  VARCHAR(20)  UNIQUE,   -- un seul médecin chef par service
    CONSTRAINT fk_service_chef
        FOREIGN KEY (matricule_chef)
        REFERENCES medecin(matricule_personnel_medical)
        ON DELETE SET NULL
);

CREATE TABLE patient (
    numero                  VARCHAR(20)  PRIMARY KEY,
    nom                     VARCHAR(30)  NOT NULL,
    prenom                  VARCHAR(30)  NOT NULL,
    date_naissance          DATE         NOT NULL,
    numero_securite_sociale VARCHAR(14)  NOT NULL UNIQUE
);

CREATE TABLE hospitaliser (
    numero_patient  VARCHAR(20)  NOT NULL,
    code_service    VARCHAR(10)  NOT NULL,
    date_entree     DATE         NOT NULL,
    date_sortie     DATE,
    motif           TEXT,
    CONSTRAINT pk_hospitaliser
        PRIMARY KEY (numero_patient, code_service, date_entree),
    CONSTRAINT fk_hosp_patient
        FOREIGN KEY (numero_patient)
        REFERENCES patient(numero),
    CONSTRAINT fk_hosp_service
        FOREIGN KEY (code_service)
        REFERENCES service(code),
    CONSTRAINT chk_dates
        CHECK (date_sortie IS NULL OR date_sortie >= date_entree)
);
```

---

## Remarques et points de réflexion

- **Spécialités du médecin** : une simple propriété texte ne suffit pas car un médecin peut en avoir plusieurs. On crée l'entité `specialite` et l'association `POSSEDER` (table de liaison en MLD).
- **Prescription** : une association binaire patient–médicament est insuffisante. Il faut inclure le médecin prescripteur et rattacher la prescription à une consultation précise pour tracer l'historique complet. D'où l'association ternaire `PRESCRIR` liée à `consultation`.
- **Consultation vs Prescription** : la consultation génère un diagnostic ; elle *peut* déboucher sur des prescriptions. Elles sont liées : `PRESCRIR` porte une FK vers `consultation`.
- **Historisation des hospitalisations** : en MCD, `HOSPITALISER` est une association porteuse avec `date_entree` comme discriminant. En MLD, la clé primaire composite `(numero_patient, code_service, date_entree)` permet de conserver plusieurs séjours pour un même patient dans un même service.
- **Médecin chef** : la contrainte CIF sur `SUPERVISER` (cardinalité 0,1 côté médecin) se traduit en MLD par un attribut `matricule_chef UNIQUE` dans la table `service`. La contrainte `UNIQUE` garantit qu'un médecin ne dirige qu'un seul service.
