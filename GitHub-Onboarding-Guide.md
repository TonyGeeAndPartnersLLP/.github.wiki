## 1)	GitHub
GitHub is a cloud-based platform for version control and collaboration, built around Git. It enables teams to manage code, track changes, and work together efficiently across projects.

## 2) Repository
A repository (repo) is a container for your project’s files, history, and configuration. It can represent:
- A single application
- A set of related automation scripts
- A microservice or module within a larger system
Use repositories to group major application changes or related components under a unified structure.

### a.	Setting up a repository:
To create a repository:
- Navigate to GitHub and click New Repository
- Provide a name, description, and choose visibility (public/private)
- Optionally initialize with a README, ‘.gitignore`, and license

### b.	Managing Multiple Projects in One Repository
If you're managing multiple projects within a single repo:
- Organize them using folders for clarity
- To create a folder:
  - Click Add file > Create new file
  - Use folder syntax like `<folder name>/README.md`
  - When committed, GitHub automatically creates the folder structure

## 3) Branching Strategy: GitHub Flow
We adopt GitHub Flow,  lightweight and streamlined branching strategy ideal for continuous delivery and team collaboration. It follows a simple set of practices:
Main branch (`main`) always reflects production-ready code
Feature branches are created for each task or enhancement
Changes are developed, reviewed, and merged via pull requests

<img width="940" height="523" alt="image" src="https://github.com/user-attachments/assets/2bcad413-d7f1-496c-abf4-bf26ce2a5c3f" />

## 4) Project Workflow
### 1. Work with Repository
Create a new repo or use an existing repo.
Create a feature branch with a descriptive name. Ex:  feature/<short-description>
### 2. Development
Commit changes regularly to your feature branch
Push updates to GitHub to maintain version history and enable collaboration
### 3. Code Review & Release
- Open a pull request (PR) for peer review
- After approval, merge into the `main` branch
- Release the compiled solution to production
- Use tags or release notes to track version history

<img width="996" height="235" alt="image" src="https://github.com/user-attachments/assets/63175ac3-dda8-4f0f-9cc1-fbf320e4c13e" />

## Note: When you Clone the repository to your local machine, the code is now stored locally on your PC and this is your personal working copy.



