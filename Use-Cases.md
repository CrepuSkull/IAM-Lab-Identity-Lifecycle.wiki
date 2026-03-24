# Use Cases — Scénarios réels

Cette page illustre comment le lab répond à des situations concrètes rencontrées en mission.

---

## Scénario 1 — Onboarding d'un nouvel employé

**Contexte :** Marie Leclerc rejoint le département Finance le 3 avril.  
Le service RH met à jour le fichier `employees.csv`.

**Action :**
```powershell
.\scripts\joiner.ps1
```

**Ce qui se passe :**
1. Le script détecte `Status = "Active"` sans `EndDate` pour Marie Leclerc
2. Génère le LDIF de création : compte `mleclerc@lab.local`, département Finance
3. Affecte automatiquement à `GRP_FINANCE_USERS` (moindre privilège)
4. Log : `[OK] Joiner traité : Marie Leclerc (mleclerc) → GRP_FINANCE_USERS`

**Livrable :** `output/joiner_20260403_0900.ldif` — à appliquer sur l'AD

---

## Scénario 2 — Mutation département → département

**Contexte :** Claire Bernard passe de Finance à IT (promotion interne).  
RH change son `Status` en `"Mover"` et met à jour `Department = "IT"`.

**Action :**
```powershell
.\scripts\mover.ps1
```

**Ce qui se passe (dans l'ordre) :**
1. Mise à jour des attributs AD : département, titre, localisation
2. **Suppression de `GRP_FINANCE_USERS`** — l'accès Finance est révoqué
3. **Ajout dans `GRP_IT_USERS`** — accès IT accordé
4. Log : `[OK] Mover traité : Claire Bernard | FINANCE → IT | Rôle : Analyste IT`

> **Pourquoi l'ordre est critique :**  
> Si on ajoute d'abord le nouveau groupe puis supprime l'ancien, il existe une fenêtre  
> où Claire a accès aux deux départements. Dans un contexte Finance/RH, c'est une violation SoD.

---

## Scénario 3 — Départ d'un collaborateur

**Contexte :** Nadia Fontaine quitte l'entreprise le 31 décembre.  
RH passe son `Status` en `"Terminated"` avec `EndDate = 2024-12-31`.

**Action :**
```powershell
.\scripts\leaver.ps1
```

**Ce qui se passe :**
1. Désactivation immédiate du compte (`userAccountControl: 514`)
2. Révocation du groupe `GRP_MARKETING_USERS`
3. Déplacement vers `OU=Quarantine` (rétention 90 jours)
4. Génération du rapport CSV de clôture

**Rapport généré — extrait :**
```
EmployeeID    : E006
FullName      : Nadia Fontaine
SamAccountName: nfontaine
DeactivationDate: 2024-12-31
PlannedDeletion : 2025-03-31
Groups_Revoked  : GRP_MARKETING_USERS
```

**Ce que l'auditeur voit :** une preuve documentée, horodatée, avec opérateur, date de clôture et date de suppression planifiée. Réponse immédiate à la question *"Comment prouvez-vous que les accès sont révoqués au départ ?"*

---

## Scénario 4 — Audit Flash avant audit ISO 27001

**Contexte :** un audit externe est planifié dans 3 semaines.  
Le DSI veut connaître l'état réel du référentiel avant la venue de l'auditeur.

**Action :**
```powershell
.\scripts\audit-orphaned.ps1
```

**Ce qui se passe :**
- Rapprochement de l'AD avec la source RH
- Détection de 4 anomalies sur 47 comptes analysés

**Rapport :**
```
smoreau      [HIGH]   — Aucun EmployeeID — compte non traçable RH
ancien.admin [HIGH]   — Inactif depuis 200 jours | PasswordNeverExpires
pduval       [MEDIUM] — Inactif depuis 95 jours
stagiaireX   [LOW]    — Aucun groupe d'appartenance
```

**Actions correctives avant l'audit :**
- `smoreau` et `ancien.admin` → traitement immédiat via `leaver.ps1`
- `pduval` → vérification avec RH, puis leaver ou réactivation documentée
- `stagiaireX` → affectation à un groupe RBAC ou désactivation

**Ce que l'auditeur voit :** pas des failles — une organisation qui a identifié ses dérives, les a documentées, et les a traitées avant même sa visite. C'est la posture de conformité continue.

---

## Scénario 5 — Retour d'expérience VM Buildings Solutions

> *Ce scénario documente une situation réelle rencontrée en mission (08/2020–05/2023).*

**Contexte :** migration AD → Entra ID sur 300+ identités.  
Avant de lancer Azure AD Connect, audit du référentiel existant.

**Problèmes détectés :**
- 23 comptes d'anciens collaborateurs toujours actifs (Leavers non traités)
- 8 comptes sans EmployeeID (comptes de test, stagiaires non documentés)
- 4 comptes avec `PasswordNeverExpires` dont 2 dans des groupes admin

**Actions :**
1. Désactivation des 23 Leavers + mise en quarantaine
2. Rapprochement des 8 comptes orphelins avec RH → 6 désactivés, 2 régularisés
3. Suppression des comptes admin de leur groupe, refactoring avec comptes séparés
4. Mise en place des politiques d'accès conditionnel post-migration

**Résultat :** AD propre → migration sans transfert de dette vers Entra ID.  
→ Voir [iam-foundation-lab / 2_azure_ad_path](https://github.com/CrepuSkull/iam-foundation-lab) pour les détails de la migration.

---

*[← Scripts Reference](Scripts-Reference) · [Compliance Mapping →](Compliance-Mapping)*
