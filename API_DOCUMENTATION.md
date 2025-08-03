# GitHub Actions Tutorial - API Documentation

## Overview

This repository contains a comprehensive GitHub Actions tutorial that teaches learners how to create and use GitHub Actions workflows. The tutorial progresses through 6 steps, from creating an initial workflow to triggering and merging it.

## Table of Contents

- [Workflows](#workflows)
- [Actions and Components](#actions-and-components)
- [Tutorial Step Structure](#tutorial-step-structure)
- [Dependencies and Configuration](#dependencies-and-configuration)
- [Usage Examples](#usage-examples)
- [API Reference](#api-reference)

## Workflows

### 1. Welcome Workflow (`0-welcome.yml`)

**Purpose**: Initial setup workflow that creates a branch and prepares the repository for the tutorial.

**Trigger Events**:
- `workflow_dispatch`: Manual trigger
- `push` to `main` branch

**Jobs**:

#### `get_current_step`
- **Runner**: `ubuntu-latest`
- **Purpose**: Reads current tutorial step from `.github/steps/-step.txt`
- **Outputs**: `current_step`

```yaml
steps:
  - name: Checkout
    uses: actions/checkout@v4
  - id: get_step
    run: |
      echo "current_step=$(cat ./.github/steps/-step.txt)" >> $GITHUB_OUTPUT
```

#### `on_start`
- **Runner**: `ubuntu-latest`
- **Conditions**: Repository is not template AND current step is 0
- **Purpose**: Creates `welcome-workflow` branch and updates tutorial step

**Key Actions**:
- `actions/checkout@v4` - Repository checkout with full history
- `skills/action-update-step@v2` - Updates tutorial progress

**Usage Example**:
```yaml
name: Step 0, Welcome
on:
  workflow_dispatch:
  push:
    branches:
      - main
permissions:
  contents: write
```

### 2. Create Workflow (`1-create-a-workflow.yml`)

**Purpose**: Validates that learner has created a basic workflow file.

**Trigger Events**:
- `workflow_dispatch`: Manual trigger
- `push` to `welcome-workflow` branch

**Validation**:
- Checks for `name:` field in `.github/workflows/welcome.yml`

**Key Actions**:
- `skills/action-check-file@v1` - File content validation

**Usage Example**:
```yaml
- name: Check workflow contents, name
  uses: skills/action-check-file@v1
  with:
    file: ".github/workflows/welcome.yml"
    search: "name:"
```

### 3. Add Job Workflow (`2-add-a-job.yml`)

**Purpose**: Validates that learner has added a job to their workflow.

**Validation**:
- Checks for `jobs:` field in workflow file

**Expected Workflow Structure**:
```yaml
name: Post welcome comment
on:
  pull_request:
    types: [opened]
permissions:
  pull-requests: write
jobs:
  build:
    name: Post welcome comment
    runs-on: ubuntu-latest
```

### 4. Add Actions Workflow (`3-add-actions.yml`)

**Purpose**: Validates that learner has added steps to their job.

**Validation**:
- Checks for `steps:` field in workflow file

**Expected Step Structure**:
```yaml
steps:
  - run: gh pr comment $PR_URL --body "Welcome to the repository!"
    env:
      GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      PR_URL: ${{ github.event.pull_request.html_url }}
```

### 5. Merge Pull Request Workflow (`4-merge-your-pull-request.yml`)

**Purpose**: Advances tutorial when PR is merged to main.

**Trigger Events**:
- `push` to `main` branch (after PR merge)

### 6. Trigger Workflow (`5-trigger.yml`)

**Purpose**: Completes tutorial when the learner's workflow runs successfully.

**Trigger Events**:
- `workflow_run` completion of "Post welcome comment" workflow

**Special Features**:
- Uses `workflow_run` trigger to detect when user's workflow completes
- Updates final step to completion state

## Actions and Components

### Third-Party Actions Used

#### `actions/checkout@v4`
**Purpose**: Checks out repository code
**Usage**: Standard across all workflows
**Configuration**:
```yaml
- name: Checkout
  uses: actions/checkout@v4
  with:
    fetch-depth: 0  # Gets all branches
```

#### `skills/action-update-step@v2`
**Purpose**: Updates tutorial step progress
**Parameters**:
- `token`: GitHub token for authentication
- `from_step`: Current step number
- `to_step`: Next step number
- `branch_name`: Target branch for step update

**Usage Example**:
```yaml
- name: Update to step 1
  uses: skills/action-update-step@v2
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    from_step: 0
    to_step: 1
    branch_name: welcome-workflow
```

#### `skills/action-check-file@v1`
**Purpose**: Validates file content contains required text
**Parameters**:
- `file`: Path to file to check
- `search`: Text to search for

**Usage Example**:
```yaml
- name: Check workflow contents, name
  uses: skills/action-check-file@v1
  with:
    file: ".github/workflows/welcome.yml"
    search: "name:"
```

### Shell Commands and Scripts

#### Step Detection Script
```bash
echo "current_step=$(cat ./.github/steps/-step.txt)" >> $GITHUB_OUTPUT
```

#### Branch Creation and Git Operations
```bash
# Make sure we are on step 0
if [ "$(cat .github/steps/-step.txt)" != 0 ]; then
  echo "Current step is not 0"
  exit 0
fi

# Make a branch
BRANCH=welcome-workflow
git checkout -b $BRANCH

# Configure git
git config user.name github-actions[bot]
git config user.email github-actions[bot]@users.noreply.github.com

# Create empty commit
git commit --allow-empty --message="Create an empty commit"

# Push branch
git push --set-upstream origin $BRANCH

# Restore main
git checkout main
```

## Tutorial Step Structure

### Step Files

Each step has corresponding files in `.github/steps/`:

1. **`0-welcome.md`** - Initial welcome message
2. **`1-create-a-workflow.md`** - Instructions for creating workflow file
3. **`2-add-a-job.md`** - Instructions for adding jobs
4. **`3-add-actions.md`** - Instructions for adding steps/actions
5. **`4-merge-your-pull-request.md`** - Instructions for merging
6. **`5-trigger.md`** - Instructions for triggering workflow
7. **`X-finish.md`** - Completion message

### Step Progression Logic

```yaml
# Standard step check pattern
if: >-
  ${{ !github.event.repository.is_template
      && needs.get_current_step.outputs.current_step == STEP_NUMBER }}
```

**Conditions**:
- Repository is not a template
- Current step matches expected step number

## Dependencies and Configuration

### Dependabot Configuration (`.github/dependabot.yml`)

```yaml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "monthly"
```

**Purpose**: Automatically updates GitHub Actions to latest versions monthly

### Required Permissions

#### Workflow Permissions
```yaml
permissions:
  contents: write  # Update README and step files
  pull-requests: write  # Comment on PRs (for learner workflow)
```

#### Repository Settings
- Actions must be enabled
- Workflows must have write permissions to repository

## Usage Examples

### Creating a New Tutorial Step

1. **Add step workflow** in `.github/workflows/`:
```yaml
name: Step N, Description
on:
  workflow_dispatch:
  push:
    branches:
      - target-branch
permissions:
  contents: write
jobs:
  get_current_step:
    # Standard step detection job
  on_step_action:
    needs: get_current_step
    if: >-
      ${{ !github.event.repository.is_template
          && needs.get_current_step.outputs.current_step == N }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      # Validation steps
      - name: Update to next step
        uses: skills/action-update-step@v2
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          from_step: N
          to_step: N+1
```

2. **Add step documentation** in `.github/steps/N-description.md`

3. **Update step tracking** in `.github/steps/-step.txt`

### Implementing File Validation

```yaml
- name: Check for required content
  uses: skills/action-check-file@v1
  with:
    file: "path/to/file"
    search: "required text or pattern"
```

### Creating Branch-Specific Workflows

```yaml
on:
  push:
    branches:
      - specific-branch-name
```

### Using Workflow Run Triggers

```yaml
on:
  workflow_run:
    workflows:
      - "Workflow Name to Watch"
    types:
      - completed
```

## API Reference

### Environment Variables

#### Available in All Workflows
- `GITHUB_TOKEN`: Automatic token for GitHub API access
- `GITHUB_REPOSITORY`: Current repository name
- `GITHUB_EVENT_NAME`: Event that triggered workflow

#### Custom Environment Variables
- `PR_URL`: Pull request URL (in learner workflow)

### Outputs

#### `get_current_step` Job Output
- **Name**: `current_step`
- **Type**: String
- **Description**: Current tutorial step number (0-5 or X)
- **Usage**: `${{ needs.get_current_step.outputs.current_step }}`

### Contexts

#### GitHub Context Usage
```yaml
# Repository information
${{ github.event.repository.is_template }}

# Pull request information
${{ github.event.pull_request.html_url }}

# Token access
${{ secrets.GITHUB_TOKEN }}
```

### File System Structure

```
.github/
├── workflows/
│   ├── 0-welcome.yml                    # Initial setup
│   ├── 1-create-a-workflow.yml          # Workflow creation validation
│   ├── 2-add-a-job.yml                  # Job addition validation
│   ├── 3-add-actions.yml                # Actions addition validation
│   ├── 4-merge-your-pull-request.yml    # Merge detection
│   └── 5-trigger.yml                    # Completion detection
├── steps/
│   ├── -step.txt                        # Current step tracker
│   ├── 0-welcome.md                     # Step 0 instructions
│   ├── 1-create-a-workflow.md           # Step 1 instructions
│   ├── 2-add-a-job.md                   # Step 2 instructions
│   ├── 3-add-actions.md                 # Step 3 instructions
│   ├── 4-merge-your-pull-request.md     # Step 4 instructions
│   ├── 5-trigger.md                     # Step 5 instructions
│   └── X-finish.md                      # Completion message
└── dependabot.yml                       # Dependency updates
```

## Error Handling and Troubleshooting

### Common Issues

1. **Workflow not triggering**
   - Check branch names match trigger conditions
   - Verify step number is correct
   - Ensure repository is not a template

2. **File validation failing**
   - Check exact file path and content
   - Verify YAML syntax is correct
   - Ensure required text exists

3. **Step progression stuck**
   - Check `.github/steps/-step.txt` content
   - Verify previous step completed successfully
   - Check workflow run logs in Actions tab

### Debug Information

#### Checking Current Step
```bash
cat .github/steps/-step.txt
```

#### Viewing Workflow Logs
1. Go to repository Actions tab
2. Click on workflow run
3. Expand job and step logs

## Best Practices

### Workflow Design
1. Always include step validation logic
2. Use conditional execution with `if` statements
3. Include proper error handling
4. Set appropriate permissions

### File Validation
1. Search for specific, unique text patterns
2. Use exact file paths
3. Test validation logic thoroughly

### Branch Management
1. Use descriptive branch names
2. Include branch creation in setup steps
3. Clean up branches after completion

### Security
1. Use `secrets.GITHUB_TOKEN` for authentication
2. Set minimal required permissions
3. Validate user input in file checks

## Contributing

When extending this tutorial:

1. Follow the established workflow pattern
2. Add comprehensive step documentation
3. Include proper validation steps
4. Test with template repository
5. Update this documentation

## License

This project is licensed under the MIT License - see the LICENSE file for details.