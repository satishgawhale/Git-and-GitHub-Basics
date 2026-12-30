# Fundamentals, Installation, Repository, Local repository vs Remote repository and Git workflow

Git is a version-control system installed on your computer and It tracks changes to files.
e.g app.py
Version 1 -> Version 2 -> Version 3 -> Version 4
So if something breaks, you can inspect or restore previous versions.

GitHub is an online platform that hosts Git repositories and provides collaboration features.
e.g Your laptop -> git -> Local Git Repository -> git push -> GitHub
Features: Repository store, multi Branches, Pull Requests, Issues, Code Review etc.
Git itself is not GitHub. GitHub is one hosting/collaboration platform for Git repositories. 

Install Git on Windows
I'm assuming you're using Windows on your computer for the labs.
Open your browser, Go to: Git for Windows

Verify Git installation
git --version

Repository
A repository, commonly called a repo, is a project whose files and Git history are tracked together.
For example:
AWS-Cloud-Project/
│
├── README.md
├── terraform/
├── scripts/
├── docker/
└── .git/
The .git directory contains Git's internal repository information.

Local repository vs remote repository
Local repository
Exists on your computer:
Laptop
└── AWS-Cloud-Project
Remote repository
Exists on GitHub:
GitHub
└── AWS-Cloud-Project

The Git workflow you must memorize
          Working Directory
                 │ git add
                 ↓
             Staging Area
                 │ git commit
                 ↓
          Local Repository
                 │
                 │ git push
                 ↓
          GitHub Repository
And when someone else changes the GitHub repository:
GitHub Repository
       │
       │ git pull
       ↓
Local Repository

# Git Configuration and Default branch name

Configure your username and email and verify your configuration
git config --global –-list
git config --global user.name
git config --global user.email
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
Explanation:
•	git config — changes Git settings.
•	--global — applies the setting to all your repositories for your Windows user.
•	user.name — the name Git records on your commits.
•	user.email – Use an email associated with your GitHub account.

Configure the default branch name
When creating new repositories, you can set the default branch to main instead of the older default name master.
git config --global init.defaultBranch main
git branch -M main

Where does Git save configuration?
C:\Users\YourUsername\.gitconfig
Example contents:
[user]
    name = Rahul Sharma
    email = your-email@example.com
[init]
    defaultBranch = main







