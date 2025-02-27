<html><head></head><body><h1>Team Norms and Development Guidelines</h1>
<h2>Overview</h2>
<p>This document outlines the team norms, development standards, and working practices for the AdScale Portal development team. These guidelines are designed to ensure consistent, high-quality output, effective collaboration, and a positive working environment for all team members. They should be considered as "living" guidelines that can evolve as the team learns and grows together.</p>
<h2>Core Values</h2>
<p>Our team's work is guided by the following core values:</p>
<ul>
<li><strong>Quality First</strong>: We prioritize building high-quality software that delivers value to users</li>
<li><strong>Collaboration</strong>: We work together, share knowledge, and support each other</li>
<li><strong>Continuous Improvement</strong>: We regularly reflect on our processes and seek to improve</li>
<li><strong>Transparency</strong>: We communicate openly about progress, challenges, and expectations</li>
<li><strong>Respect</strong>: We value diverse perspectives and treat each other with respect</li>
<li><strong>Customer Focus</strong>: We keep user needs at the center of our development decisions</li>
<li><strong>Work-Life Balance</strong>: We recognize the importance of sustainable work practices</li>
</ul>
<h2>Team Structure and Roles</h2>
<h3>Team Structure</h3>
<p>Our team follows a cross-functional structure with the following roles:</p>
<ul>
<li><strong>Project Manager</strong>: Facilitates planning, tracks progress, removes blockers</li>
<li><strong>Product Owner</strong>: Represents user needs, prioritizes backlog</li>
<li><strong>Technical Lead</strong>: Provides technical direction, architecture oversight</li>
<li><strong>Frontend Developers</strong>: Implement UI components and client-side logic</li>
<li><strong>Backend Developers</strong>: Build API services and server-side functionality</li>
<li><strong>DevOps Engineer</strong>: Manages infrastructure, CI/CD pipelines</li>
<li><strong>QA Engineer</strong>: Ensures software quality, designs test strategies</li>
<li><strong>UX/UI Designer</strong>: Creates user-centered designs and interfaces</li>
</ul>
<p>While each team member has a primary role, we encourage T-shaped skill development and flexible collaboration across areas of expertise.</p>
<h3>RACI Matrix for Key Activities</h3>

Activity | Project Manager | Product Owner | Tech Lead | Developers | QA | Designer | DevOps
-- | -- | -- | -- | -- | -- | -- | --
Sprint Planning | R | A | C | C | C | C | C
Backlog Refinement | C | A | C | C | C | C | C
Technical Design | I | C | A | R | C | C | C
Development | I | I | C | A/R | C | C | C
Code Reviews | I | I | A | R | C | I | C
Testing | I | I | C | C | A/R | I | C
Deployment | I | I | C | C | C | I | A/R
Retrospectives | A/R | C | C | C | C | C | C


<p><em>R - Responsible, A - Accountable, C - Consulted, I - Informed</em></p>
<h2>Communication Guidelines</h2>
<h3>Regular Meetings</h3>
<ul>
<li>
<p><strong>Daily Standup</strong>: 15 minutes every day at 10:00 AM</p>
<ul>
<li>What did you accomplish yesterday?</li>
<li>What will you work on today?</li>
<li>Are there any blockers?</li>
</ul>
</li>
<li>
<p><strong>Sprint Planning</strong>: Every other Monday, 1-2 hours</p>
<ul>
<li>Review sprint goals and priorities</li>
<li>Estimate and commit to user stories</li>
<li>Identify dependencies and risks</li>
</ul>
</li>
<li>
<p><strong>Backlog Refinement</strong>: Weekly, 1 hour</p>
<ul>
<li>Review upcoming stories</li>
<li>Refine acceptance criteria</li>
<li>Break down complex stories</li>
<li>Preliminary estimation</li>
</ul>
</li>
<li>
<p><strong>Sprint Review</strong>: Every other Friday, 1 hour</p>
<ul>
<li>Demo completed work</li>
<li>Gather feedback</li>
<li>Celebrate achievements</li>
</ul>
</li>
<li>
<p><strong>Retrospective</strong>: Every other Friday, 1 hour</p>
<ul>
<li>What went well?</li>
<li>What could be improved?</li>
<li>Action items for next sprint</li>
</ul>
</li>
</ul>
<h3>Communication Channels</h3>
<ul>
<li><strong>JIRA</strong>: Primary tool for task tracking and project management</li>
<li><strong>GitHub</strong>: Code repository, pull requests, and code reviews</li>
<li><strong>Slack</strong>: Daily communication and quick questions
<ul>
<li><code>#adscale-general</code>: Team-wide announcements and discussions</li>
<li><code>#adscale-dev</code>: Technical discussions and implementation questions</li>
<li><code>#adscale-alerts</code>: Automated alerts from monitoring systems</li>
</ul>
</li>
<li><strong>Confluence</strong>: Documentation, meeting notes, and knowledge base</li>
<li><strong>Zoom/Google Meet</strong>: Video meetings and screen sharing</li>
<li><strong>Email</strong>: Formal communication with stakeholders outside the team</li>
</ul>
<h3>Communication Norms</h3>
<ol>
<li>
<p><strong>Responsiveness</strong>:</p>
<ul>
<li>Respond to direct messages within 4 business hours</li>
<li>Acknowledge @mentions in channels within 1 business day</li>
<li>No expectation of response outside of working hours</li>
</ul>
</li>
<li>
<p><strong>Meeting Practices</strong>:</p>
<ul>
<li>Have a clear agenda for every meeting</li>
<li>Start and end on time</li>
<li>Come prepared having read any pre-meeting materials</li>
<li>Document decisions and action items</li>
<li>Default to video-on for remote meetings</li>
</ul>
</li>
<li>
<p><strong>Status Updates</strong>:</p>
<ul>
<li>Update JIRA tickets daily with current status</li>
<li>Be transparent about challenges and blockers</li>
<li>Share wins and learnings with the team</li>
</ul>
</li>
<li>
<p><strong>Documentation</strong>:</p>
<ul>
<li>Document key decisions, architecture, and processes</li>
<li>Keep documentation up-to-date as the system evolves</li>
<li>Follow established documentation templates</li>
</ul>
</li>
</ol>
<h2>Development Workflow</h2>
<h3>Git Workflow</h3>
<p>We follow a trunk-based development approach with short-lived feature branches:</p>
<ol>
<li>
<p>Create a feature branch from <code>main</code> using the naming convention:</p>
<ul>
<li><code>feature/JIRA-123-short-description</code> (for new features)</li>
<li><code>bugfix/JIRA-123-short-description</code> (for bug fixes)</li>
<li><code>hotfix/JIRA-123-short-description</code> (for production hotfixes)</li>
</ul>
</li>
<li>
<p>Commit regularly with meaningful commit messages:</p>
<pre><code>[JIRA-123] Brief summary of change (50 chars or less)

More detailed explanatory text. Wrap it to 72 characters.
Explain the problem that this commit is solving.
</code></pre>
</li>
<li>
<p>Keep branches up to date with <code>main</code> by regularly rebasing:</p>
<pre><code>git fetch origin
git rebase origin/main
</code></pre>
</li>
<li>
<p>Create a Pull Request (PR) when ready for review:</p>
<ul>
<li>Include a description of changes</li>
<li>Reference the JIRA ticket</li>
<li>Assign appropriate reviewers</li>
<li>Address all CI/CD checks</li>
</ul>
</li>
<li>
<p>Merge to <code>main</code> after approval and passing CI checks</p>
</li>
<li>
<p>Delete the feature branch after merging</p>
</li>
</ol>
<h3>Code Review Guidelines</h3>
<h4>Process</h4>
<ol>
<li>
<p><strong>Author Responsibilities</strong>:</p>
<ul>
<li>Self-review code before submitting for review</li>
<li>Keep PRs focused and manageable (ideally &lt;400 lines of code)</li>
<li>Write clear PR descriptions explaining the changes</li>
<li>Run tests locally before submitting</li>
</ul>
</li>
<li>
<p><strong>Reviewer Responsibilities</strong>:</p>
<ul>
<li>Respond to review requests within 1 business day</li>
<li>Be thorough but constructive</li>
<li>Consider both code quality and functional requirements</li>
<li>Approve only when all concerns are addressed</li>
</ul>
</li>
<li>
<p><strong>Review Standards</strong>:</p>
<ul>
<li>Minimum of 2 approvals required for merging</li>
<li>Technical lead approval required for architectural changes</li>
<li>All automated checks must pass</li>
</ul>
</li>
</ol>
<h4>Review Checklist</h4>
<ul>
<li>Does the code follow our style guidelines?</li>
<li>Is the code well-structured and easy to understand?</li>
<li>Are edge cases handled appropriately?</li>
<li>Is there appropriate error handling?</li>
<li>Are there sufficient tests with good coverage?</li>
<li>Is the documentation updated to reflect changes?</li>
<li>Does the code meet the acceptance criteria?</li>
<li>Are there any security concerns?</li>
<li>Is the code performant and scalable?</li>
</ul>
<h3>Definition of Ready</h3>
<p>A user story is ready for development when:</p>
<ul>
<li>The story has a clear title and description</li>
<li>Acceptance criteria are defined and testable</li>
<li>Dependencies are identified and addressed</li>
<li>UI/UX designs are available (if applicable)</li>
<li>Technical approach has been discussed</li>
<li>Story has been estimated by the team</li>
<li>Story is small enough to complete in one sprint</li>
</ul>
<h3>Definition of Done</h3>
<p>A user story is considered done when:</p>
<ul>
<li>All acceptance criteria are met</li>
<li>Code follows team's coding standards</li>
<li>New code is covered by tests (unit, integration, e2e as appropriate)</li>
<li>Documentation is updated</li>
<li>Code has been reviewed and approved</li>
<li>Changes have been merged to the main branch</li>
<li>Feature is deployed to the development environment</li>
<li>QA testing is complete with no critical or high bugs</li>
<li>Product Owner has accepted the implementation</li>
</ul>
<h2>Code Standards</h2>
<h3>General Principles</h3>
<ul>
<li>Follow the SOLID principles</li>
<li>Keep functions and classes small and focused</li>
<li>Prioritize readability and maintainability</li>
<li>Write self-documenting code with clear naming</li>
<li>Apply consistent formatting and style</li>
<li>Follow the principle of least surprise</li>
</ul>
<h3>TypeScript Standards</h3>
<ul>
<li>Enable strict mode in tsconfig.json</li>
<li>Use explicit typing over inferred types for public APIs</li>
<li>Use interfaces for object shapes and function signatures</li>
<li>Follow naming conventions:
<ul>
<li><code>PascalCase</code> for types, interfaces, classes, and enums</li>
<li><code>camelCase</code> for variables, functions, and methods</li>
<li><code>UPPER_CASE</code> for constants</li>
</ul>
</li>
<li>Use optional chaining and nullish coalescing when appropriate</li>
<li>Prefer async/await over raw promises</li>
<li>Use typescript-eslint with recommended rules</li>
</ul>
<h3>React Standards</h3>
<ul>
<li>Use functional components with hooks</li>
<li>Keep components small and focused</li>
<li>Implement proper prop validation with TypeScript</li>
<li>Follow the container/presenter pattern</li>
<li>Use CSS modules or styled-components for styling</li>
<li>Implement proper error boundaries</li>
<li>Optimize rendering with useMemo, useCallback, and React.memo</li>
<li>Follow accessibility best practices (WCAG 2.1 AA)</li>
</ul>
<h3>NestJS Standards</h3>
<ul>
<li>Follow the modular architecture pattern</li>
<li>Use dependency injection for service management</li>
<li>Implement proper validation for DTOs</li>
<li>Use repository pattern for data access</li>
<li>Implement proper error handling with filters</li>
<li>Use interceptors for cross-cutting concerns</li>
<li>Document APIs with OpenAPI/Swagger</li>
</ul>
<h3>Testing Standards</h3>
<ul>
<li>Follow the testing pyramid (unit → integration → e2e)</li>
<li>Aim for high test coverage (minimum 80%)</li>
<li>Write meaningful test descriptions</li>
<li>Follow the Arrange-Act-Assert pattern</li>
<li>Use test doubles (mocks, stubs) appropriately</li>
<li>Avoid testing implementation details</li>
<li>Focus on behavior-driven tests</li>
</ul>
<h2>Quality Assurance Process</h2>
<h3>Testing Approach</h3>
<ul>
<li><strong>Unit Testing</strong>: Test individual components in isolation</li>
<li><strong>Integration Testing</strong>: Test interactions between components</li>
<li><strong>End-to-End Testing</strong>: Test complete user flows</li>
<li><strong>Performance Testing</strong>: Ensure system meets performance requirements</li>
<li><strong>Security Testing</strong>: Identify and address security vulnerabilities</li>
<li><strong>Accessibility Testing</strong>: Ensure compliance with WCAG 2.1 AA standards</li>
</ul>
<h3>Bug Reporting and Tracking</h3>
<ol>
<li>
<p><strong>Bug Severity Levels</strong>:</p>
<ul>
<li><strong>Critical</strong>: System crash, data loss, security breach</li>
<li><strong>High</strong>: Major feature broken, no workaround</li>
<li><strong>Medium</strong>: Feature partially broken, workaround exists</li>
<li><strong>Low</strong>: Minor issue, cosmetic, trivial</li>
</ul>
</li>
<li>
<p><strong>Bug Report Format</strong>:</p>
<ul>
<li>Summary</li>
<li>Steps to reproduce</li>
<li>Expected behavior</li>
<li>Actual behavior</li>
<li>Environment details</li>
<li>Screenshots/videos (if applicable)</li>
<li>Severity assessment</li>
</ul>
</li>
<li>
<p><strong>Bug Resolution Process</strong>:</p>
<ul>
<li>Triage in daily standup</li>
<li>Critical and high bugs addressed immediately</li>
<li>Medium bugs scheduled in current or next sprint</li>
<li>Low bugs backlogged and prioritized with other work</li>
</ul>
</li>
</ol>
<h2>Tools and Environment</h2>
<h3>Development Environment</h3>
<ul>
<li><strong>Code Editor</strong>: Visual Studio Code with standardized extensions</li>
<li><strong>Version Control</strong>: Git with GitHub</li>
<li><strong>Local Environment</strong>: Docker for consistent development environment</li>
<li><strong>API Testing</strong>: Postman or Insomnia</li>
<li><strong>Database Tools</strong>: TablePlus or similar</li>
</ul>
<h3>Continuous Integration/Deployment</h3>
<ul>
<li><strong>CI/CD Pipeline</strong>: GitHub Actions</li>
<li><strong>Code Quality</strong>: ESLint, Prettier, SonarQube</li>
<li><strong>Testing</strong>: Jest, React Testing Library, Cypress</li>
<li><strong>Deployment</strong>: Vercel (frontend), DigitalOcean (backend)</li>
</ul>
<h3>Monitoring and Observability</h3>
<ul>
<li><strong>Application Monitoring</strong>: Prometheus + Grafana</li>
<li><strong>Error Tracking</strong>: Sentry</li>
<li><strong>Logging</strong>: ELK Stack</li>
<li><strong>Performance Monitoring</strong>: Lighthouse, Web Vitals</li>
</ul>
<h2>Onboarding Process</h2>
<h3>New Team Member Onboarding</h3>
<ol>
<li>
<p><strong>Before First Day</strong>:</p>
<ul>
<li>Ensure all accounts and access are set up</li>
<li>Prepare development environment setup guide</li>
<li>Assign an onboarding buddy</li>
</ul>
</li>
<li>
<p><strong>First Week</strong>:</p>
<ul>
<li>Environment setup and verification</li>
<li>Project overview and architecture walkthrough</li>
<li>Introduction to team members and roles</li>
<li>Review of team norms and processes</li>
<li>Assignment of small, well-defined task</li>
</ul>
</li>
<li>
<p><strong>First Month</strong>:</p>
<ul>
<li>Deeper dive into architecture and codebase</li>
<li>Pair programming sessions with team members</li>
<li>Gradually increasing task complexity</li>
<li>Regular check-ins with team lead</li>
<li>Feedback session at the end of first month</li>
</ul>
</li>
</ol>
<h3>Knowledge Sharing</h3>
<ul>
<li>Regular tech talks (bi-weekly)</li>
<li>Pair programming sessions</li>
<li>Architecture and design discussions</li>
<li>Documentation of learnings and best practices</li>
<li>Shared bookmarks and learning resources</li>
</ul>
<h2>Team Wellbeing</h2>
<h3>Work-Life Balance</h3>
<ul>
<li>Core working hours: 10:00 AM - 3:00 PM (flexible around these)</li>
<li>Respect for personal time and after-hours boundaries</li>
<li>Time boxing of meetings to preserve focus time</li>
<li>No-meeting Wednesdays for deep work</li>
</ul>
<h3>Feedback and Growth</h3>
<ul>
<li>Regular 1:1 meetings with team lead</li>
<li>Constructive, actionable feedback</li>
<li>Recognition of achievements and contributions</li>
<li>Personal development plans</li>
<li>Learning opportunities and skill development</li>
</ul>
<h3>Team Building</h3>
<ul>
<li>Monthly team social activities</li>
<li>Celebration of milestones and achievements</li>
<li>Cross-functional pairing and knowledge sharing</li>
<li>Team retrospectives focused on continuous improvement</li>
</ul>
<h2>Conflict Resolution</h2>
<ol>
<li><strong>Direct Communication</strong>: Discuss issues directly with the person involved</li>
<li><strong>Mediation</strong>: If direct communication doesn't resolve the issue, involve a neutral third party</li>
<li><strong>Escalation</strong>: If needed, escalate to team lead or project manager</li>
<li><strong>Resolution</strong>: Focus on finding solutions, not assigning blame</li>
<li><strong>Follow-up</strong>: Check in after resolution to ensure the issue remains resolved</li>
</ol>
<h2>Continuous Improvement</h2>
<ul>
<li>Regular retrospectives to identify areas for improvement</li>
<li>Experimentation with new tools and approaches</li>
<li>Regular review and updates to team norms and processes</li>
<li>Sharing of industry best practices and learnings</li>
<li>Celebration of improvements and progress</li>
</ul>
<hr>
<p>These norms and guidelines are meant to evolve as our team grows and learns. We encourage all team members to suggest improvements and updates to this document through our established process for modifying team documentation.</p>
<p>Last Updated: [Date]
Version: 1.0</p></body></html>