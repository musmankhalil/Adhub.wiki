# Sprint Planning

This document outlines the sprint planning process for the AdScale Portal project, including sprint structure, planning meetings, and artifacts.

## Sprint Structure

The AdScale Portal project follows a 2-week sprint cycle:

```
Sprint Timeline (2 Weeks)
┌──────────────┐           ┌─────────────┐           ┌─────────┐
│              │           │             │           │         │
│  Sprint      ├──────────►│  Sprint     ├──────────►│ Sprint  │
│  Planning    │           │  Execution  │           │ Review  │
│              │           │             │           │         │
└──────────────┘           └─────────────┘           └────┬────┘
       ▲                                                  │
       │                                                  │
       │                          ┌─────────────┐         │
       │                          │             │         │
       └──────────────────────────┤  Sprint     │◄────────┘
                                  │  Retro      │
                                  │             │
                                  └─────────────┘
```

### Sprint Calendar

| Day | Week | Activity |
|-----|------|----------|
| Monday | Week 1 | Sprint Planning (10:00 AM - 12:00 PM) |
| Monday-Friday | Week 1 | Sprint Execution |
| Monday-Thursday | Week 2 | Sprint Execution |
| Wednesday | Week 2 | Backlog Refinement (2:00 PM - 3:00 PM) |
| Friday | Week 2 | Sprint Review (1:00 PM - 2:00 PM) |
| Friday | Week 2 | Sprint Retrospective (2:30 PM - 3:30 PM) |

### Daily Stand-ups

Daily stand-up meetings are held every workday at 10:00 AM for 15 minutes. Each team member answers:
1. What did I accomplish yesterday?
2. What will I work on today?
3. Are there any blockers or impediments?

## Sprint Planning Process

### Pre-Planning Preparation

#### Product Owner
- Review and prioritize the product backlog
- Ensure user stories are well-defined with acceptance criteria
- Prepare sprint goal and vision
- Identify dependencies and risks

#### Scrum Master
- Review velocity from previous sprints
- Ensure team capacity is accurately reflected
- Prepare the meeting agenda
- Follow up on action items from previous retrospective

#### Development Team
- Review upcoming stories in the backlog
- Consider technical dependencies and requirements
- Identify potential technical debt to address

### Sprint Planning Meeting (2 Hours)

#### Agenda

1. **Sprint Goal Review (15 minutes)**
   - Product Owner presents the sprint goal and vision
   - Team discusses alignment with project roadmap
   - Clarify any questions about the goal

2. **Sprint Backlog Creation (75 minutes)**
   - Product Owner presents the prioritized stories
   - Team discusses each story, asking questions for clarity
   - Team estimates stories using story points
   - Team commits to stories based on capacity and velocity
   - Technical tasks are identified for each story

3. **Sprint Plan Finalization (30 minutes)**
   - Confirm sprint backlog and team commitment
   - Review dependencies and risks
   - Assign initial tasks to team members
   - Agree on Definition of Done for the sprint

### Story Estimation

The team uses the Fibonacci sequence for story point estimation:
- 1 (very small)
- 2 (small)
- 3 (medium)
- 5 (large)
- 8 (very large, should be broken down)
- 13 (too large, must be broken down)

Estimation is done using planning poker to avoid bias.

## Sprint Execution

### Task Management

- All tasks are tracked in JIRA
- Tasks move through the following statuses:
  - To Do
  - In Progress
  - In Review
  - Done
- Pull requests are linked to JIRA issues

### Definition of Done

A story is considered Done when:

1. **Code Quality**
   - Code follows the project's coding standards
   - Code is covered by appropriate tests (unit, integration, e2e)
   - Code is reviewed by at least one other developer
   - All tests are passing
   - Code is merged into the develop branch

2. **Functionality**
   - All acceptance criteria are met
   - Feature is implemented according to design specifications
   - Feature is tested in the development environment
   - Documentation is updated (if applicable)

3. **User Experience**
   - UI is responsive and works on all target devices
   - Accessibility requirements are met
   - Design review is completed (if applicable)

4. **Performance**
   - Performance requirements are met
   - No significant performance regressions

## Sprint Review

The Sprint Review is a 1-hour meeting held on the last day of the sprint. The agenda includes:

1. **Sprint Goal Review (5 minutes)**
   - Review the sprint goal and whether it was achieved

2. **Demo of Completed Stories (40 minutes)**
   - Team demonstrates completed features
   - Stakeholders provide feedback
   - Q&A session

3. **Sprint Metrics Review (10 minutes)**
   - Review velocity and burndown chart
   - Discuss completed vs. planned stories
   - Identify any patterns or trends

4. **Next Sprint Preview (5 minutes)**
   - Product Owner briefly outlines the next sprint goals

## Sprint Retrospective

The Sprint Retrospective is a 1-hour meeting held after the Sprint Review. The agenda includes:

1. **Set the Stage (5 minutes)**
   - Review the purpose of the retrospective
   - Establish ground rules

2. **Data Gathering (20 minutes)**
   - What went well?
   - What could be improved?
   - What questions do we have?
   - What action items should we consider?

3. **Generate Insights (15 minutes)**
   - Identify patterns
   - Discuss root causes
   - Brainstorm solutions

4. **Decide What to Do (15 minutes)**
   - Agree on action items
   - Assign owners and due dates
   - Prioritize action items

5. **Close the Retrospective (5 minutes)**
   - Review action items
   - Thank the team

## Sprint Artifacts

### Sprint Backlog

The Sprint Backlog is maintained in JIRA and includes:
- User stories committed for the sprint
- Technical tasks required to complete each story
- Estimated story points
- Assigned team members
- Current status

### Burndown Chart

The Burndown Chart tracks progress throughout the sprint:
- X-axis: Days in the sprint
- Y-axis: Story points remaining
- Updated daily to reflect completed work
- Used to identify potential issues early

### Velocity Chart

The Velocity Chart tracks the team's delivery rate over time:
- Shows story points completed per sprint
- Used for capacity planning
- Helps identify trends in team performance

## Sprint Planning Best Practices

1. **Focus on Value**
   - Prioritize stories that deliver the most customer value
   - Ensure alignment with project goals and roadmap

2. **Right-Size Stories**
   - Break down large stories into smaller, manageable pieces
   - Aim for stories that can be completed within a few days

3. **Balance Technical Debt**
   - Allocate time for addressing technical debt
   - Include refactoring and infrastructure improvements

4. **Consider Dependencies**
   - Identify and plan for dependencies between stories
   - Sequence work to minimize blocking issues

5. **Buffer for Unknowns**
   - Don't commit to 100% capacity
   - Leave buffer for unexpected issues and support tasks

6. **Cross-Functional Collaboration**
   - Ensure participation from all disciplines (dev, QA, design)
   - Encourage knowledge sharing and pair programming

## Related Documentation
- [Development Timeline](Development-Timeline)
- [Epic Structure](Epic-Structure)
- [Team Norms](Team-Norms)