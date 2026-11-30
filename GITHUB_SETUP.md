# Publish this MBE-only project to GitHub

The ZIP is **not yet pushed** to any GitHub repository.

1. Create a new repository at https://github.com/new under your account. Suggested name: `PETE323-MBE`. Select **Private** by default. Leave "Add a README", ".gitignore", and "License" unchecked (these files already exist locally where applicable).
2. Extract this ZIP, open this folder in VS Code, and open PowerShell.
3. Ensure Git is installed and you're signed in to GitHub. Then run:

```powershell
git init
git branch -M main
git add .
git commit -m "Initial PETE 323 MBE: models, examples and tests"
git remote add origin https://github.com/Marcus-Xu-04/PETE323-MBE.git
git push -u origin main
```

If your repository has another name, change the remote URL accordingly. For a private repository, add your professor or collaborator under GitHub repo **Settings → Collaborators and teams** so they can view it. If you create a public repo, anyone with the link can view the code.

Before publishing, inspect the `git status` output to confirm that no personal data, credentials, or additional untracked files are included.

To run local checks before push:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e '.[plots]'
python -m unittest discover -s tests -v
```

If the GitHub integration has been granted access to the repository, it may be possible to update or add files from ChatGPT in future turns. The current connector cannot create a repository on your behalf.
