# MOCSkills — Claude Code Context

## About This Repo

Personal library of reusable Claude Code skills. Lives outside the dev workspace folders as a shared resource that gets installed into individual projects as needed.

## Dev Folder Structure

```
~/
├── devw/                          # Work projects (employer / client)
│   ├── <project-a>/
│   ├── <project-b>/
│   └── ...
├── devp/                          # Personal projects (side projects, OSS, experiments)
│   ├── <project-x>/
│   ├── <project-y>/
│   └── ...
└── MOCSkills/                     # Shared skills library (this repo)
    ├── CLAUDE.md                  # ← You are here
    ├── README.md
    └── skills/
        └── <skill-name>/
            ├── SKILL.md
            └── *.md
```

### Folder Conventions

| Folder | Purpose | GitHub Account | IDE | Git Signing |
|--------|---------|---------------|-----|-------------|
| `~/devw/` | Work / employer projects | **Work** GitHub account | VS Code | Work key |
| `~/devp/` | Personal / side projects | **Personal** GitHub account | Cursor | Personal key |
| `~/MOCSkills/` | Shared skills library | Personal GitHub account | Either | Personal key |

## Git Account Separation Setup

Use Git's `includeIf` directive to automatically apply the correct identity based on which folder you're working in. Add the following to your **global** `~/.gitconfig`:

```gitconfig
# ~/.gitconfig — Global defaults (personal)

[user]
    name = <Your Name>
    email = <personal-email>@gmail.com

[includeIf "gitdir:~/devw/"]
    path = ~/devw/.gitconfig

[includeIf "gitdir:~/devp/"]
    path = ~/devp/.gitconfig
```

Then create a `.gitconfig` in each workspace root:

```gitconfig
# ~/devw/.gitconfig — Work identity

[user]
    name = <Your Name>
    email = <your-name>@<company>.com
    signingkey = ~/.ssh/id_work

[gpg]
    format = ssh

[commit]
    gpgsign = true

[github]
    user = <work-github-username>
```

```gitconfig
# ~/devp/.gitconfig — Personal identity

[user]
    name = <Your Name>
    email = <personal-email>@gmail.com
    signingkey = ~/.ssh/id_personal

[gpg]
    format = ssh

[commit]
    gpgsign = true

[github]
    user = <personal-github-username>
```

### SSH Config for Multiple GitHub Accounts

Add host aliases in `~/.ssh/config` so each identity uses the correct key:

```ssh-config
# ~/.ssh/config

# Work GitHub
Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_work
    IdentitiesOnly yes

# Personal GitHub
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_personal
    IdentitiesOnly yes
```

Then clone using the appropriate host alias:

```bash
# Work project
cd ~/devw
git clone git@github-work:<work-org>/<repo>.git

# Personal project
cd ~/devp
git clone git@github-personal:<personal-user>/<repo>.git
```

For existing repos, update the remote:

```bash
# Inside a work repo
git remote set-url origin git@github-work:<work-org>/<repo>.git

# Inside a personal repo
git remote set-url origin git@github-personal:<personal-user>/<repo>.git
```

### Verification

After setup, verify the correct identity is applied in each folder:

```bash
cd ~/devw/<any-project> && git config user.email   # → work email
cd ~/devp/<any-project> && git config user.email   # → personal email
```

## IDE Conventions

- **VS Code** → Work projects (`~/devw/`). Extensions, settings, and keybindings tuned for team/employer standards.
- **Cursor** → Personal projects (`~/devp/`). Extensions and AI settings tuned for exploration and rapid prototyping.

## Installing Skills Into Projects

Copy a skill folder into any project regardless of workspace:

```bash
# Into a work project
cp -r ~/MOCSkills/skills/<skill-name> ~/devw/<project>/.claude/skills/

# Into a personal project
cp -r ~/MOCSkills/skills/<skill-name> ~/devp/<project>/.claude/skills/
```

Then invoke via trigger phrases or `/skill-name` in Claude Code.
