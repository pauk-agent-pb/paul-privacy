# Paul Privacy Policy

Static GitHub Pages site for Paul's Google Health OAuth privacy policy.

After authenticating GitHub CLI as Paul's GitHub account:

```bash
cd /Users/paul/.openclaw/workspace/paul-privacy
git init
git add README.md index.html
git commit -m "Add Google Health privacy policy"
gh repo create paul-privacy --public --source=. --remote=origin --push
gh api repos/:owner/paul-privacy/pages -X POST -f source.branch=main -f source.path=/
```

Expected privacy policy URL:

```text
https://<paul-github-username>.github.io/paul-privacy/
```
