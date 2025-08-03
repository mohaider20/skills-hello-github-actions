# Usage Examples and Implementation Guide

## Overview

This document provides practical, copy-paste examples for implementing and using the GitHub Actions tutorial components. Each example includes complete working code and step-by-step implementation instructions.

## Table of Contents

- [Quick Start Examples](#quick-start-examples)
- [Workflow Implementation Examples](#workflow-implementation-examples)
- [Step Management Examples](#step-management-examples)
- [Validation Examples](#validation-examples)
- [Advanced Patterns](#advanced-patterns)
- [Integration Examples](#integration-examples)

## Quick Start Examples

### 1. Basic Tutorial Step Workflow

**Use Case**: Create a new tutorial step that validates file creation

```yaml
# File: .github/workflows/4-validate-file.yml
name: Step 4, Validate Configuration File

on:
  workflow_dispatch:
  push:
    branches:
      - tutorial-branch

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

  validate_file:
    name: Validate configuration file
    needs: get_current_step
    if: >-
      ${{ !github.event.repository.is_template
          && needs.get_current_step.outputs.current_step == 4 }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Check if config file exists
        uses: skills/action-check-file@v1
        with:
          file: "config/settings.yml"
          search: "version:"

      - name: Update to step 5
        uses: skills/action-update-step@v2
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          from_step: 4
          to_step: 5
          branch_name: tutorial-branch
```

### 2. Simple File Content Validation

**Use Case**: Validate that a learner has added required content to a file

```yaml
- name: Validate README content
  run: |
    # Check if README.md exists
    if [ ! -f "README.md" ]; then
      echo "Error: README.md file not found"
      exit 1
    fi
    
    # Check for required sections
    required_sections=("## Installation" "## Usage" "## License")
    
    for section in "${required_sections[@]}"; do
      if ! grep -q "$section" README.md; then
        echo "Error: Missing required section: $section"
        exit 1
      fi
      echo "✓ Found section: $section"
    done
    
    echo "README validation successful!"
```

### 3. Branch Creation for Tutorial Steps

**Use Case**: Automatically create a branch when a tutorial step begins

```yaml
- name: Create tutorial branch
  run: |
    # Configure git
    git config user.name github-actions[bot]
    git config user.email github-actions[bot]@users.noreply.github.com
    
    # Create and switch to new branch
    BRANCH_NAME="step-4-configuration"
    git checkout -b $BRANCH_NAME
    
    # Create initial commit
    git commit --allow-empty --message="Initialize step 4: Configuration setup"
    
    # Push branch
    git push --set-upstream origin $BRANCH_NAME
    
    echo "Created branch: $BRANCH_NAME"
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Workflow Implementation Examples

### 1. Multi-File Validation Workflow

**Use Case**: Validate multiple files with different requirements

```yaml
name: Validate Project Structure

on:
  push:
    branches: [main, develop]
  pull_request:
    types: [opened, synchronize]

jobs:
  validate_structure:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Validate project files
        run: |
          # Define file validation rules
          declare -A file_rules=(
            ["package.json"]="name.*version.*scripts"
            [".github/workflows/ci.yml"]="name.*on.*jobs"
            ["src/index.js"]="function.*export"
            ["README.md"]="Installation.*Usage"
          )
          
          # Validate each file
          for file in "${!file_rules[@]}"; do
            echo "Validating $file..."
            
            if [ ! -f "$file" ]; then
              echo "❌ File not found: $file"
              exit 1
            fi
            
            # Check for required patterns
            IFS='.*' read -ra patterns <<< "${file_rules[$file]}"
            for pattern in "${patterns[@]}"; do
              if ! grep -q "$pattern" "$file"; then
                echo "❌ Missing pattern '$pattern' in $file"
                exit 1
              fi
            done
            
            echo "✅ $file validation passed"
          done
          
          echo "🎉 All files validated successfully!"
```

### 2. Progressive Validation Workflow

**Use Case**: Multi-step validation that builds on previous steps

```yaml
name: Progressive Tutorial Validation

on:
  push:
    branches: [tutorial-*]

permissions:
  contents: write
  pull-requests: write

jobs:
  determine_step:
    runs-on: ubuntu-latest
    outputs:
      current_step: ${{ steps.get_step.outputs.current_step }}
      next_step: ${{ steps.calculate.outputs.next_step }}
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - id: get_step
        run: |
          current_step=$(cat .github/steps/-step.txt || echo "1")
          echo "current_step=$current_step" >> $GITHUB_OUTPUT
      
      - id: calculate
        run: |
          current="${{ steps.get_step.outputs.current_step }}"
          if [ "$current" = "X" ]; then
            next="X"
          else
            next=$((current + 1))
          fi
          echo "next_step=$next" >> $GITHUB_OUTPUT

  validate_step_1:
    needs: determine_step
    if: ${{ needs.determine_step.outputs.current_step == '1' }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - name: Validate step 1 requirements
        run: |
          echo "Validating step 1: Basic setup"
          
          # Check for basic files
          required_files=("README.md" ".gitignore")
          for file in "${required_files[@]}"; do
            if [ ! -f "$file" ]; then
              echo "Error: $file is required for step 1"
              exit 1
            fi
          done
          
          echo "Step 1 validation passed!"
      
      - name: Progress to step 2
        uses: skills/action-update-step@v2
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          from_step: 1
          to_step: 2

  validate_step_2:
    needs: determine_step
    if: ${{ needs.determine_step.outputs.current_step == '2' }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - name: Validate step 2 requirements
        run: |
          echo "Validating step 2: Configuration"
          
          # Check for configuration files
          if [ ! -f "config/app.yml" ]; then
            echo "Error: config/app.yml is required for step 2"
            exit 1
          fi
          
          # Validate configuration content
          if ! grep -q "environment:" config/app.yml; then
            echo "Error: config/app.yml must contain 'environment:' key"
            exit 1
          fi
          
          echo "Step 2 validation passed!"
      
      - name: Progress to step 3
        uses: skills/action-update-step@v2
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          from_step: 2
          to_step: 3
```

## Step Management Examples

### 1. Advanced Step Tracking

**Use Case**: Track step progress with validation and rollback capabilities

```bash
#!/bin/bash
# File: .github/scripts/step-manager.sh

# Function to get current step
get_current_step() {
    if [ -f ".github/steps/-step.txt" ]; then
        cat .github/steps/-step.txt
    else
        echo "0"
    fi
}

# Function to validate step transition
validate_step_transition() {
    local from_step=$1
    local to_step=$2
    
    # Define valid transitions
    case $from_step in
        "0") [[ "$to_step" == "1" ]] && return 0 ;;
        "1") [[ "$to_step" == "2" ]] && return 0 ;;
        "2") [[ "$to_step" == "3" ]] && return 0 ;;
        "3") [[ "$to_step" == "4" ]] && return 0 ;;
        "4") [[ "$to_step" == "X" ]] && return 0 ;;
        *) return 1 ;;
    esac
    
    return 1
}

# Function to update step with validation
update_step() {
    local new_step=$1
    local current_step=$(get_current_step)
    
    echo "Current step: $current_step"
    echo "Requested step: $new_step"
    
    # Validate transition
    if ! validate_step_transition "$current_step" "$new_step"; then
        echo "Error: Invalid step transition from $current_step to $new_step"
        return 1
    fi
    
    # Create backup
    echo "$current_step" > ".github/steps/-step.backup"
    
    # Update step
    echo "$new_step" > ".github/steps/-step.txt"
    
    echo "Step updated successfully: $current_step → $new_step"
    return 0
}

# Function to rollback step
rollback_step() {
    if [ -f ".github/steps/-step.backup" ]; then
        local backup_step=$(cat .github/steps/-step.backup)
        echo "$backup_step" > ".github/steps/-step.txt"
        echo "Rolled back to step: $backup_step"
    else
        echo "No backup found, cannot rollback"
        return 1
    fi
}

# Usage examples:
# update_step "2"
# rollback_step
```

**Usage in Workflow**:
```yaml
- name: Update step with validation
  run: |
    # Source the step manager
    source .github/scripts/step-manager.sh
    
    # Update to next step
    if update_step "3"; then
      echo "Step updated successfully"
    else
      echo "Step update failed"
      exit 1
    fi
```

### 2. Conditional Step Execution

**Use Case**: Execute different validation based on the current step

```yaml
- name: Execute step-specific validation
  run: |
    current_step=$(cat .github/steps/-step.txt)
    
    case $current_step in
      "1")
        echo "Executing step 1 validation"
        # Validate basic project setup
        [ -f "README.md" ] || { echo "README.md missing"; exit 1; }
        [ -f ".gitignore" ] || { echo ".gitignore missing"; exit 1; }
        ;;
      
      "2")
        echo "Executing step 2 validation"
        # Validate configuration
        [ -d "config" ] || { echo "config directory missing"; exit 1; }
        [ -f "config/app.yml" ] || { echo "app.yml missing"; exit 1; }
        ;;
      
      "3")
        echo "Executing step 3 validation"
        # Validate workflow files
        [ -f ".github/workflows/ci.yml" ] || { echo "CI workflow missing"; exit 1; }
        grep -q "runs-on:" .github/workflows/ci.yml || { echo "Invalid CI workflow"; exit 1; }
        ;;
      
      *)
        echo "Unknown step: $current_step"
        exit 1
        ;;
    esac
    
    echo "Step $current_step validation completed successfully"
```

## Validation Examples

### 1. YAML File Validation

**Use Case**: Validate YAML syntax and required fields

```yaml
- name: Validate YAML configuration
  run: |
    # Function to validate YAML file
    validate_yaml_file() {
      local file=$1
      local required_fields=("${@:2}")
      
      echo "Validating YAML file: $file"
      
      # Check if file exists
      if [ ! -f "$file" ]; then
        echo "Error: File $file not found"
        return 1
      fi
      
      # Validate YAML syntax using Python
      if ! python3 -c "
    import yaml
    import sys
    try:
        with open('$file', 'r') as f:
            yaml.safe_load(f)
        print('✅ YAML syntax is valid')
    except yaml.YAMLError as e:
        print(f'❌ YAML syntax error: {e}')
        sys.exit(1)
    except Exception as e:
        print(f'❌ Error reading file: {e}')
        sys.exit(1)
    "; then
        return 1
      fi
      
      # Check required fields
      for field in "${required_fields[@]}"; do
        if ! grep -q "^${field}:" "$file"; then
          echo "❌ Missing required field: $field"
          return 1
        fi
        echo "✅ Found required field: $field"
      done
      
      echo "✅ YAML validation successful for $file"
      return 0
    }
    
    # Validate workflow file
    validate_yaml_file ".github/workflows/ci.yml" "name" "on" "jobs"
    
    # Validate config file
    validate_yaml_file "config/app.yml" "version" "environment" "database"
```

### 2. GitHub Actions Workflow Validation

**Use Case**: Validate workflow structure and required components

```yaml
- name: Validate GitHub Actions workflow
  run: |
    workflow_file=".github/workflows/ci.yml"
    
    echo "Validating GitHub Actions workflow: $workflow_file"
    
    # Check file exists
    if [ ! -f "$workflow_file" ]; then
      echo "❌ Workflow file not found: $workflow_file"
      exit 1
    fi
    
    # Required top-level fields
    required_fields=("name" "on" "jobs")
    for field in "${required_fields[@]}"; do
      if ! grep -q "^${field}:" "$workflow_file"; then
        echo "❌ Missing required field: $field"
        exit 1
      fi
      echo "✅ Found required field: $field"
    done
    
    # Check for at least one job
    if ! grep -A 20 "^jobs:" "$workflow_file" | grep -q "runs-on:"; then
      echo "❌ No valid jobs found (missing runs-on)"
      exit 1
    fi
    echo "✅ Found valid job with runs-on"
    
    # Check for steps in jobs
    if ! grep -A 50 "^jobs:" "$workflow_file" | grep -q "steps:"; then
      echo "❌ No steps found in jobs"
      exit 1
    fi
    echo "✅ Found steps in jobs"
    
    # Validate trigger events
    if grep -A 10 "^on:" "$workflow_file" | grep -q "push\|pull_request\|workflow_dispatch"; then
      echo "✅ Found valid trigger events"
    else
      echo "❌ No valid trigger events found"
      exit 1
    fi
    
    echo "🎉 Workflow validation successful!"
```

### 3. Multi-Language Project Validation

**Use Case**: Validate different types of project files

```yaml
- name: Validate project by type
  run: |
    # Detect project type and validate accordingly
    
    if [ -f "package.json" ]; then
      echo "📦 Detected Node.js project"
      
      # Validate package.json
      if ! python3 -c "import json; json.load(open('package.json'))"; then
        echo "❌ Invalid package.json syntax"
        exit 1
      fi
      
      # Check required fields
      required_npm_fields=("name" "version" "scripts")
      for field in "${required_npm_fields[@]}"; do
        if ! grep -q "\"$field\":" package.json; then
          echo "❌ Missing required field in package.json: $field"
          exit 1
        fi
        echo "✅ Found $field in package.json"
      done
      
    elif [ -f "requirements.txt" ] || [ -f "pyproject.toml" ]; then
      echo "🐍 Detected Python project"
      
      # Validate Python files
      if [ -f "requirements.txt" ]; then
        if ! python3 -c "
    with open('requirements.txt') as f:
        for line in f:
            line = line.strip()
            if line and not line.startswith('#'):
                if '==' not in line and '>=' not in line:
                    print(f'Warning: Unpinned dependency: {line}')
    "; then
          echo "❌ Error reading requirements.txt"
          exit 1
        fi
        echo "✅ requirements.txt is valid"
      fi
      
    elif [ -f "Cargo.toml" ]; then
      echo "🦀 Detected Rust project"
      
      # Validate Cargo.toml
      if ! grep -q "\[package\]" Cargo.toml; then
        echo "❌ Missing [package] section in Cargo.toml"
        exit 1
      fi
      echo "✅ Cargo.toml has valid structure"
      
    else
      echo "❓ Unknown project type, performing generic validation"
    fi
    
    # Generic validations
    [ -f "README.md" ] && echo "✅ README.md present" || echo "⚠️ README.md missing"
    [ -f ".gitignore" ] && echo "✅ .gitignore present" || echo "⚠️ .gitignore missing"
    [ -f "LICENSE" ] && echo "✅ LICENSE present" || echo "⚠️ LICENSE missing"
```

## Advanced Patterns

### 1. Tutorial Completion Detection

**Use Case**: Detect when all tutorial steps are completed

```yaml
name: Tutorial Completion Detector

on:
  workflow_run:
    workflows: ["*"]
    types: [completed]
  push:
    branches: [main]

jobs:
  check_completion:
    runs-on: ubuntu-latest
    outputs:
      is_complete: ${{ steps.check.outputs.is_complete }}
      completion_percentage: ${{ steps.check.outputs.completion_percentage }}
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - name: Check tutorial completion
        id: check
        run: |
          # Define all tutorial steps
          expected_steps=("1" "2" "3" "4" "5")
          total_steps=${#expected_steps[@]}
          
          # Check current step
          current_step=$(cat .github/steps/-step.txt 2>/dev/null || echo "0")
          
          # Calculate completion
          if [ "$current_step" = "X" ]; then
            echo "is_complete=true" >> $GITHUB_OUTPUT
            echo "completion_percentage=100" >> $GITHUB_OUTPUT
            echo "🎉 Tutorial completed!"
          else
            # Calculate percentage
            completed_steps=0
            for step in "${expected_steps[@]}"; do
              if [ "$step" -le "$current_step" ] 2>/dev/null; then
                ((completed_steps++))
              fi
            done
            
            percentage=$((completed_steps * 100 / total_steps))
            echo "is_complete=false" >> $GITHUB_OUTPUT
            echo "completion_percentage=$percentage" >> $GITHUB_OUTPUT
            echo "📊 Tutorial progress: $percentage% ($completed_steps/$total_steps steps)"
          fi

  send_completion_notification:
    needs: check_completion
    if: ${{ needs.check_completion.outputs.is_complete == 'true' }}
    runs-on: ubuntu-latest
    steps:
      - name: Send completion notification
        run: |
          echo "🎊 Congratulations! You have completed the tutorial!"
          echo "All steps have been successfully validated."
          
          # Could integrate with external services here
          # curl -X POST webhook-url -d "Tutorial completed by $GITHUB_ACTOR"
```

### 2. Dynamic Step Generation

**Use Case**: Generate tutorial steps based on repository content

```yaml
- name: Generate dynamic tutorial steps
  run: |
    # Analyze repository to determine appropriate tutorial steps
    
    echo "Analyzing repository structure..."
    
    # Initialize step list
    declare -a tutorial_steps=("0-welcome")
    
    # Check for different project types and add appropriate steps
    if [ -f "package.json" ]; then
      tutorial_steps+=("1-setup-npm" "2-install-dependencies" "3-create-scripts")
    fi
    
    if [ -d ".github/workflows" ]; then
      tutorial_steps+=("4-setup-ci" "5-add-tests")
    fi
    
    if [ -f "Dockerfile" ]; then
      tutorial_steps+=("6-containerize" "7-deploy")
    fi
    
    # Always end with completion
    tutorial_steps+=("X-finish")
    
    echo "Generated tutorial steps:"
    for i in "${!tutorial_steps[@]}"; do
      echo "$i: ${tutorial_steps[$i]}"
    done
    
    # Create step files dynamically
    for step in "${tutorial_steps[@]}"; do
      step_file=".github/steps/${step}.md"
      if [ ! -f "$step_file" ]; then
        echo "Creating $step_file"
        cat > "$step_file" << EOF
    ## ${step//-/ }
    
    This step was automatically generated based on your repository structure.
    
    ### Instructions
    
    Complete the requirements for this step and commit your changes.
    
    EOF
      fi
    done
    
    echo "Dynamic tutorial generation complete!"
```

### 3. Cross-Repository Tutorial Synchronization

**Use Case**: Synchronize tutorial progress across multiple repositories

```yaml
name: Sync Tutorial Progress

on:
  workflow_dispatch:
    inputs:
      target_repos:
        description: 'Comma-separated list of target repositories'
        required: true
        default: 'org/repo1,org/repo2'

jobs:
  sync_progress:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - name: Get current step
        id: current
        run: |
          current_step=$(cat .github/steps/-step.txt)
          echo "step=$current_step" >> $GITHUB_OUTPUT
      
      - name: Sync to target repositories
        run: |
          current_step="${{ steps.current.outputs.step }}"
          target_repos="${{ github.event.inputs.target_repos }}"
          
          # Split repository list
          IFS=',' read -ra repos <<< "$target_repos"
          
          for repo in "${repos[@]}"; do
            echo "Syncing step $current_step to $repo"
            
            # Use GitHub CLI to update target repository
            gh api \
              --method PUT \
              "/repos/$repo/contents/.github/steps/-step.txt" \
              --field message="Sync tutorial step to $current_step" \
              --field content="$(echo -n "$current_step" | base64)" \
              --field sha="$(gh api "/repos/$repo/contents/.github/steps/-step.txt" --jq '.sha' 2>/dev/null || echo '')" \
              || echo "Failed to sync to $repo (file may not exist)"
          done
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Integration Examples

### 1. Integrating with External Services

**Use Case**: Send tutorial progress to external tracking system

```yaml
- name: Report progress to external system
  run: |
    current_step=$(cat .github/steps/-step.txt)
    
    # Prepare progress data
    progress_data=$(cat << EOF
    {
      "repository": "$GITHUB_REPOSITORY",
      "user": "$GITHUB_ACTOR",
      "current_step": "$current_step",
      "timestamp": "$(date -u +%Y-%m-%dT%H:%M:%SZ)",
      "workflow_run": "$GITHUB_RUN_ID"
    }
    EOF
    )
    
    # Send to external service (example)
    curl -X POST \
      -H "Content-Type: application/json" \
      -H "Authorization: Bearer $EXTERNAL_API_KEY" \
      -d "$progress_data" \
      "$EXTERNAL_WEBHOOK_URL" \
      || echo "Failed to report progress (continuing anyway)"
  env:
    EXTERNAL_API_KEY: ${{ secrets.EXTERNAL_API_KEY }}
    EXTERNAL_WEBHOOK_URL: ${{ secrets.EXTERNAL_WEBHOOK_URL }}
```

### 2. Integration with Learning Management Systems

**Use Case**: Update LMS when tutorial milestones are reached

```yaml
- name: Update LMS progress
  if: ${{ github.event_name == 'push' && github.ref == 'refs/heads/main' }}
  run: |
    # Get student information from repository
    student_id=$(gh api "/repos/$GITHUB_REPOSITORY" --jq '.owner.login')
    current_step=$(cat .github/steps/-step.txt)
    
    # Calculate completion percentage
    case $current_step in
      "0") percentage=0 ;;
      "1") percentage=20 ;;
      "2") percentage=40 ;;
      "3") percentage=60 ;;
      "4") percentage=80 ;;
      "X") percentage=100 ;;
      *) percentage=0 ;;
    esac
    
    # Update LMS via API
    lms_payload=$(cat << EOF
    {
      "student_id": "$student_id",
      "course_id": "github-actions-101",
      "completion_percentage": $percentage,
      "current_milestone": "$current_step",
      "last_updated": "$(date -u +%Y-%m-%dT%H:%M:%SZ)"
    }
    EOF
    )
    
    curl -X PUT \
      -H "Content-Type: application/json" \
      -H "Authorization: Bearer $LMS_API_TOKEN" \
      -d "$lms_payload" \
      "$LMS_API_ENDPOINT/progress" \
      && echo "LMS updated successfully" \
      || echo "Failed to update LMS"
  env:
    LMS_API_TOKEN: ${{ secrets.LMS_API_TOKEN }}
    LMS_API_ENDPOINT: ${{ secrets.LMS_API_ENDPOINT }}
```

### 3. Custom Action Integration

**Use Case**: Use custom actions for specific tutorial functionality

```yaml
# File: .github/actions/tutorial-validator/action.yml
name: 'Tutorial Step Validator'
description: 'Validates tutorial step completion with custom logic'
inputs:
  step-number:
    description: 'Expected step number'
    required: true
  validation-type:
    description: 'Type of validation to perform'
    required: true
    default: 'file-check'
  custom-rules:
    description: 'JSON string with custom validation rules'
    required: false
    default: '{}'

outputs:
  validation-result:
    description: 'Result of validation (success/failure)'
    value: ${{ steps.validate.outputs.result }}
  error-message:
    description: 'Error message if validation failed'
    value: ${{ steps.validate.outputs.error }}

runs:
  using: 'composite'
  steps:
    - name: Validate tutorial step
      id: validate
      shell: bash
      run: |
        step_number="${{ inputs.step-number }}"
        validation_type="${{ inputs.validation-type }}"
        custom_rules="${{ inputs.custom-rules }}"
        
        echo "Validating step $step_number with $validation_type"
        
        # Check current step matches expected
        current_step=$(cat .github/steps/-step.txt 2>/dev/null || echo "0")
        if [ "$current_step" != "$step_number" ]; then
          echo "result=failure" >> $GITHUB_OUTPUT
          echo "error=Expected step $step_number, but current step is $current_step" >> $GITHUB_OUTPUT
          exit 0
        fi
        
        # Perform validation based on type
        case $validation_type in
          "file-check")
            # Parse custom rules for file checking
            if echo "$custom_rules" | python3 -c "
import json, sys
rules = json.load(sys.stdin)
for file_path, requirements in rules.get('files', {}).items():
    import os
    if not os.path.exists(file_path):
        print(f'File not found: {file_path}')
        sys.exit(1)
    
    with open(file_path) as f:
        content = f.read()
        for req in requirements:
            if req not in content:
                print(f'Missing content in {file_path}: {req}')
                sys.exit(1)
print('Validation passed')
"; then
              echo "result=success" >> $GITHUB_OUTPUT
            else
              echo "result=failure" >> $GITHUB_OUTPUT
              echo "error=File validation failed" >> $GITHUB_OUTPUT
            fi
            ;;
            
          "workflow-check")
            # Validate workflow files
            if [ -f ".github/workflows/ci.yml" ] && grep -q "runs-on:" .github/workflows/ci.yml; then
              echo "result=success" >> $GITHUB_OUTPUT
            else
              echo "result=failure" >> $GITHUB_OUTPUT
              echo "error=Invalid or missing CI workflow" >> $GITHUB_OUTPUT
            fi
            ;;
            
          *)
            echo "result=failure" >> $GITHUB_OUTPUT
            echo "error=Unknown validation type: $validation_type" >> $GITHUB_OUTPUT
            ;;
        esac
```

**Usage of Custom Action**:
```yaml
- name: Validate step with custom action
  uses: ./.github/actions/tutorial-validator
  with:
    step-number: '3'
    validation-type: 'file-check'
    custom-rules: |
      {
        "files": {
          "config/app.yml": ["database:", "redis:"],
          "src/main.js": ["express", "app.listen"]
        }
      }

- name: Check validation result
  if: ${{ steps.validate.outputs.validation-result == 'failure' }}
  run: |
    echo "Validation failed: ${{ steps.validate.outputs.error-message }}"
    exit 1
```

This comprehensive usage guide provides practical, implementable examples for all the major components and patterns in the GitHub Actions tutorial system. Each example is designed to be copy-paste ready with minimal modifications needed for different use cases.