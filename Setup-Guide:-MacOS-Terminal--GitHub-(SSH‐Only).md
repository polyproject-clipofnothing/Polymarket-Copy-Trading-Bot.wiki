# macOS Terminal + GitHub (SSH-Only) Setup Guide

This page walks through setting up GitHub access from the terminal using
SSH-only authentication on macOS, including troubleshooting common
errors.

------------------------------------------------------------------------

## What You Are Setting Up

-   Git installed on macOS
-   SSH key for authentication
-   GitHub account linked to your SSH key
-   Ability to clone, pull, and push repositories securely

------------------------------------------------------------------------

## Step 1 --- Verify Git

``` bash
git --version
```

------------------------------------------------------------------------

## Step 2 --- Create Workspace Folder

``` bash
mkdir -p ~/dev/polyproject
cd ~/dev/polyproject
```

------------------------------------------------------------------------

## Step 3 --- Create SSH Key

``` bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

------------------------------------------------------------------------

## Step 4 --- Start Agent & Add Key

``` bash
eval "$(ssh-agent -s)"
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
ssh-add -l
```

------------------------------------------------------------------------

## Step 5 --- Copy Public Key

``` bash
pbcopy < ~/.ssh/id_ed25519.pub
```

------------------------------------------------------------------------

## Step 6 --- Add Key to GitHub

GitHub → Settings → SSH and GPG Keys → New SSH Key

Title example:

    MacBook - macOS - iTerm

Paste key and save.

------------------------------------------------------------------------

## Step 7 --- Test

``` bash
ssh -T git@github.com
```

Expected:

    Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.

------------------------------------------------------------------------

## Step 8 --- Clone Repo

``` bash
git clone git@github.com:ORG/REPO.git
cd REPO
git status
```

------------------------------------------------------------------------

## Daily Workflow

``` bash
git checkout main
git pull
git checkout -b feature/my-change
git add .
git commit -m "Describe change"
git push -u origin feature/my-change
```

------------------------------------------------------------------------

# Troubleshooting

## No such file or directory

``` bash
mkdir -p ~/dev/polyproject
cd ~/dev/polyproject
```

## Permission denied (publickey)

``` bash
ls -la ~/.ssh
ssh-add -l
pbcopy < ~/.ssh/id_ed25519.pub
```

Ensure key added to GitHub, then:

``` bash
ssh -T git@github.com
```

## Authenticity prompt

Type:

``` bash
yes
```

## Force correct key

``` bash
nano ~/.ssh/config
```

Paste:

    Host github.com
      HostName github.com
      User git
      IdentityFile ~/.ssh/id_ed25519
      IdentitiesOnly yes
      AddKeysToAgent yes
      UseKeychain yes

Test again:

``` bash
ssh -T git@github.com
```

------------------------------------------------------------------------

## Summary

SSH-only GitHub access provides secure, passwordless authentication for
professional development workflows.
