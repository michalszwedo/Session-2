# GitHub Participant Guide

## Purpose
This guide is for participants attending the GitHub onboarding training program. It gives you the minimum information needed to get set up, follow the session, and complete your first contribution workflow.

## What This Training Covers
This training is designed to help you become productive in GitHub quickly. The session focuses on the day-to-day workflow used in team environments:

- Navigate a repository
- Pull the latest changes
- Create a branch
- Make a small change
- Commit and push your work
- Open a pull request
- Respond to review comments

## Training Format
- Pre-work: 20 minutes
- Live training session: 90 minutes
- Guided practice: 30 minutes
- Total time: 2 hours 20 minutes

## What You Need Before the Session
Please complete the following before training starts:

- Have a GitHub account
- Install Git on your machine
- Install Visual Studio Code or another approved editor
- Confirm you can sign in to GitHub
- Confirm access to the training repository
- Read any quick-start material provided by the trainer

## What You Will Learn
By the end of the training, you should be able to:

1. Explain the basic difference between Git and GitHub.
2. Open and navigate a repository.
3. Create and work in a feature branch.
4. Commit and push a small change.
5. Create a pull request.
6. Understand review comments and update your branch.
7. Follow basic GitHub collaboration rules.

## Key Concepts

### Git vs GitHub
Git is the version control system that tracks changes to files.

GitHub is the platform where Git repositories are hosted and where teams collaborate using pull requests, issues, and reviews.

### Repository
A repository is the project space that stores files, history, and collaboration information.

### Branch
A branch is a separate line of work used to make changes safely without editing the main branch directly.

### Commit
A commit is a saved checkpoint of your changes with a message describing what changed.

### Pull Request
A pull request is a request to merge your branch into the main branch after review.

### Issue
An issue is used to track a task, bug, question, or enhancement.

## The Core Workflow
This is the standard workflow you will practice during training:

1. Pull the latest code.
2. Create a new branch.
3. Make a small change.
4. Stage your changes.
5. Commit with a clear message.
6. Push your branch to GitHub.
7. Open a pull request.

## Basic Commands
You may use these commands during the hands-on exercise:

```bash
git pull
git checkout -b feature/update-profile
git status
git add .
git commit -m "Update profile information"
git push -u origin feature/update-profile
```

## How to Succeed in This Training
- Follow the demo step by step
- Ask questions when something is unclear
- Keep your changes small and focused
- Read command output before moving to the next step
- Use the provided branch workflow instead of working directly on main

## Team Rules to Remember
- Do not commit directly to `main`
- Pull the latest changes before starting work
- Use meaningful commit messages
- Keep pull requests small
- Do not commit passwords, tokens, or secrets
- Ask for help if you hit a merge conflict

## Common Beginner Mistakes
- Forgetting to pull the latest changes
- Working on the wrong branch
- Writing unclear commit messages
- Pushing unfinished work without context
- Opening large pull requests with too many changes

## What You Will Do in Guided Practice
During practice, you will complete one short task from start to finish:

1. Pull the latest code
2. Create a branch
3. Update a markdown or text file
4. Commit your change
5. Push your branch
6. Open a pull request

If you can complete this flow with minimal support, you have reached the expected productivity level for this onboarding session.

## Quick Knowledge Check
Make sure you can answer these questions after the session:

1. What is the purpose of a branch?
2. Why do teams use pull requests?
3. What should you do before starting work each day?
4. Why should you avoid committing directly to `main`?

## After the Training
After this session, you should be ready to contribute simple changes using the standard GitHub team workflow. More advanced topics such as merge conflicts, GitHub Actions, and branch protection can be covered in later training.

## Summary
This onboarding session is designed to get you productive quickly. Focus on understanding the basic workflow, completing the practice task, and following the team rules for safe collaboration.