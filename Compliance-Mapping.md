# Compliance Mapping

Correspondance entre les contrôles implémentés dans ce lab et les référentiels de conformité.

---

## ISO 27001:2022 — Domaine A.5 / A.8

| Contrôle ISO | Intitulé | Implémentation dans ce lab |
|-------------|----------|---------------------------|
| **A.5.3** | Séparation des tâches | Matrice SoD dans `docs/rbac-matrix.md` — conflits de droits documentés et détectés |
| **A.5.15** | Contrôle d'accès | Modèle RBAC par département — attribution au groupe minimum requis |
| **A.5.16** | Gestion des identités | `employees.csv` comme source unique de vérité — aucun compte sans identité RH |
| **A.5.18** | Droits d'accès | Cycle JML complet : `joiner.ps1` / `mover.ps1` / `leaver.ps1` |
| **A.5.33** | Protection des enregistrements | Quarantaine 90 jours avant suppression — logs horodatés conservés |
| **A.8.2** | Droits d'accès privilégiés | Moindre privilège appliqué à l'attribution — révocation systématique à la mutation et au départ |
| **A.8.15** | Journalisation | Logs horodatés générés à chaque exécution avec niveau et opérateur |

---

## NIST SP 800-53 Rev. 5

| Contrôle NIST | Intitulé | Script concerné |
|--------------|----------|-----------------|
| **AC-2** | Account Management | `joiner.ps1`, `mover.ps1`, `leaver.ps1` |
| **AC-2(3)** | Disable Inactive Accounts | `audit-orphaned.ps1` — détection et alerte |
| **AC-2(4)** | Automated Audit Actions | `audit-orphaned.ps1` — rapport automatique |
| **AC-5** | Separation of Duties | `docs/rbac-matrix.md` — matrice SoD |
| **AC-6** | Least Privilege | Modèle RBAC — groupe minimum à l'attribution |
| **AU-2** | Event Logging | Logs horodatés sur tous les scripts |
| **AU-11** | Audit Record Retention | Quarantaine 90 jours — rapport CSV de clôture |
| **AU-12** | Audit Record Generation | Chaque opération LDIF tracée avec timestamp et opérateur |

---

## Pertinence marchés FR / CH / LU

### France — Conformité générale
- **RGPD Art. 32** : mesures techniques de protection des données — la gestion des accès et la suppression des comptes orphelins réduisent la surface d'exposition des données personnelles
- **LPM / RGS** (OIV/OSE) : traçabilité des accès aux systèmes critiques — logs et rapports CSV répondent directement à cette exigence

### Suisse — FINMA
- **FINMA Circ. 2023/1 §32** : gestion des droits d'accès des utilisateurs — le cycle JML automatisé couvre cette exigence
- **FINMA Circ. 2023/1 §38** : révocation immédiate des accès en cas de départ — `leaver.ps1` avec rapport de clôture
- **nLPD** (nouvelle LPD) : contrôle des accès aux données personnelles

### Luxembourg — CSSF / DORA
- **CSSF Circular 22/806 §6.3** : gestion des identités et des accès dans les entités financières
- **DORA Art. 9** : gestion des accès dans les infrastructures TIC critiques — revues d'accès périodiques via `audit-orphaned.ps1`
- **DORA Art. 15** : journalisation des activités liées aux accès

---

## Questions d'audit — Réponses immédiates

| Question de l'auditeur | Votre réponse + preuve |
|------------------------|----------------------|
| *"Comment prouvez-vous qu'un départ entraîne la révocation des accès ?"* | Rapport CSV `leaver_report_*.csv` — désactivation, groupes révoqués, date, opérateur |
| *"Comment identifiez-vous les comptes orphelins ?"* | `audit-orphaned.ps1` — rapport mensuel avec classification HIGH/MEDIUM/LOW |
| *"Qui a accès à quoi et pourquoi ?"* | `docs/rbac-matrix.md` — modèle RBAC documenté par département |
| *"Existe-t-il des conflits de droits ?"* | Matrice SoD dans `docs/rbac-matrix.md` — conflits identifiés et contrôles documentés |
| *"Vos comptes admin sont-ils correctement séparés ?"* | SoD : comptes `a-prenom.nom` distincts des comptes standards — documenté |
| *"Pouvez-vous prouver qui a exécuté quelle opération IAM ?"* | Logs horodatés dans `logs/` — champ `Operator` dans chaque rapport |

---

*[← Use Cases](Use-Cases) · [Retour à l'accueil](Home)*
