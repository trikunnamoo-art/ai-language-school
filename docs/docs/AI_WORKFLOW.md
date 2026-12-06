
# AI Workflow

## 1. Workflow Overview

The project will use a centralized workflow managed by the AI Orchestrator.

## 2. Task Creation

The project owner or Product Architect creates a task.

Every task should contain:

- Task ID
- Task Title
- Description
- Objectives
- Requirements
- Assigned Agent
- Expected Output
- Acceptance Criteria
- Priority
- Status

## 3. Task Assignment

The Orchestrator assigns tasks based on agent responsibilities.

Examples:

- Planning -> ChatGPT
- Development -> Codex
- Code Review -> Claude
- Research -> Gemini

## 4. Development Process

1. Create GitHub Issue
2. Assign the task
3. Create an isolated branch
4. Implement the task
5. Run automated tests
6. Submit Pull Request
7. Request code review
8. Fix reported issues
9. Request human approval
10. Merge approved changes

## 5. Task Status

- Backlog
- Assigned
- In Progress
- Testing
- Review
- Revision Required
- Approved
- Completed
- Blocked

## 6. Communication

Agents communicate through structured task reports, GitHub Issues, Pull Requests, and the Orchestrator.

## 7. Error Handling

Agents must report:

- Error description
- Affected component
- Possible cause
- Actions already attempted
- Recommended next steps

## 8. Human Approval

Human approval is required before:

- Production deployment
- Database migrations affecting important data
- Permission changes
- Payment system changes
- Security-sensitive operations
