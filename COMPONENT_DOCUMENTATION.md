# Component Documentation - Reusable Patterns and Functions

## Overview

This document details the reusable components, patterns, and functions found in the GitHub Actions tutorial repository. These components can be extracted and adapted for other GitHub Actions workflows and educational projects.

## Table of Contents

- [Core Components](#core-components)
- [Reusable Workflow Patterns](#reusable-workflow-patterns)
- [Utility Functions](#utility-functions)
- [Tutorial System Components](#tutorial-system-components)
- [Validation Components](#validation-components)
- [Example Implementations](#example-implementations)

## Core Components

### 1. Step Tracker Component

**Purpose**: Tracks and manages tutorial progression through numbered steps.

**Files**: 
- `.github/steps/-step.txt` (state storage)
- Step detection logic in all workflows

**Interface**:
```yaml
# Input: File read
current_step: $(cat ./.github/steps/-step.txt)

# Output: Job output
outputs:
  current_step: ${{ steps.get_step.outputs.current_step }}
```

**Implementation**:
```yaml
get_current_step:
  name: Check current step number
  runs-on: ubuntu-latest
  steps:
    - name: Checkout
      uses: actions/checkout@v4
    - id: get_step
      run: |
        echo "current_step=$(cat ./.github/steps/-step.txt)" >> $GITHUB_OUTPUT
  outputs:
    current_step: ${{ steps.get_step.outputs.current_step }}
```

**Usage**:
```yaml
jobs:
  get_current_step:
    # ... implementation above
  
  main_job:
    needs: get_current_step
    if: ${{ needs.get_current_step.outputs.current_step == '1' }}
    # ... rest of job
```

### 2. Conditional Execution Component

**Purpose**: Prevents workflows from running on template repositories and enforces step ordering.

**Pattern**:
```yaml
if: >-
  ${{ !github.event.repository.is_template
      && needs.get_current_step.outputs.current_step == EXPECTED_STEP }}
```

**Parameters**:
- `github.event.repository.is_template`: Boolean indicating template repository
- `EXPECTED_STEP`: String/number representing required step

**Reusable Function**:
```yaml
# Macro: conditional_execution(step_number)
if: >-
  ${{ !github.event.repository.is_template
      && needs.get_current_step.outputs.current_step == step_number }}
```

### 3. Branch Management Component

**Purpose**: Creates and manages tutorial branches programmatically.

**Implementation**:
```bash
# Function: create_tutorial_branch(branch_name)
create_tutorial_branch() {
  local BRANCH=$1
  
  echo "Creating branch: $BRANCH"
  git checkout -b $BRANCH
  
  echo "Configuring git user"
  git config user.name github-actions[bot]
  git config user.email github-actions[bot]@users.noreply.github.com
  
  echo "Creating initial commit"
  git commit --allow-empty --message="Create an empty commit"
  
  echo "Pushing branch"
  git push --set-upstream origin $BRANCH
  
  echo "Returning to main"
  git checkout main
}
```

**Usage Example**:
```yaml
- name: Prepare a branch, and file
  run: |
    # Step validation
    if [ "$(cat .github/steps/-step.txt)" != 0 ]; then
      echo "Current step is not 0"
      exit 0
    fi
    
    # Create branch
    BRANCH=welcome-workflow
    git checkout -b $BRANCH
    git config user.name github-actions[bot]
    git config user.email github-actions[bot]@users.noreply.github.com
    git commit --allow-empty --message="Create an empty commit"
    git push --set-upstream origin $BRANCH
    git checkout main
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Reusable Workflow Patterns

### 1. Tutorial Step Workflow Template

**Purpose**: Standardized pattern for creating tutorial step workflows.

**Template**:
```yaml
name: Step {{STEP_NUMBER}}, {{DESCRIPTION}}

on:
  workflow_dispatch:
  push:
    branches:
      - {{TARGET_BRANCH}}

permissions:
  contents: write

jobs:
  get_current_step:
    name: Check current step number
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - id: get_step
        run: |
          echo "current_step=$(cat ./.github/steps/-step.txt)" >> $GITHUB_OUTPUT
    outputs:
      current_step: ${{ steps.get_step.outputs.current_step }}

  {{JOB_NAME}}:
    name: {{JOB_DESCRIPTION}}
    needs: get_current_step
    if: >-
      ${{ !github.event.repository.is_template
          && needs.get_current_step.outputs.current_step == {{STEP_NUMBER}} }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0
      
      # Custom validation steps here
      {{VALIDATION_STEPS}}
      
      - name: Update to step {{NEXT_STEP}}
        uses: skills/action-update-step@v2
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          from_step: {{STEP_NUMBER}}
          to_step: {{NEXT_STEP}}
          branch_name: {{BRANCH_NAME}}
```

**Parameters**:
- `{{STEP_NUMBER}}`: Current step number
- `{{DESCRIPTION}}`: Human-readable step description
- `{{TARGET_BRANCH}}`: Branch that triggers the workflow
- `{{JOB_NAME}}`: Unique job identifier
- `{{JOB_DESCRIPTION}}`: Human-readable job description
- `{{VALIDATION_STEPS}}`: Custom validation logic
- `{{NEXT_STEP}}`: Next step number
- `{{BRANCH_NAME}}`: Branch for step updates

### 2. File Validation Pattern

**Purpose**: Validates that learners have created required files with correct content.

**Pattern**:
```yaml
- name: Check {{DESCRIPTION}}
  uses: skills/action-check-file@v1
  with:
    file: "{{FILE_PATH}}"
    search: "{{REQUIRED_CONTENT}}"
```

**Advanced Validation Pattern**:
```yaml
# Multiple validations
- name: Validate workflow structure
  run: |
    # Check file exists
    if [ ! -f "{{FILE_PATH}}" ]; then
      echo "Error: File {{FILE_PATH}} not found"
      exit 1
    fi
    
    # Check required content
    if ! grep -q "{{PATTERN_1}}" "{{FILE_PATH}}"; then
      echo "Error: Missing required content: {{PATTERN_1}}"
      exit 1
    fi
    
    if ! grep -q "{{PATTERN_2}}" "{{FILE_PATH}}"; then
      echo "Error: Missing required content: {{PATTERN_2}}"
      exit 1
    fi
    
    echo "Validation successful"
```

### 3. Multi-Trigger Workflow Pattern

**Purpose**: Workflows that respond to multiple trigger types.

**Pattern**:
```yaml
on:
  workflow_dispatch:  # Manual trigger
  push:
    branches:
      - {{TARGET_BRANCH}}
  pull_request:  # Optional: PR trigger
    types: [opened, synchronize]
  workflow_run:  # Optional: Workflow completion trigger
    workflows:
      - "{{DEPENDENT_WORKFLOW}}"
    types:
      - completed
```

## Utility Functions

### 1. Step Detection Function

**Purpose**: Reads current step from file system.

```bash
# Function: get_current_step()
get_current_step() {
  if [ -f ".github/steps/-step.txt" ]; then
    cat .github/steps/-step.txt
  else
    echo "0"  # Default to step 0
  fi
}

# Usage in workflow
current_step=$(get_current_step)
echo "current_step=$current_step" >> $GITHUB_OUTPUT
```

### 2. Step Validation Function

**Purpose**: Validates step prerequisites before execution.

```bash
# Function: validate_step(expected_step)
validate_step() {
  local expected_step=$1
  local current_step=$(cat .github/steps/-step.txt 2>/dev/null || echo "0")
  
  if [ "$current_step" != "$expected_step" ]; then
    echo "Step validation failed. Expected: $expected_step, Current: $current_step"
    exit 0  # Exit gracefully, don't fail the workflow
  fi
  
  echo "Step validation passed: $current_step"
}

# Usage
validate_step "2"
```

### 3. Git Configuration Function

**Purpose**: Standardized git configuration for automated commits.

```bash
# Function: configure_git_bot()
configure_git_bot() {
  git config user.name github-actions[bot]
  git config user.email github-actions[bot]@users.noreply.github.com
}

# Function: safe_commit(message, allow_empty=true)
safe_commit() {
  local message=$1
  local allow_empty=${2:-true}
  
  configure_git_bot
  
  if [ "$allow_empty" = "true" ]; then
    git commit --allow-empty --message="$message"
  else
    git commit --message="$message"
  fi
}
```

### 4. File Existence Checker

**Purpose**: Safely checks for file existence and content.

```bash
# Function: check_file_content(file_path, required_text)
check_file_content() {
  local file_path=$1
  local required_text=$2
  
  if [ ! -f "$file_path" ]; then
    echo "Error: File $file_path does not exist"
    return 1
  fi
  
  if ! grep -q "$required_text" "$file_path"; then
    echo "Error: Required text '$required_text' not found in $file_path"
    return 1
  fi
  
  echo "File validation successful: $file_path contains '$required_text'"
  return 0
}
```

## Tutorial System Components

### 1. Step Documentation Manager

**Purpose**: Manages step-by-step documentation files.

**Structure**:
```
.github/steps/
├── -step.txt           # Current step indicator
├── 0-welcome.md        # Step 0 instructions
├── 1-step-name.md      # Step 1 instructions
├── 2-step-name.md      # Step 2 instructions
├── ...
└── X-finish.md         # Completion instructions
```

**Interface**:
```bash
# Function: get_step_documentation(step_number)
get_step_documentation() {
  local step=$1
  local step_file=".github/steps/${step}-*.md"
  
  if ls $step_file 1> /dev/null 2>&1; then
    echo $step_file
  else
    echo ".github/steps/X-finish.md"  # Default to finish
  fi
}
```

### 2. Progress Tracking Component

**Purpose**: Tracks learner progress through the tutorial.

**Implementation**:
```yaml
# Action: Update tutorial step
- name: Update to step {{NEXT_STEP}}
  uses: skills/action-update-step@v2
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    from_step: {{CURRENT_STEP}}
    to_step: {{NEXT_STEP}}
    branch_name: {{TARGET_BRANCH}}
```

**Parameters**:
- `token`: GitHub authentication token
- `from_step`: Current step identifier
- `to_step`: Next step identifier  
- `branch_name`: Branch where step update occurs

### 3. Completion Detection Component

**Purpose**: Detects when tutorial objectives are completed.

**Workflow Run Trigger**:
```yaml
on:
  workflow_run:
    workflows:
      - "{{LEARNER_WORKFLOW_NAME}}"
    types:
      - completed
```

**Multiple Completion Conditions**:
```yaml
jobs:
  check_completion:
    runs-on: ubuntu-latest
    steps:
      - name: Check workflow success
        run: |
          if [ "${{ github.event.workflow_run.conclusion }}" == "success" ]; then
            echo "Workflow completed successfully"
            echo "completed=true" >> $GITHUB_OUTPUT
          else
            echo "Workflow failed or was cancelled"
            echo "completed=false" >> $GITHUB_OUTPUT
          fi
        id: check_status
    outputs:
      completed: ${{ steps.check_status.outputs.completed }}
  
  on_completion:
    needs: check_completion
    if: ${{ needs.check_completion.outputs.completed == 'true' }}
    # ... completion actions
```

## Validation Components

### 1. YAML Syntax Validator

**Purpose**: Validates YAML syntax in learner-created files.

```bash
# Function: validate_yaml(file_path)
validate_yaml() {
  local file_path=$1
  
  # Check if file exists
  if [ ! -f "$file_path" ]; then
    echo "Error: YAML file $file_path not found"
    return 1
  fi
  
  # Validate YAML syntax (requires yq or python)
  if command -v yq >/dev/null; then
    if ! yq eval '.' "$file_path" >/dev/null 2>&1; then
      echo "Error: Invalid YAML syntax in $file_path"
      return 1
    fi
  elif command -v python >/dev/null; then
    if ! python -c "import yaml; yaml.safe_load(open('$file_path'))" 2>/dev/null; then
      echo "Error: Invalid YAML syntax in $file_path"
      return 1
    fi
  else
    echo "Warning: Cannot validate YAML syntax (no yq or python available)"
  fi
  
  echo "YAML validation successful: $file_path"
  return 0
}
```

### 2. Workflow Structure Validator

**Purpose**: Validates GitHub Actions workflow structure.

```bash
# Function: validate_workflow_structure(workflow_path)
validate_workflow_structure() {
  local workflow_path=$1
  
  # Required fields for a basic workflow
  local required_fields=("name" "on" "jobs")
  
  for field in "${required_fields[@]}"; do
    if ! grep -q "^${field}:" "$workflow_path"; then
      echo "Error: Missing required field '$field' in $workflow_path"
      return 1
    fi
  done
  
  # Check for at least one job
  if ! grep -A 10 "^jobs:" "$workflow_path" | grep -q "runs-on:"; then
    echo "Error: No valid jobs found in $workflow_path"
    return 1
  fi
  
  echo "Workflow structure validation successful: $workflow_path"
  return 0
}
```

### 3. Content Validation Component

**Purpose**: Flexible content validation with multiple patterns.

```yaml
- name: Validate multiple requirements
  run: |
    file_path="${{ env.TARGET_FILE }}"
    
    # Array of required patterns
    patterns=(
      "name:"
      "on:"
      "jobs:"
      "runs-on:"
    )
    
    # Validate each pattern
    for pattern in "${patterns[@]}"; do
      if ! grep -q "$pattern" "$file_path"; then
        echo "Error: Missing required pattern: $pattern"
        exit 1
      fi
      echo "✓ Found required pattern: $pattern"
    done
    
    echo "All validation checks passed!"
  env:
    TARGET_FILE: ".github/workflows/welcome.yml"
```

## Example Implementations

### 1. Custom Tutorial Step

**Complete Example**: Adding a new step to the tutorial

```yaml
# File: .github/workflows/6-custom-step.yml
name: Step 6, Custom validation

on:
  workflow_dispatch:
  push:
    branches:
      - main

permissions:
  contents: write

jobs:
  get_current_step:
    name: Check current step number
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - id: get_step
        run: |
          echo "current_step=$(cat ./.github/steps/-step.txt)" >> $GITHUB_OUTPUT
    outputs:
      current_step: ${{ steps.get_step.outputs.current_step }}

  on_custom_validation:
    name: Custom validation step
    needs: get_current_step
    if: >-
      ${{ !github.event.repository.is_template
          && needs.get_current_step.outputs.current_step == 6 }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      # Custom validation logic
      - name: Validate custom requirements
        run: |
          # Check for multiple files
          required_files=(
            ".github/workflows/welcome.yml"
            "README.md"
          )
          
          for file in "${required_files[@]}"; do
            if [ ! -f "$file" ]; then
              echo "Error: Required file missing: $file"
              exit 1
            fi
            echo "✓ Found required file: $file"
          done
          
          # Validate workflow content
          workflow_file=".github/workflows/welcome.yml"
          required_content=(
            "name: Post welcome comment"
            "on:"
            "pull_request:"
            "jobs:"
            "steps:"
          )
          
          for content in "${required_content[@]}"; do
            if ! grep -q "$content" "$workflow_file"; then
              echo "Error: Missing content in workflow: $content"
              exit 1
            fi
            echo "✓ Found required content: $content"
          done
          
          echo "All validations passed!"

      - name: Update to completion
        uses: skills/action-update-step@v2
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          from_step: 6
          to_step: X
          branch_name: main
```

### 2. Reusable Validation Action

**Purpose**: Custom action for common validation tasks

```yaml
# File: .github/actions/validate-workflow/action.yml
name: 'Validate Workflow File'
description: 'Validates GitHub Actions workflow files'
inputs:
  workflow-path:
    description: 'Path to workflow file'
    required: true
  required-fields:
    description: 'Comma-separated list of required fields'
    required: false
    default: 'name,on,jobs'

runs:
  using: 'composite'
  steps:
    - name: Validate workflow
      shell: bash
      run: |
        workflow_path="${{ inputs.workflow-path }}"
        required_fields="${{ inputs.required-fields }}"
        
        # Check file exists
        if [ ! -f "$workflow_path" ]; then
          echo "Error: Workflow file not found: $workflow_path"
          exit 1
        fi
        
        # Split required fields and validate
        IFS=',' read -ra fields <<< "$required_fields"
        for field in "${fields[@]}"; do
          if ! grep -q "^${field}:" "$workflow_path"; then
            echo "Error: Missing required field '$field'"
            exit 1
          fi
          echo "✓ Found required field: $field"
        done
        
        echo "Workflow validation successful!"
```

**Usage**:
```yaml
- name: Validate learner workflow
  uses: ./.github/actions/validate-workflow
  with:
    workflow-path: '.github/workflows/welcome.yml'
    required-fields: 'name,on,jobs,permissions'
```

### 3. Advanced Step Management

**Purpose**: More sophisticated step management with rollback capabilities

```yaml
- name: Advanced step management
  run: |
    current_step=$(cat .github/steps/-step.txt)
    target_step="${{ env.TARGET_STEP }}"
    
    # Validate step progression
    if [ "$current_step" -gt "$target_step" ]; then
      echo "Warning: Moving backwards from step $current_step to $target_step"
    fi
    
    # Create backup of current step
    echo "$current_step" > ".github/steps/-step.backup"
    
    # Update step
    echo "$target_step" > ".github/steps/-step.txt"
    
    # Log step change
    echo "Step updated: $current_step → $target_step"
    
    # Optional: Update README with new step content
    if [ -f ".github/steps/${target_step}-*.md" ]; then
      step_file=$(ls .github/steps/${target_step}-*.md | head -1)
      if [ -f "$step_file" ]; then
        # Replace README content with step content
        cp "$step_file" README.md
        echo "README updated with step $target_step content"
      fi
    fi
  env:
    TARGET_STEP: "2"
```

## Integration Guidelines

### 1. Adding Components to Existing Projects

1. **Extract the component code** from the examples above
2. **Adapt configuration values** (step numbers, file paths, etc.)
3. **Test with a template repository** before deployment
4. **Document any customizations** needed

### 2. Customization Points

- **Step numbering scheme**: Can use numeric, alphabetic, or semantic versioning
- **File validation patterns**: Adapt search patterns for different file types
- **Branch naming**: Customize branch names for different tutorial flows
- **Trigger events**: Modify triggers based on learning objectives

### 3. Testing Components

```yaml
# Test workflow for validating components
name: Test Tutorial Components

on:
  push:
    paths:
      - '.github/workflows/**'
      - '.github/steps/**'

jobs:
  test_step_detection:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Test step detection
        run: |
          # Test step detection function
          source .github/scripts/step-functions.sh
          current_step=$(get_current_step)
          echo "Current step detected: $current_step"
          
          # Validate step format
          if [[ ! "$current_step" =~ ^[0-9X]$ ]]; then
            echo "Error: Invalid step format: $current_step"
            exit 1
          fi
```

This comprehensive component documentation provides reusable patterns and functions that can be extracted and adapted for other GitHub Actions workflows and educational projects. Each component is designed to be modular and customizable for different use cases.