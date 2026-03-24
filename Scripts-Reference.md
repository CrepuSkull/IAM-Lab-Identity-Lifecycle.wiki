# Scripts Reference

Documentation complète des 4 scripts du projet.

---

## joiner.ps1 — Provisionnement (Arrivée)

**Déclencheur :** `Status = "Active"` dans la source RH, sans date de fin renseignée.

### Paramètres

| Paramètre | Défaut | Description |
|-----------|--------|-------------|
| `-InputFile` | `../data/employees.csv` | Chemin vers la source RH |
| `-OutputFile` | `../output/joiner_YYYYMMDD_HHmm.ldif` | Fichier LDIF généré |
| `-LogFile` | `../logs/YYYY-MM-DD_HH-mm_joiner.log` | Trace d'exécution |
| `-DomainDN` | `DC=lab,DC=local` | DN de base du domaine |
| `-UserOU` | `OU=Users` | OU de destination des comptes |

### Ce que le script fait

1. Charge et valide la source RH (champs obligatoires : `FirstName`, `LastName`, `Department`)
2. Construit le `sAMAccountName` : initiale prénom + nom, nettoyé des caractères spéciaux
3. Génère le bloc LDIF de création du compte avec tous les attributs standards
4. Affecte l'utilisateur au groupe RBAC correspondant à son département (`GRP_[DEPT]_USERS`)
5. Écrit le log horodaté à chaque entrée traitée

### Sortie LDIF — exemple

```ldif
# Joiner : Jean Dupont (E001) — Comptable / Finance
dn: CN=Jean Dupont,OU=Users,DC=lab,DC=local
changetype: add
objectClass: user
cn: Jean Dupont
sAMAccountName: jdupont
userPrincipalName: jdupont@lab.local
department: Finance
title: Comptable
employeeID: E001
userAccountControl: 512

dn: CN=GRP_FINANCE_USERS,OU=Groups,DC=lab,DC=local
changetype: modify
add: member
member: CN=Jean Dupont,OU=Users,DC=lab,DC=local
```

### Points de contrôle

- ✅ Validation des champs obligatoires avant traitement
- ✅ Log `WARN` pour chaque entrée ignorée (champ manquant)
- ✅ Résumé final : nombre traités / erreurs
- ✅ Idempotent : peut être rejoué sans effet de bord sur l'AD

---

## mover.ps1 — Mutation (Changement de rôle / département)

**Déclencheur :** `Status = "Mover"` dans la source RH.

### Paramètres

| Paramètre | Défaut | Description |
|-----------|--------|-------------|
| `-InputFile` | `../data/employees.csv` | Source RH courante |
| `-PreviousSnapshot` | `../data/employees_previous.csv` | Snapshot avant mutation (pour l'ancien groupe) |
| `-OutputFile` | `../output/mover_YYYYMMDD_HHmm.ldif` | LDIF généré |
| `-LogFile` | `../logs/..._mover.log` | Trace |

### Principe — Moindre privilège garanti

```
Étape 1 : Mise à jour des attributs (département, titre, localisation)
Étape 2 : Suppression de l'ANCIEN groupe  ← critique
Étape 3 : Ajout dans le NOUVEAU groupe
```

L'étape 2 est volontairement avant l'étape 3.  
**Une mutation ne doit jamais laisser un utilisateur membre de deux groupes métier simultanément.**

### Gestion du snapshot

Si `employees_previous.csv` est présent, le script récupère l'ancien département pour générer la suppression de groupe correcte.  
Si absent : le LDIF indique `[ANCIEN_DEPT_INCONNU]` — à compléter manuellement.

> **Bonne pratique :** après chaque traitement Mover, le script copie automatiquement la source courante en snapshot (`employees_previous.csv`) pour le prochain cycle.

---

## leaver.ps1 — Déprovisionnement (Départ)

**Déclencheur :** `Status = "Terminated"` ou `"Inactive"`.

### Paramètres

| Paramètre | Défaut | Description |
|-----------|--------|-------------|
| `-InputFile` | `../data/employees.csv` | Source RH |
| `-OutputFile` | `../output/leaver_YYYYMMDD_HHmm.ldif` | LDIF généré |
| `-ReportFile` | `../output/leaver_report_YYYYMMDD_HHmm.csv` | Rapport d'audit |
| `-LogFile` | `../logs/..._leaver.log` | Trace |
| `-RetentionDays` | `90` | Durée de quarantaine avant suppression définitive |

### Séquence de déprovisionnement en 4 étapes

```
1. Désactivation immédiate        → userAccountControl: 514
2. Révocation de tous les groupes → delete: member sur chaque groupe
3. Déplacement en quarantaine     → OU=Quarantine (rétention 90 jours)
4. Rapport CSV de clôture         → preuve d'audit exploitable
```

### Rapport CSV généré — colonnes

| Colonne | Contenu |
|---------|---------|
| `EmployeeID` | Identifiant RH |
| `FullName` | Nom complet |
| `SamAccountName` | Login AD |
| `Department` | Département au moment du départ |
| `EndDate` | Date de fin contractuelle |
| `DeactivationDate` | Date d'exécution du script |
| `PlannedDeletion` | Date de suppression définitive (J+90) |
| `Groups_Revoked` | Groupes révoqués |
| `Operator` | Compte ayant exécuté le script |

> ⚠️ **Alerte systématique en fin de log :**  
> `ACTION REQUISE : Vérifier les accès sur systèmes non-AD (VPN, SaaS, badges)`  
> Le LDIF ne couvre que l'AD — les accès hors-AD doivent être traités manuellement.

---

## audit-orphaned.ps1 — Diagnostic Flash IAM

Script de détection continue des dérives. Peut être planifié (tâche mensuelle recommandée).

### Paramètres

| Paramètre | Défaut | Description |
|-----------|--------|-------------|
| `-HRSourceFile` | `../data/employees.csv` | Source RH (référence) |
| `-ADSnapshotFile` | `../data/ad_snapshot.csv` | Export AD à analyser |
| `-ReportFile` | `../output/audit_orphaned_...csv` | Rapport CSV |
| `-SummaryFile` | `../output/audit_summary_...txt` | Résumé exécutif |
| `-InactivityDays` | `90` | Seuil inactivité |

### 3 catégories de risque détectées

| Risque | Niveau | Détection |
|--------|--------|-----------|
| Compte sans EmployeeID dans l'AD | HIGH | Rapprochement AD/RH |
| EmployeeID absent de la source RH | HIGH | Rapprochement AD/RH |
| Compte actif mais statut RH ≠ Active | HIGH | Comparaison Status |
| Inactif depuis N jours | MEDIUM | LastLogonDate |
| Aucun groupe d'appartenance | LOW | MemberOf vide |

### Résumé exécutif — exemple de sortie

```
╔══════════════════════════════════════════════════════════════════╗
║           RAPPORT AUDIT FLASH IAM — 24/03/2026 10:15            ║
╠══════════════════════════════════════════════════════════════════╣
║  Comptes AD analysés       : 12                                 ║
║  Anomalies détectées       : 4                                  ║
╠══════════════════════════════════════════════════════════════════╣
║  ⚠  RISQUE ÉLEVÉ  (HIGH)   : 2                                  ║
║  ⚡  RISQUE MOYEN (MEDIUM) : 1                                   ║
║  ℹ  RISQUE FAIBLE (LOW)    : 1                                   ║
╚══════════════════════════════════════════════════════════════════╝
```

### Mode production (AD réel)

En environnement réel, remplacer le bloc de données simulées par :

```powershell
# Requiert RSAT — module ActiveDirectory
Get-ADUser -Filter * -Properties LastLogonDate, MemberOf, EmployeeID |
    Export-Csv -Path "../data/ad_snapshot.csv" -NoTypeInformation -Encoding UTF8

.\audit-orphaned.ps1 -ADSnapshotFile "../data/ad_snapshot.csv"
```

---

*[← Retour à l'accueil](Home) · [Use Cases →](Use-Cases)*
