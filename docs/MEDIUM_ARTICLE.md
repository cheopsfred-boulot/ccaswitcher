# CCSwitch : Gérer plusieurs comptes Claude Code sous Windows

## L'histoire d'un portage PowerShell

> Comment adapter un outil bash pour l'écosystème Windows, tout en préservant sa simplicité et son élégance

---

## 🎯 Le problème

Si vous utilisez Claude Code au quotidien, vous avez peut-être plusieurs comptes : un compte professionnel, un compte personnel, peut-être un compte pour vos projets open source. Basculer entre ces comptes nécessite traditionnellement de se déconnecter et se reconnecter manuellement à chaque fois — une opération fastidieuse qui brise votre flux de travail.

Sur macOS et Linux, la communauté a déjà résolu ce problème avec [cc-account-switcher](https://github.com/ming86/cc-account-switcher) de ming86, un script bash élégant qui gère cette rotation automatiquement. Mais qu'en est-il des utilisateurs Windows ?

C'est là qu'intervient **CCSwitch** : une adaptation PowerShell native pour Windows qui apporte cette même simplicité aux développeurs sous Windows 10/11.

---

## 💡 La genèse du projet

L'idée était simple : transposer la logique du script bash original en PowerShell, tout en respectant les spécificités de l'écosystème Windows. Pas de WSL, pas de Cygwin — juste PowerShell pur, l'outil que chaque machine Windows possède déjà.

### Les principes directeurs

1. **Native Windows** : Utiliser PowerShell 5.1+ (inclus par défaut)
2. **100% local** : Aucun service cloud, tout reste sur votre machine
3. **Simplicité** : Une seule commande pour basculer entre comptes
4. **Préservation** : Vos paramètres, thèmes, et préférences ne changent jamais

---

## 🏗️ Architecture : Comment ça marche ?

### Vue d'ensemble

Claude Code stocke deux types d'informations essentielles :

1. **Configuration générale** : `~/.claude.json`
   - Compte actif (`oauthAccount`)
   - Paramètres utilisateur (thème, préférences)
   - Serveurs MCP configurés
   - Historique des projets

2. **Credentials d'authentification** : `~/.claude/.credentials.json`
   - Access tokens OAuth
   - Refresh tokens
   - Dates d'expiration

CCSwitch exploite cette architecture pour effectuer des basculements chirurgicaux.

### Le mécanisme de switch

```
┌─────────────────────────────────────────────────────────┐
│  1. SAUVEGARDE DU COMPTE ACTUEL                         │
│     • Lire ~/.claude/.credentials.json                  │
│     • Lire ~/.claude.json (section oauthAccount)        │
│     • Sauvegarder dans ~/.claude-switch-backup/         │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  2. RESTAURATION DU COMPTE CIBLE                        │
│     • Charger credentials du compte cible               │
│     • Charger config du compte cible                    │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  3. APPLICATION DES CHANGEMENTS                         │
│     • Remplacer ~/.claude/.credentials.json             │
│     • Merger oauthAccount dans ~/.claude.json           │
│       (sans toucher aux autres paramètres !)            │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  4. MISE À JOUR DE L'ÉTAT                               │
│     • Mettre à jour sequence.json                       │
│     • activeAccountNumber = compte cible                │
└─────────────────────────────────────────────────────────┘
```

### Pourquoi "merger" au lieu de "remplacer" ?

**Question clé** : Pourquoi ne pas simplement remplacer tout le fichier `.claude.json` ?

**Réponse** : Parce que ce fichier contient bien plus que l'identité du compte :

```json
{
  "oauthAccount": {
    "accountUuid": "...",     // ← Ce qu'on veut changer
    "emailAddress": "...",    // ← Ce qu'on veut changer
    "organizationUuid": "..." // ← Ce qu'on veut changer
  },
  "mcpServers": { ... },      // ← On veut GARDER
  "projects": { ... },        // ← On veut GARDER
  "theme": "dark",            // ← On veut GARDER
  "tipsHistory": { ... },     // ← On veut GARDER
  "cachedFeatures": { ... }   // ← On veut GARDER
}
```

En ne remplaçant que la section `oauthAccount`, CCSwitch préserve tous vos paramètres, serveurs MCP, et historique de projets. C'est un switch d'identité, pas une réinstallation complète.

---

## 🔄 Comparaison Mac vs Windows

### Version Mac/Linux (Bash)

| Aspect | macOS | Linux/WSL |
|--------|-------|-----------|
| **Stockage credentials** | Keychain system (`security` cmd) | Fichiers JSON (permissions 600) |
| **Config** | `~/.claude/.claude.json` ou `~/.claude.json` | Idem |
| **Backup** | `~/.claude-switch-backup/` | Idem |

### Version Windows (PowerShell)

| Aspect | Windows |
|--------|---------|
| **Stockage credentials** | `~/.claude/.credentials.json` (fichiers JSON) |
| **Config** | `~/.claude.json` (racine du profil utilisateur) |
| **Backup** | `~/.claude-switch-backup/` |

### Différences clés

| Fonctionnalité | Mac | Windows (CCSwitch) |
|----------------|-----|-------------------|
| **Keychain** | Oui (`security` cmd) | Non (fichiers JSON) |
| **Commande logout/login** | `claude logout/login` | `claude /logout` / `claude /login` |
| **Chemin config** | `.claude/.claude.json` prioritaire | `.claude.json` prioritaire |
| **Commande `--login`** | Non | ✅ Oui (ajoutée pour faciliter l'ajout de comptes) |

**Pourquoi pas de Keychain sous Windows ?**

Windows possède le Credential Manager, mais Claude Code stocke déjà ses credentials dans des fichiers JSON. CCSwitch respecte cette architecture existante pour :
- Éviter de créer une dépendance externe
- Maintenir la compatibilité avec la structure native de Claude Code
- Simplifier le débogage (fichiers JSON lisibles)

**Note de sécurité** : Les permissions de fichiers sont appliquées automatiquement par PowerShell pour protéger ces données sensibles.

---

## 💻 Implémentation PowerShell : Les choix techniques

### Structure du code

Le script `ccswitch.ps1` est organisé en modules fonctionnels :

1. **Utilitaires** : Validation, détection de chemins
2. **Gestion de comptes** : Ajout, suppression, listing
3. **Switch** : Sauvegarde, restauration, application
4. **Interface CLI** : Parsing d'arguments, affichage

### Exemples de code clé

#### Détection intelligente du chemin config

```powershell
function Get-ClaudeConfigPath {
    $fallbackConfig = Join-Path $env:USERPROFILE ".claude.json"
    $primaryConfig = Join-Path $env:USERPROFILE ".claude\.claude.json"

    # Priorité à ~/.claude.json (comportement Windows)
    if (Test-Path $fallbackConfig) {
        try {
            $content = Get-Content $fallbackConfig -Raw | ConvertFrom-Json
            if ($content.oauthAccount) {
                return $fallbackConfig
            }
        } catch {
            # Invalid JSON, essayer l'alternative
        }
    }

    # Fallback vers .claude/.claude.json si existe
    if (Test-Path $primaryConfig) {
        return $primaryConfig
    }

    return $fallbackConfig
}
```

**Pourquoi cette logique ?**

Claude Code peut utiliser différents emplacements selon la version et le système. Cette fonction détecte automatiquement le bon chemin, avec validation du contenu JSON.

#### Merge intelligent de configuration

```powershell
function Merge-OAuthAccount {
    param(
        [PSCustomObject]$CurrentConfig,
        [PSCustomObject]$TargetOAuthAccount
    )

    # Remplacer uniquement la section oauthAccount
    $CurrentConfig.oauthAccount = $TargetOAuthAccount

    return $CurrentConfig
}
```

**Simplicité** : PowerShell permet de manipuler des objets JSON comme des objets natifs, rendant le merge trivial.

#### Gestion des backups

```powershell
# Structure des backups
$BACKUP_DIR = Join-Path $env:USERPROFILE ".claude-switch-backup"
$SEQUENCE_FILE = Join-Path $BACKUP_DIR "sequence.json"
$CONFIGS_DIR = Join-Path $BACKUP_DIR "configs"
$CREDENTIALS_DIR = Join-Path $BACKUP_DIR "credentials"

# Nommage : .claude-config-{accountNumber}-{email}.json
# Exemple : .claude-config-1-user@example.com.json
```

---

## 📁 Structure des fichiers

### Fichiers Claude Code (existants)

```
%USERPROFILE%\
├── .claude.json              # Configuration générale
└── .claude\
    └── .credentials.json     # Tokens OAuth
```

### Fichiers CCSwitch (créés automatiquement)

```
%USERPROFILE%\
└── .claude-switch-backup\
    ├── sequence.json         # État actif + ordre de rotation
    ├── configs\
    │   ├── .claude-config-1-email1@example.com.json
    │   └── .claude-config-2-email2@example.com.json
    └── credentials\
        ├── .claude-credentials-1-email1@example.com.json
        └── .claude-credentials-2-email2@example.com.json
```

### Format de sequence.json

```json
{
  "activeAccountNumber": 1,
  "lastUpdated": "2026-01-23T10:20:34Z",
  "sequence": [1, 2],
  "accounts": {
    "1": {
      "email": "compte1@example.com",
      "uuid": "954f3897-c796-4848-b433-ff5fcd33ecf3",
      "added": "2026-01-21T09:45:05Z"
    },
    "2": {
      "email": "compte2@example.com",
      "uuid": "abc12345-...",
      "added": "2026-01-21T10:15:00Z"
    }
  }
}
```

**Ce fichier** :
- Suit quel compte est actif (`activeAccountNumber`)
- Maintient l'ordre de rotation (`sequence`)
- Stocke les métadonnées de chaque compte (email, UUID, date d'ajout)

---

## 🚀 Workflow recommandé

### Scénario 1 : Configuration initiale (2 comptes)

#### Méthode automatique (recommandée)

```powershell
# 1. Assurez-vous d'être connecté au compte 1
.\ccswitch.ps1 --add-account
# Output: ✓ Account added: user1@example.com (Account-1)

# 2. Déconnexion + ouverture login pour le compte 2
.\ccswitch.ps1 --login
# Output: Logging out... Opening login page...

# 3. [Se connecter au compte 2 dans le navigateur]

# 4. Après avoir connecté le compte 2
.\ccswitch.ps1 --add-account
# Output: ✓ Account added: user2@example.com (Account-2)

# 5. Basculer !
.\ccswitch.ps1 --switch
# Output: ✓ Switched from Account-1 to Account-2
#         Please restart Claude Code
```

#### Pourquoi la commande `--login` ?

C'est une **addition Windows** absente de la version Mac. Elle automatise :
1. `claude /logout`
2. `claude /login` (ouvre le navigateur)

**Gain** : Une seule commande au lieu de deux, avec moins de risque d'erreur.

### Scénario 2 : Rotation quotidienne

```powershell
# Rotation automatique (compte 1 → 2 → 1 → ...)
.\ccswitch.ps1 --switch

# Ou via le wrapper court
.\cc.ps1 --switch
```

### Scénario 3 : Switch ciblé

```powershell
# Par numéro de compte
.\ccswitch.ps1 --switch-to 2

# Par email
.\ccswitch.ps1 --switch-to user@example.com

# Liste des comptes disponibles
.\ccswitch.ps1 --list
```

**Output de `--list` :**
```
Managed Claude Code Accounts:
  [1] user1@example.com (active)
  [2] user2@example.com
```

---

## 🎨 Intégration avec Visual Studio Code

### Ajouter CCSwitch comme tâche VSCode

Fichier `.vscode/tasks.json` :

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Claude: Switch Account",
      "type": "shell",
      "command": "powershell",
      "args": [
        "-File",
        "${env:USERPROFILE}\\scripts\\ccswitch.ps1",
        "--switch"
      ],
      "problemMatcher": [],
      "presentation": {
        "echo": true,
        "reveal": "always",
        "focus": false,
        "panel": "shared"
      }
    },
    {
      "label": "Claude: List Accounts",
      "type": "shell",
      "command": "powershell",
      "args": [
        "-File",
        "${env:USERPROFILE}\\scripts\\ccswitch.ps1",
        "--list"
      ],
      "problemMatcher": []
    }
  ]
}
```

### Raccourci clavier (optionnel)

Fichier `keybindings.json` :

```json
{
  "key": "ctrl+alt+c",
  "command": "workbench.action.tasks.runTask",
  "args": "Claude: Switch Account"
}
```

**Résultat** : `Ctrl+Alt+C` bascule instantanément vers le compte suivant, sans quitter VSCode.

---

## 🧪 Tests et validation

### Environnement de test

- **OS** : Windows 11 Build 26200.7623
- **PowerShell** : 5.1
- **Claude Code** : Version courante (janvier 2026)
- **Comptes testés** : 2 comptes réels

### Tests effectués (2026-01-23)

| Test | Commande | Résultat |
|------|----------|----------|
| **Liste comptes** | `--list` | ✅ Affiche 2 comptes avec statut `(active)` |
| **Switch rotation** | `--switch` | ✅ Bascule compte 1 → 2 → 1 correctement |
| **Switch par email** | `--switch-to khol.fred@gmail.com` | ✅ Bascule directement |
| **Switch par numéro** | `--switch-to 2` | ✅ Bascule directement |
| **Mise à jour config** | Après switch | ✅ `oauthAccount` mis à jour |
| **Mise à jour état** | Après switch | ✅ `activeAccountNumber` correct |
| **Préservation** | Après switch | ✅ `mcpServers`, `projects` préservés |

### Problèmes résolus pendant le développement

1. **Chemin config incorrect**
   - **Problème** : Le script cherchait `.claude\.claude.json` (style Mac)
   - **Solution** : Détecter automatiquement `.claude.json` (racine) en priorité

2. **Ajout de comptes fastidieux**
   - **Problème** : `claude /logout` + `claude /login` séparés
   - **Solution** : Nouvelle commande `--login` qui combine les deux

3. **Validation de l'état actif**
   - **Problème** : Pas d'indication visuelle du compte actif
   - **Solution** : Marqueur `(active)` dans la sortie de `--list`

---

## 🔐 Sécurité et confidentialité

### Ce qui est fait

✅ **Stockage local uniquement** : Aucune donnée n'est envoyée à des services externes
✅ **Permissions de fichiers** : PowerShell applique des permissions restrictives automatiquement
✅ **Pas de dépendances externes** : Le script fonctionne avec PowerShell de base
✅ **Code lisible** : Aucune obfuscation, le code est entièrement auditable

### Limites connues

⚠️ **Credentials en texte clair** : Les tokens OAuth sont stockés en JSON non chiffré
   - C'est le comportement natif de Claude Code
   - Les fichiers de backup utilisent le même format

⚠️ **Pas de chiffrement supplémentaire** : CCSwitch ne chiffre pas les backups
   - Raison : Rester cohérent avec le stockage natif de Claude Code
   - Protection : Permissions de fichiers Windows

⚠️ **Backup directory sensible** : `~/.claude-switch-backup/` contient des tokens valides
   - **Recommandation** : Ne jamais partager ce dossier
   - **Recommandation** : L'exclure des sauvegardes cloud (OneDrive, Dropbox, etc.)

### Bonnes pratiques

```powershell
# Ajouter .claude-switch-backup/ au .gitignore global
git config --global core.excludesfile ~/.gitignore_global
echo ".claude-switch-backup/" >> ~/.gitignore_global
```

---

## 🛠️ Dépannage

### "No active Claude account found"

**Cause** : Le fichier `.claude.json` n'existe pas ou ne contient pas `oauthAccount`

**Solution** :
```powershell
claude /login
```

Connectez-vous d'abord à Claude Code avant d'utiliser CCSwitch.

---

### "Account is already managed"

**Cause** : Le compte est déjà dans la liste des comptes gérés

**Solution** : Normal ! Utilisez `--switch` pour basculer entre comptes existants.

---

### "Missing backup data for Account-X"

**Cause** : Les fichiers de backup sont corrompus ou manquants

**Solution** :
```powershell
# Supprimer le compte problématique
.\ccswitch.ps1 --remove-account X

# Se reconnecter et réajouter
claude /login
.\ccswitch.ps1 --add-account
```

---

### Switch ne fonctionne pas

**Vérifications** :

1. Avez-vous au moins 2 comptes ?
   ```powershell
   .\ccswitch.ps1 --list
   ```

2. Claude Code est-il fermé ?
   ```powershell
   Get-Process -Name "claude*" -ErrorAction SilentlyContinue
   ```

3. Le fichier config est-il au bon endroit ?
   ```powershell
   Test-Path "$env:USERPROFILE\.claude.json"
   ```

---

### Claude Code ne reconnaît pas le nouveau compte

**Cause** : Claude Code n'a pas rechargé la configuration

**Solution** : **Redémarrer Claude Code** après chaque switch

```powershell
# Workflow complet
.\ccswitch.ps1 --switch
# → Fermer Claude Code
# → Rouvrir Claude Code
# → Vérifier avec `claude --version` ou dans l'interface
```

---

## 🚀 Wrappers disponibles

Pour simplifier l'utilisation quotidienne, CCSwitch inclut deux wrappers :

### 1. cc.ps1 (PowerShell)

```powershell
# Syntaxe courte
.\cc.ps1 --switch
.\cc.ps1 --list
.\cc.ps1 --add-account
```

### 2. switch.cmd (Batch Windows)

```cmd
# Pour les utilisateurs de CMD
switch.cmd --switch
switch.cmd --list
```

**Usage** : Copier dans un dossier du PATH pour utilisation globale

```powershell
# Exemple : Ajouter au PATH utilisateur
Copy-Item ccswitch.ps1 "$env:USERPROFILE\scripts\"
Copy-Item cc.ps1 "$env:USERPROFILE\scripts\"
Copy-Item switch.cmd "$env:USERPROFILE\scripts\"

# Ajouter au PATH
$path = [Environment]::GetEnvironmentVariable("Path", "User")
$newPath = "$env:USERPROFILE\scripts"
if ($path -notlike "*$newPath*") {
    [Environment]::SetEnvironmentVariable("Path", "$path;$newPath", "User")
}
```

Après redémarrage du terminal :
```powershell
# Utilisable depuis n'importe où
cc --switch
```

---

## 📊 Comparaison des approches de portage

### Option 1 : WSL + Script Bash original

**Avantages** :
- Utilise le code bash original sans modification
- Compatible immédiatement

**Inconvénients** :
- Nécessite WSL (installation supplémentaire)
- Accès aux fichiers Windows depuis WSL (chemins `/mnt/c/Users/...`)
- Dépendance Linux pour un outil Windows

**Verdict** : Peu natif pour l'écosystème Windows.

### Option 2 : PowerShell (CCSwitch) ✅

**Avantages** :
- **Natif** : PowerShell inclus sur toutes les machines Windows
- **Aucune dépendance** : Fonctionne out-of-the-box
- **Idiomatique** : Utilise les conventions PowerShell (cmdlets, objets)
- **Debuggable** : Format JSON lisible, logs clairs

**Inconvénients** :
- Nécessite un portage du code bash vers PowerShell

**Verdict** : Meilleure approche pour les utilisateurs Windows.

---

## 🎯 Philosophie de conception

### Principes respectés

1. **Keep It Simple** : Une commande par action, pas de menus interactifs complexes
2. **No Surprises** : Le switch change uniquement l'authentification, rien d'autre
3. **Defensive Programming** : Validation à chaque étape, messages d'erreur clairs
4. **User-Centric** : Retour visuel immédiat, instructions claires

### Ce qui n'a PAS été fait (volontairement)

❌ **Interface graphique** : La CLI est plus rapide et scriptable
❌ **Auto-restart de Claude Code** : Risque de perte de travail non sauvegardé
❌ **Chiffrement des backups** : Cohérence avec le stockage natif de Claude
❌ **Support multi-OS** : Le script bash original existe déjà pour Mac/Linux

---

## 🔮 Améliorations futures

### Court terme

- [ ] Support des variables d'environnement pour chemins personnalisés
- [ ] Commande `--export` / `--import` pour migration de machine
- [ ] Vérification automatique des mises à jour

### Moyen terme

- [ ] Mode `--dry-run` pour prévisualiser les changements
- [ ] Backup automatique avant switch (rollback)
- [ ] Détection automatique de la fin de session Claude Code

### Long terme

- [ ] Support optionnel du Windows Credential Manager
- [ ] Intégration avec Windows Terminal (profils dédiés)
- [ ] Plugin VSCode dédié

---

## 🤝 Contribuer

Le projet est open source et accueille les contributions :

### Comment contribuer ?

1. **Reporter des bugs** : Ouvrir une issue avec les détails (version Windows, PowerShell, logs)
2. **Proposer des fonctionnalités** : Discuter dans les issues avant de coder
3. **Soumettre des PR** : Fork, branch, commit, PR avec description claire

### Guidelines

- Suivre les conventions PowerShell (Verb-Noun pour les fonctions)
- Ajouter des tests pour les nouvelles fonctionnalités
- Documenter les changements dans CHANGELOG.md
- Respecter le principe de simplicité (pas de sur-ingénierie)

---

## 📝 Conclusion

CCSwitch démontre qu'il est possible de porter des outils Unix/Linux vers Windows de manière élégante, en respectant les idiomes de chaque plateforme. PowerShell n'est pas "moins bon" que bash — c'est simplement différent, avec ses propres forces.

### Leçons apprises

1. **Comprendre l'écosystème cible** : Les chemins, conventions, et outils natifs de Windows
2. **Adapter, pas traduire** : Utiliser les forces de PowerShell (objets, JSON natif)
3. **Tester sur du réel** : Utiliser des comptes réels, pas des mocks
4. **Documenter généreusement** : Les utilisateurs Windows apprécient les guides clairs

### Pour aller plus loin

- **Code source** : [GitHub Repository](https://github.com/YOUR_USERNAME/ccswitch-windows)
- **Issues & Support** : [GitHub Issues](https://github.com/YOUR_USERNAME/ccswitch-windows/issues)
- **Script bash original** : [ming86/cc-account-switcher](https://github.com/ming86/cc-account-switcher)

---

## 🙏 Remerciements

- **ming86** : Pour le script bash original qui a inspiré ce projet
- **Communauté Claude Code** : Pour les retours et tests
- **Communauté PowerShell** : Pour les bonnes pratiques et idiomes

---

**Note** : Cet outil n'est pas affilié à Anthropic. C'est un projet communautaire indépendant.

---

*Publié le 23 janvier 2026*
*Mis à jour le 23 janvier 2026*

---

## Tags

`#ClaudeCode` `#PowerShell` `#Windows` `#DevTools` `#Productivity` `#OpenSource` `#AccountManagement` `#CLI` `#Automation`
