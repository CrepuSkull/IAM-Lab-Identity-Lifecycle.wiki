Welcome to the IAM-Lab-Identity-Lifecycle wiki!

# IAM-Lab — Identity Lifecycle · Wiki

Bienvenue dans le wiki du projet **IAM-Lab-Identity-Lifecycle**.  
Ce wiki documente l'architecture, les scripts, les cas d'usage et le mapping de conformité.

---

## Navigation

| Page | Contenu |
|------|---------|
| **[Scripts Reference](Scripts-Reference)** | Documentation détaillée de chaque script (paramètres, sorties, exemples) |
| **[Use Cases](Use-Cases)** | Scénarios réels : onboarding, mutation, départ, audit flash |
| **[Compliance Mapping](Compliance-Mapping)** | Correspondance ISO 27001:2022 / NIST SP 800-53 / FINMA / CSSF |

---

## Vue d'ensemble

Ce lab automatise le **cycle de vie des identités (JML)** depuis une source RH autoritaire.  
Il couvre les trois phases critiques de toute politique IAM :

```
JOINER  →  Provisionnement automatisé à l'arrivée
MOVER   →  Mutation sans accumulation de droits
LEAVER  →  Déprovisionnement sécurisé avec preuve d'audit
            +
AUDIT   →  Détection continue des dérives (orphelins, inactifs, hors-RBAC)
```

---

## Architecture

```
data/
  employees.csv          ← Source RH autoritaire (seule source de vérité)
       │
       ▼
scripts/
  joiner.ps1             ← Status = "Active" (nouveau)
  mover.ps1              ← Status = "Mover"
  leaver.ps1             ← Status = "Terminated" | "Inactive"
  audit-orphaned.ps1     ← Rapprochement AD / RH (détection dérives)
       │
       ▼
output/                  ← Fichiers LDIF + rapports CSV horodatés
logs/                    ← Traces d'exécution (preuve d'audit)
docs/
  rbac-matrix.md         ← Modèle RBAC par département + matrice SoD
  compliance-mapping.md  ← Correspondance référentiels
```

---

## Principes de conception

### 1. Source unique de vérité
Le fichier `employees.csv` est la seule source autoritaire.  
**Aucun compte ne peut exister dans l'AD sans entrée RH valide.**  
Tout compte sans correspondance RH est détecté comme orphelin par `audit-orphaned.ps1`.

### 2. Moindre privilège systématique
Chaque utilisateur reçoit uniquement les droits du groupe correspondant à son département et rôle.  
Le script `mover.ps1` supprime l'ancien groupe **avant** d'ajouter le nouveau — aucune accumulation possible.

### 3. Traçabilité de chaque opération
Chaque exécution de script génère :
- Un fichier **LDIF horodaté** dans `output/` (opérations à appliquer)
- Un **log horodaté** dans `logs/` (trace d'exécution avec niveau INFO/OK/WARN/HIGH)
- Un **rapport CSV** pour le leaver et l'audit (preuve exploitable par l'auditeur)

### 4. Idempotence
Les scripts peuvent être rejoués sans créer de doublons ni d'effets de bord.

---

## Démarrage rapide

```powershell
# Cloner le repo
git clone https://github.com/CrepuSkull/IAM-Lab-Identity-Lifecycle.git
cd IAM-Lab-Identity-Lifecycle

# Provisionnement nouveaux arrivants
.\scripts\joiner.ps1

# Mutation
.\scripts\mover.ps1

# Déprovisionnement
.\scripts\leaver.ps1

# Audit comptes orphelins / inactifs
.\scripts\audit-orphaned.ps1
```

Prérequis : PowerShell 5.1+ (Windows) ou PowerShell 7+ (cross-platform).  
Aucune dépendance externe. Fonctionne sans Active Directory (mode simulé intégré).

---

## Lien avec iam-foundation-lab

Ce repo couvre la **couche opérationnelle** (automatisation JML quotidienne).  
[iam-foundation-lab](https://github.com/CrepuSkull/iam-foundation-lab) couvre la **couche architecture** (audit AD, migration Entra ID, fédération).

| Besoin | Repo |
|--------|------|
| Automatiser les arrivées / départs | **IAM-Lab-Identity-Lifecycle** |
| Auditer un AD hérité avant migration | iam-foundation-lab |
| Migrer vers Microsoft Entra ID | iam-foundation-lab |
| Mettre en place des politiques Zero Trust | iam-foundation-lab |

---

*Auteur : Arnaud MONTCHO — Consultant IAM/IGA — [github.com/CrepuSkull](https://github.com/CrepuSkull)*
