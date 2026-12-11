# Git commands for Activity 2

Before running these commands, install Git and configure your name and email if this is your first use.

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"

git clone <your-GitHub-HTTPS-repository-URL>
cd food-ordering-devops-REGNO

mkdir -p documentation diagrams

git status
git add .
git commit -m "Add Module 1 project work"
git push origin main
```

Replace `REGNO` with your register number and replace the clone URL with the HTTPS URL of the repository you created. Use your actual GitHub name and email in the configuration commands.
