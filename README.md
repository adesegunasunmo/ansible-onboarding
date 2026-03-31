# Ansible Onboarding Workstation Setup

This project documents a production-ready Ansible development environment built to meet real-world team standards.

The goal is to ensure:
- Consistent environments
- Clean commits
- Zero “works on my machine” issues

---

##  Environment Details

- OS: Ubuntu (WSL2)
- Python: 3.x
- Ansible installed via isolated virtual environment (`.venv`)

---

##  Setup Steps

### 1. Clone Repository

```bash
git clone https://github.com/adesegunasunmo/ansible-onboarding.git
cd ansible-onboarding
```
### 2. Create Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```
---
### 3. Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```
---
### 4. Verify Installation

```bash
ansible --version
ansible-lint --version
```
---
### Tooling (VS Code)

Configured in Visual Studio Code with:

- Red Hat Ansible → Ansible support
- YAML → YAML validation
- Python → Python environment

### Features Enabled
- Linting (`ansible-lint, yamllint`)
- Format on save
- YAML validation
- Consistent indentation via `.editorconfig`
---
### SSH Configuration
- SSH key generated inside WSL:

```
~/.ssh/id_ed25519
```
- Key added to GitHub
- SSH agent configured for persistence via `.bashrc`

### Verify SSH

```bash
ssh-add -l
ssh -T git@github.com
```
---
### Git Configuration

```bash
git config --global user.name  "Your Name"
git config --global user.email "your.email@company.com"
git config --global init.defaultBranch main
```
#### Pre-commit Hooks
Installed using:

```bash
pre-commit install
```
#### Hooks Included
- `yamllint`
- `ansible-lint`

#### Run Hooks Manually
```bash
pre-commit run --all-files
```
---
### Project Structure

```
ansible-onboarding/
├── .venv/
├── .vscode/
│   └── settings.json
├── ansible.cfg
├── .editorconfig
├── .pre-commit-config.yaml
├── requirements.txt
├── .gitignore
└── README.md
```
### Validation Commands

```bash
ansible --version
ansible-lint --version
pre-commit run --all-files
ssh-add -l
```
---
### New Machine Setup Checklist
 - Install Python 3
 - Clone repository
 - Create virtual environment
 - Activate .venv
 - Install dependencies
 - Install VS Code extensions
 - Configure Git identity
 - Generate SSH key
 - Add SSH key to GitHub
 - Enable SSH agent
 - Install pre-commit hooks
 - Run validation commands
---
### Team-Friendly Practice
Using an isolated Python virtual environment ensures consistency across all developers and prevents dependency conflicts.

---
### Pitfall Avoided

Avoided installing Python packages globally, which can lead to version conflicts and unpredictable behavior across environments.

Additionally, resolved a version mismatch between ansible-lint and ansible-core by pinning compatible versions in pre-commit.

---
### Outcome
This setup provides:

- Reproducible development environment
- Automated linting and validation
- Secure SSH access
- Clean Git workflow
