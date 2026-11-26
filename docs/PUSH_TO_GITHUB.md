# Pushing this repo to GitHub

1. On github.com click **New repository**. Name it `ai-research-journey`, and **do not** add a README, .gitignore or licence (they already exist here).
2. In Git Bash or PowerShell:
```bash
cd ~/Downloads/Research/ai-research-journey
git remote add origin https://github.com/manojhunasimarad-philips/ai-research-journey.git
git branch -M main
git push -u origin main
```
3. Daily: `git add -A && git commit -m "paper: ..." && git push`

**Check first:** if your GitHub account is a company-managed (enterprise) account, ask whether personal learning repos are allowed there, and whether public visibility is. A personal account is usually better for a portfolio you keep across jobs.
