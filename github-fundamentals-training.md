# GitHub Fundamentals Training Document

## Training Title
GitHub Fundamentals for Beginners

## Target Audience
Participants with base-level knowledge of GitHub or no formal GitHub workflow experience.

## Training Overview
This training introduces the core concepts and day-to-day workflows in GitHub. It is designed for participants who understand basic software or file-sharing concepts but need practical knowledge of how GitHub is used for version control, collaboration, and code review.

## Training Purpose
The purpose of this training is to help participants understand how to use GitHub confidently for individual work and team collaboration. By the end of the session, participants should be able to navigate repositories, create and manage branches, make commits, open pull requests, review code changes, and work with issues.

## Learning Objectives
By the end of this training, participants will be able to:

1. Explain what Git and GitHub are and how they differ.
2. Navigate the GitHub interface and key repository sections.
3. Create and manage repositories.
4. Understand branching and why it is used.
5. Make changes, commit them, and push them to GitHub.
6. Create and review pull requests.
7. Understand issues, labels, milestones, and project tracking basics.
8. Follow basic collaboration and repository security best practices.
9. Resolve simple merge conflicts with guidance.
10. Use GitHub in a standard team workflow.

## Recommended Duration
3 to 4 hours for instructor-led training, including hands-on practice.

## Delivery Mode
Instructor-led workshop with live demonstrations and hands-on exercises.

## Prerequisites
Participants should:

- Know basic computer operations.
- Be comfortable using a web browser.
- Have a GitHub account.
- Have Git installed locally if command-line exercises are included.
- Have access to Visual Studio Code or another code editor if practical labs are included.

## Required Materials
- GitHub account
- Internet access
- Sample repository for practice
- Git installed on participant machine
- Code editor such as VS Code
- Training slide deck or reference notes

## Training Agenda

### Module 1: Introduction to Version Control
Topics:
- What version control is
- Why teams use version control
- Common problems solved by version control
- Difference between local version control and distributed version control
- What Git is
- What GitHub is
- Difference between Git and GitHub

Key message:
Git is the version control system. GitHub is a platform built around Git for hosting, collaboration, and project management.

### Module 2: GitHub Interface Basics
Topics:
- Dashboard and profile overview
- Repository homepage
- Code tab
- Issues tab
- Pull requests tab
- Actions tab
- Projects tab
- Wiki and Insights overview
- Repository settings basics

Participants should learn how to:
- Open a repository
- Identify branches
- View files and folders
- Read commit history
- Find open issues and pull requests

### Module 3: Repositories and Files
Topics:
- What a repository is
- Public vs private repositories
- Repository structure
- README files
- .gitignore purpose
- LICENSE files
- Default branch concept

Hands-on activity:
- Create a new repository
- Add a README
- Add a .gitignore
- Add a sample file

### Module 4: Basic Git Workflow
Topics:
- Clone
- Pull
- Add
- Commit
- Push
- Sync local and remote changes

Example workflow:
1. Clone repository locally
2. Create or edit a file
3. Stage changes
4. Commit with a meaningful message
5. Push changes to GitHub

Suggested beginner command examples:
```bash
git clone <repository-url>
git status
git add .
git commit -m "Add initial update"
git push origin main
```

### Module 5: Branching Fundamentals
Topics:
- What a branch is
- Why branches are used
- Main branch vs feature branch
- Naming conventions for branches
- Switching branches
- Keeping branches focused on one task

Hands-on activity:
- Create a branch
- Make a small change
- Push the branch

Suggested command examples:
```bash
git checkout -b feature/update-readme
git push -u origin feature/update-readme
```

### Module 6: Pull Requests and Code Review
Topics:
- What a pull request is
- Why pull requests matter
- Comparing branches
- Pull request title and description best practices
- Reviewer comments
- Approvals and requested changes
- Merging strategies overview

Participants should learn how to:
- Open a pull request
- Describe the purpose of the change
- Request review
- Respond to comments
- Merge a pull request after approval

Recommended pull request checklist:
- Clear title
- Clear summary of changes
- Linked issue if applicable
- Small and focused scope
- Review completed
- No unresolved comments

### Module 7: Issues and Work Tracking
Topics:
- What issues are used for
- Bug reports
- Feature requests
- Task tracking
- Labels
- Assignees
- Milestones
- Projects board basics

Hands-on activity:
- Create an issue
- Add labels
- Assign an owner
- Link issue to pull request

### Module 8: Collaboration Best Practices
Topics:
- Write meaningful commit messages
- Keep pull requests small
- Use branches for all work
- Pull latest changes before starting
- Review before merge
- Communicate clearly in comments
- Protect the main branch
- Avoid direct commits to main in team environments

Suggested commit message examples:
- Add login validation for empty password
- Fix typo in onboarding guide
- Update README with setup steps

### Module 9: Merge Conflicts and Basic Troubleshooting
Topics:
- What causes merge conflicts
- How to identify a conflict
- High-level conflict resolution steps
- When to ask for help
- How to avoid conflicts

Basic resolution flow:
1. Pull latest changes
2. Open conflicting files
3. Review conflict markers
4. Keep the correct code
5. Test the result
6. Commit resolved changes
7. Push updated branch

### Module 10: GitHub Security and Good Practices
Topics:
- Use strong passwords and MFA
- Do not commit secrets, passwords, or tokens
- Use .gitignore for sensitive or generated files
- Review repository access permissions
- Understand public vs private visibility
- Basic awareness of branch protection and code owners

## Key Concepts to Include on the Training Form
If your training form needs summary entries, you can use the following:

### Training Description
This beginner-level training covers GitHub fundamentals, including repositories, branches, commits, pull requests, issues, and collaboration practices. Participants will learn how GitHub supports version control and teamwork, and they will practice common workflows used in day-to-day development.

### Expected Outcomes
After the training, participants will be able to create and manage repositories, work on branches, commit and push changes, create pull requests, participate in code review, and use issues for task tracking.

### Skills Covered
- Git vs GitHub understanding
- Repository navigation
- Branching and commits
- Pull requests and code review
- Issues and project tracking
- Basic conflict resolution
- Security and collaboration best practices

### Participant Level
Beginner

### Technical Level
Entry level to foundational

### Suggested Class Size
10 to 25 participants for interactive training.

### Assessment Method
- Hands-on exercises
- Short knowledge check quiz
- Final practical task using a sample repository

## Hands-On Exercises

### Exercise 1: Create a Repository
Task:
Create a new repository with a README and a .gitignore.

Expected outcome:
Participants can create and initialize a repository in GitHub.

### Exercise 2: Clone and Commit
Task:
Clone the repository locally, add a new file, commit it, and push the change.

Expected outcome:
Participants understand the local-to-remote workflow.

### Exercise 3: Create a Branch and Open a Pull Request
Task:
Create a feature branch, make a small update, push the branch, and create a pull request.

Expected outcome:
Participants can follow a safe collaboration workflow.

### Exercise 4: Create and Manage an Issue
Task:
Create an issue for a bug or enhancement, add labels, and assign it.

Expected outcome:
Participants understand work tracking in GitHub.

### Exercise 5: Review a Pull Request
Task:
Review a teammate's pull request and leave comments or approval.

Expected outcome:
Participants understand the review process.

## Sample Quiz Questions
1. What is the difference between Git and GitHub?
2. What is the purpose of a branch?
3. Why should teams use pull requests?
4. What is an issue used for in GitHub?
5. Why should secrets never be committed to a repository?
6. What is the purpose of a README file?
7. What happens during a merge conflict?
8. Why are meaningful commit messages important?

## Suggested Answers for the Quiz
1. Git is the version control system, while GitHub is a platform for hosting Git repositories and collaborating around them.
2. A branch allows work to happen independently from the main code line.
3. Pull requests support review, discussion, and controlled merging of changes.
4. An issue is used to track bugs, enhancements, tasks, or questions.
5. Committed secrets can be exposed to others and create security risks.
6. A README explains the repository purpose, setup, and usage.
7. A merge conflict happens when Git cannot automatically combine overlapping changes.
8. Meaningful commit messages make history easier to understand and review.

## Suggested Evaluation Criteria
Participants successfully complete the training if they can:
- Create a repository
- Clone a repository locally
- Create a branch
- Commit and push changes
- Open a pull request
- Explain basic GitHub collaboration concepts

## Trainer Notes
- Keep examples simple and realistic.
- Use a shared demo repository.
- Show both browser-based and command-line workflows if possible.
- Allow time for participants to make mistakes and recover.
- Reinforce branch-based workflows and review habits.

## Common Beginner Mistakes to Cover
- Committing directly to main
- Writing unclear commit messages
- Forgetting to pull latest changes
- Pushing unfinished work without context
- Creating oversized pull requests
- Committing secrets or environment files
- Not reading reviewer comments carefully

## Recommended Follow-Up Topics
For a second-level training, consider:
- Git rebase vs merge
- Forks and upstream repositories
- GitHub Actions basics
- Protected branches and rulesets
- Release management
- CODEOWNERS
- Advanced conflict resolution
- Dependency and security scanning

## Short Version for a Training Request Form
Use this if your form needs a compact summary:

Training Name:
GitHub Fundamentals for Beginners

Audience:
New users or participants with base-level GitHub knowledge

Objective:
To provide foundational knowledge of GitHub workflows for version control and collaboration.

Topics Covered:
Repositories, branches, commits, pull requests, issues, code review, merge conflicts, and GitHub best practices.

Duration:
3 to 4 hours

Method:
Instructor-led with hands-on exercises

Outcome:
Participants will be able to use GitHub for basic repository management and team collaboration.
