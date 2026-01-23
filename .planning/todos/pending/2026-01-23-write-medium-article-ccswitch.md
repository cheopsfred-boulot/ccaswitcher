---
created: 2026-01-23T20:39
title: Write Medium article documenting CCSwitch PowerShell implementation
area: docs
files:
  - docs/CCSWITCH_TECHNICAL.md
  - docs/USAGE.md
  - ccswitch.ps1
---

## Problem

The CCSwitch PowerShell project is a Windows-native port of the Mac/Linux cc-account-switcher (https://github.com/ming86/cc-account-switcher). The implementation is complete and functional, but requires comprehensive documentation in the form of a Medium article to explain:

- The rationale for a PowerShell port (Windows-native solution)
- Architecture and technical decisions (credential storage, config merging, backup strategy)
- How it differs from the Mac version (no Keychain, different paths, `--login` command)
- Usage workflows and examples
- Technical implementation details

The project will be published to a new dedicated Git repository and needs professional documentation following the structure and style of the existing technical docs.

## Solution

Create a Medium article structured similarly to docs/CCSWITCH_TECHNICAL.md that covers:

1. **Introduction & Context**
   - Why a Windows PowerShell version was needed
   - Comparison with the original Mac/Linux bash version
   - Target audience and use cases

2. **Architecture Overview**
   - File structure (~/.claude.json, ~/.claude/.credentials.json, backup directory)
   - Switch mechanism (save current → restore target → apply → update state)
   - Config merging strategy (preserve mcpServers, projects, etc.)

3. **Key Technical Decisions**
   - Why JSON files instead of Windows Credential Manager
   - Path differences between Mac and Windows
   - Addition of `--login` command for easier account setup

4. **Usage Guide**
   - Adding first account
   - Adding additional accounts
   - Switching between accounts (rotation and targeted)
   - Troubleshooting common issues

5. **Implementation Highlights**
   - PowerShell-specific patterns and best practices
   - Validation and testing results
   - Wrapper scripts (cc.ps1, switch.cmd)

6. **Future Enhancements**
   - Potential improvements
   - Community contributions

The article should be technical but accessible, with code examples, screenshots/diagrams where helpful, and clear explanations of design choices.
