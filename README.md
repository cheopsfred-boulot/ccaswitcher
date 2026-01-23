# Claude Code Account Switcher (Windows)

> Seamlessly switch between multiple Claude Code accounts on Windows with a single command.

A PowerShell-based tool to manage and switch between multiple Claude Code accounts on Windows, preserving your settings and preferences across switches.

**Adapted from** [ming86/cc-account-switcher](https://github.com/ming86/cc-account-switcher) (originally for macOS/Linux)

## Features

- **Multi-account management** - Add, remove, and list multiple Claude Code accounts
- **Quick switching** - Change accounts with a single command
- **Settings preservation** - Only authentication changes, your themes, preferences, and chat history remain intact
- **100% local** - No external services, everything stays on your machine
- **Secure** - Credentials stored with restricted file permissions

## Prerequisites

- **Windows 10/11**
- **PowerShell 5.1+** (included by default)
- **Claude Code** installed and configured

## Installation

### Download the script

```powershell
# Clone this repository
git clone https://github.com/YOUR_USERNAME/ccswitch-windows.git
cd ccswitch-windows

# Or download ccswitch.ps1 directly
```

### Allow script execution (if needed)

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## Quick Start

### First-time setup with 2 accounts

```powershell
# 1. Log in to Claude Code with your first account
# (If not already logged in, run: claude /login)

# 2. Add the first account to the switcher
.\ccswitch.ps1 --add-account

# 3. Logout and login with your second account
.\ccswitch.ps1 --login
# (This opens the login page - sign in with your second account)

# 4. Add the second account
.\ccswitch.ps1 --add-account

# 5. Now you can switch between accounts!
.\ccswitch.ps1 --switch
```

**Important:** Restart Claude Code after each switch for the new authentication to take effect.

## Usage

### Basic commands

```powershell
# List all managed accounts
.\ccswitch.ps1 --list

# Switch to next account (rotation)
.\ccswitch.ps1 --switch

# Switch to specific account by number
.\ccswitch.ps1 --switch-to 2

# Switch to specific account by email
.\ccswitch.ps1 --switch-to user@example.com

# Add current account to managed accounts
.\ccswitch.ps1 --add-account

# Logout and login to add a NEW account
.\ccswitch.ps1 --login

# Remove an account
.\ccswitch.ps1 --remove-account 3
.\ccswitch.ps1 --remove-account user@example.com

# Show help
.\ccswitch.ps1 --help
```

### Quick wrappers

For convenience, you can use the shorter wrappers:

```powershell
# PowerShell wrapper (shorter syntax)
.\cc.ps1 --switch
.\cc.ps1 --list

# Windows batch wrapper
.\switch.cmd --switch
.\switch.cmd --list
```

## File Structure

The switcher stores backups and configuration in your user profile:

```
%USERPROFILE%\
├── .claude.json              # Claude configuration (contains oauthAccount)
├── .claude\
│   └── .credentials.json     # Authentication credentials (OAuth tokens)
│
└── .claude-switch-backup\    # Switcher backup directory
    ├── sequence.json         # Active account + rotation order
    ├── configs\
    │   ├── .claude-config-1-email1@example.com.json
    │   └── .claude-config-2-email2@example.com.json
    └── credentials\
        ├── .claude-credentials-1-email1@example.com.json
        └── .claude-credentials-2-email2@example.com.json
```

## How It Works

When you switch accounts, the script:

1. **Backs up** your current account's authentication data
2. **Restores** the target account's credentials from backup
3. **Updates** Claude Code's configuration files (`.claude.json` and `.credentials.json`)
4. **Preserves** your settings, themes, MCP servers, and projects

Only the `oauthAccount` section is replaced - everything else stays the same.

## Security & Privacy

- **All data stays local** - No external services or network requests
- **Credentials are stored locally** in `~/.claude-switch-backup/` with restricted file permissions
- **Authentication tokens** are stored in plain JSON files (same as Claude Code's default storage)
- **Be careful** with your backup directory - it contains sensitive authentication tokens

### Known Limitations

- Credentials are stored in plain text JSON files (same as Claude Code's default behavior)
- You must manually restart Claude Code after switching accounts
- The switcher does not support multi-factor authentication workflows
- Only works on Windows (for macOS/Linux, see [ming86/cc-account-switcher](https://github.com/ming86/cc-account-switcher))

## Troubleshooting

### Switch fails or doesn't work

- Verify you have at least 2 accounts added: `.\ccswitch.ps1 --list`
- Close Claude Code before switching
- Check that config file exists: `Test-Path "$env:USERPROFILE\.claude.json"`

### Cannot add account

- Make sure you're logged in to Claude Code first
- Verify write permissions in your user profile directory

### Claude Code doesn't recognize the new account

- Restart Claude Code after switching
- Check active account: `.\ccswitch.ps1 --list` (look for "(active)")
- Verify the config file was updated

### Script execution error

```powershell
# Allow local scripts to run
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## Uninstallation

```powershell
# Remove backup directory
Remove-Item -Recurse -Force "$env:USERPROFILE\.claude-switch-backup"

# Remove script files
Remove-Item ccswitch.ps1, cc.ps1, switch.cmd
```

Your current Claude Code connection will remain active.

## Documentation

- [Usage Guide](docs/USAGE.md) - Detailed usage instructions
- [Technical Documentation](docs/CCSWITCH_TECHNICAL.md) - How it works, architecture, test results
- [GSD Integration](docs/GSD_README.md) - Using GSD framework for development

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## License

MIT License - See [LICENSE](LICENSE) file for details.

Based on the original work by [ming86](https://github.com/ming86/cc-account-switcher).

## Credits

- Original bash version: [ming86/cc-account-switcher](https://github.com/ming86/cc-account-switcher)
- Windows PowerShell adaptation: This project

---

**Note:** This is an unofficial community tool and is not affiliated with or endorsed by Anthropic.
