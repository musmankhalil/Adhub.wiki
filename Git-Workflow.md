# Git Workflow

This document outlines the Git workflow for the AdScale Portal project. Following these guidelines ensures a consistent and organized development process.

## Branch Structure

Our project uses a Git branching model based on [GitFlow](https://nvie.com/posts/a-successful-git-branching-model/) with some modifications:

```
┌─────────────┐                              ┌──────────┐
│             │                              │          │
│   master    ├─────────────────────────────►│  v1.0.0  │
│             │                              │          │
└──────┬──────┘                              └──────────┘
       │
       │ merge release branch
       │
┌──────▼──────┐         ┌──────────────────────────────┐
│             │         │                              │
│   develop   ◄─────────┤  feature/campaign-creation   │
│             │         │                              │
└──────┬──────┘         └──────────────────────────────┘
       │
       │ create release branch          ┌────────────────────────┐
       │                                │                        │
┌──────▼────────┐                       │  bugfix/login-error    │
│               │                       │                        │
│ release/1.0.0 ◄───────────────────────┘                        │
│               │                                                │
└───────────────┘                                                │
       │                                                         │
       │ hotfix                                                  │
       │                                                         │
┌──────▼──────┐                                                  │
│             │                                                  │
│   hotfix    ├──────────────────────────────────────────────────┘
│             │
└─────────────┘
```

### Main Branches

1. **`master`**
   - Always contains production-ready code
   - Tagged with version numbers for releases
   - Never commit directly to `master`

2. **`develop`**
   - Main development branch
   - Contains the latest delivered development changes
   - Code in `develop` should always be in a deployable state

### Supporting Branches

3. **Feature Branches**
   - Branch from: `develop`
   - Merge back to: `develop`
   - Naming convention: `feature/[issue-number]-[short-description]`
   - Purpose: Development of new features

4. **Release Branches**
   - Branch from: `develop`
   - Merge back to: `develop` and `master`
   - Naming convention: `release/[version]`
   - Purpose: Preparation for a new production release

5. **Bugfix Branches**
   - Branch from: `develop` or `release/*`
   - Merge back to: branch it was created from
   - Naming convention: `bugfix/[issue-number]-[short-description]`
   - Purpose: Fixing bugs in the development or release branch

6. **Hotfix Branches**
   - Branch from: `master`
   - Merge back to: `develop` and `master`
   - Naming convention: `hotfix/[issue-number]-[short-description]`
   - Purpose: Fixing critical bugs in production

## Workflow Process

### Feature Development

1. **Create a Feature Branch**
   ```bash
   # Ensure you're on the develop branch
   git checkout develop
   git pull origin develop
   
   # Create a feature branch
   git checkout -b feature/123-campaign-creation
   ```

2. **Work on the Feature**
   - Commit regularly with meaningful commit messages
   - Keep commits focused on specific changes
   - Follow the [commit message format](#commit-message-format)

3. **Stay Up to Date with `develop`**
   ```bash
   # Fetch latest changes from develop
   git fetch origin develop
   
   # Rebase your feature branch on top of develop
   git rebase origin/develop
   
   # Resolve any conflicts that arise
   ```

4. **Push Feature Branch to Remote**
   ```bash
   git push origin feature/123-campaign-creation
   ```

5. **Create Pull Request**
   - Create a PR from your feature branch to `develop`
   - Fill in the PR template with details about the changes
   - Request reviews from relevant team members
   - Address any review comments

6. **Merge to `develop`**
   - Once approved, merge the PR to `develop` using the GitHub UI
   - Use "Squash and merge" option to keep the history clean
   - Delete the feature branch after merging

### Bug Fixing

1. **Create a Bugfix Branch**
   ```bash
   # For bugs in development
   git checkout develop
   git pull origin develop
   git checkout -b bugfix/124-login-error
   
   # For bugs in a release branch
   git checkout release/1.0.0
   git pull origin release/1.0.0
   git checkout -b bugfix/124-login-error
   ```

2. **Fix the Bug**
   - Make the necessary changes to fix the bug
   - Write tests to verify the fix
   - Commit with a clear message describing the fix

3. **Create Pull Request**
   - Create a PR to the branch the bugfix was created from
   - Provide details about the bug and how it was fixed
   - Reference the issue number in the PR description

4. **Merge the Fix**
   - Once approved, merge the PR
   - Delete the bugfix branch after merging

### Release Process

1. **Create a Release Branch**
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b release/1.0.0
   ```

2. **Prepare the Release**
   - Update version numbers in the codebase
   - Update CHANGELOG.md with details of the release
   - Make any necessary last-minute fixes directly on the release branch
   - Create bugfix branches for significant fixes

3. **Test the Release**
   - Deploy the release branch to a staging environment
   - Perform thorough testing
   - Fix any issues found

4. **Finalize the Release**
   ```bash
   # Merge to master
   git checkout master
   git pull origin master
   git merge --no-ff release/1.0.0
   git tag -a v1.0.0 -m "Version 1.0.0"
   git push origin master --tags
   
   # Merge back to develop
   git checkout develop
   git pull origin develop
   git merge --no-ff release/1.0.0
   git push origin develop
   
   # Delete the release branch
   git branch -d release/1.0.0
   git push origin --delete release/1.0.0
   ```

### Hotfix Process

1. **Create a Hotfix Branch**
   ```bash
   git checkout master
   git pull origin master
   git checkout -b hotfix/125-critical-issue
   ```

2. **Implement the Hotfix**
   - Make the necessary changes to fix the critical issue
   - Update version number (e.g., from 1.0.0 to 1.0.1)
   - Update CHANGELOG.md

3. **Finalize the Hotfix**
   ```bash
   # Merge to master
   git checkout master
   git pull origin master
   git merge --no-ff hotfix/125-critical-issue
   git tag -a v1.0.1 -m "Version 1.0.1"
   git push origin master --tags
   
   # Merge to develop
   git checkout develop
   git pull origin develop
   git merge --no-ff hotfix/125-critical-issue
   git push origin develop
   
   # Delete the hotfix branch
   git branch -d hotfix/125-critical-issue
   git push origin --delete hotfix/125-critical-issue
   ```

## Commit Message Format

We follow a standardized commit message format to maintain a clear and organized git history:

```
[type]: [summary]

[optional body]

[optional footer]
```

### Types

- **feat**: A new feature
- **fix**: A bug fix
- **docs**: Documentation only changes
- **style**: Changes that do not affect the meaning of the code (formatting, white-space, etc.)
- **refactor**: A code change that neither fixes a bug nor adds a feature
- **perf**: A code change that improves performance
- **test**: Adding missing tests or correcting existing tests
- **chore**: Changes to the build process or auxiliary tools and libraries

### Examples

```
feat: add campaign creation wizard

Implement multi-step wizard for creating campaigns across 
multiple ad platforms with unified interface.

Closes #123
```

```
fix: resolve authentication token refresh issue

The JWT refresh mechanism was failing when the token was close 
to expiration. This fix adds a buffer time to ensure tokens 
are refreshed before they expire.

Fixes #124
```

## Pull Request Process

1. **Create a Pull Request**
   - Use the PR template to provide information about the changes
   - Reference related issues using keywords like "Closes #123", "Fixes #124"
   - Add relevant labels to categorize the PR

2. **PR Template**
   ```markdown
   ## Description
   [Provide a brief description of the changes in this PR]
   
   ## Related Issues
   - Closes #123
   
   ## Type of Change
   - [ ] Bug fix
   - [ ] New feature
   - [ ] Breaking change
   - [ ] Documentation update
   
   ## How Has This Been Tested?
   [Describe the tests you ran to verify your changes]
   
   ## Checklist
   - [ ] My code follows the project's coding standards
   - [ ] I have added tests to cover my changes
   - [ ] All new and existing tests passed
   - [ ] I have updated the documentation accordingly
   - [ ] My changes generate no new warnings
   ```

3. **Code Review Process**
   - At least one approval is required before merging
   - Address all review comments
   - Reviewers should focus on:
     - Code correctness
     - Code quality and adherence to standards
     - Test coverage
     - Documentation

4. **Merge Strategy**
   - Use "Squash and merge" for feature branches to keep history clean
   - Use "Merge commit" for release and hotfix branches to preserve history

## Git Best Practices

1. **Keep Commits Focused**
   - Each commit should represent a single logical change
   - Avoid mixing unrelated changes in a single commit

2. **Write Meaningful Commit Messages**
   - Use imperative mood in the subject line
   - Limit the subject line to 50 characters
   - Provide detailed description in the body if necessary

3. **Rebase vs. Merge**
   - Use rebase to keep your feature branch up to date with `develop`
   - Use merge (--no-ff) when integrating branches into main branches

4. **Don't Commit Generated Files**
   - Keep build artifacts, dependencies, and generated files out of the repository
   - Ensure `.gitignore` is properly configured

5. **Protect Sensitive Information**
   - Never commit sensitive information (API keys, passwords, etc.)
   - Use environment variables and `.env` files (excluded from git)

6. **Use Git Hooks**
   - Configure pre-commit hooks to run linters and formatters
   - Use pre-push hooks to run tests

## Related Documentation
- [Development Guidelines](Development-Guidelines)
- [Coding Standards](Coding-Standards)
- [Environment Setup](Environment-Setup)