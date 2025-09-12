# Workspace Extension Guard Behavior - User Verification Guide

This guide helps you manually verify that the workspace extension guard clause works correctly when running Gemini CLI from your home directory.

## Background
The workspace extension guard prevents workspace extensions from being loaded when the workspace directory is the user's home directory. This prevents security vulnerabilities, extension conflicts, and migration system issues.

## Prerequisites
1. Ensure you have at least one extension installed in `~/.gemini/extensions/`
2. If you don't have any extensions, you can install one using: `gemini extensions install <extension-source>`

## Manual Verification Steps

### Step 1: Navigate to Home Directory
```bash
cd ~
pwd  # Should show your home directory path
```

### Step 2: Verify Extension Installation
Check that you have user-level extensions installed:
```bash
ls ~/.gemini/extensions/
```
You should see at least one extension directory.

### Step 3: Run Gemini CLI and Check for Home Directory Warning
```bash
gemini --list-extensions
```

**Expected Results:**
- You should see a warning message: "You are running Gemini CLI in your home directory. It is recommended to run in a project-specific directory."
- The command should list only user-level extensions (from `~/.gemini/extensions/`)
- You should NOT see any workspace extension migration dialog

### Step 4: Verify No Workspace Migration Dialog
Start an interactive session:
```bash
gemini
```

**Expected Results:**
- You should see the home directory warning
- You should NOT see a workspace extension migration dialog
- Only user-level extensions should be loaded

### Step 5: Confirm Extension Loading with List Command
```bash
gemini --list-extensions
```

**Expected Results:**
- Only extensions from `~/.gemini/extensions/` should be listed
- No workspace extensions should appear in the list

## What This Test Validates
- The guard clause prevents workspace extensions from loading when in home directory
- Home directory warning appears as expected
- Workspace migration dialog does not appear inappropriately
- Only user-level extensions are loaded and listed
