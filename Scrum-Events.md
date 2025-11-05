<html><head></head><body><h1>Scrum Events</h1>
<h2>Overview</h2>
<p>This document records all Scrum Events conducted during the SkillConnect project development. Our team followed The 2020 Scrum Guide's framework, conducting regular Sprint Planning, Daily Scrums, Sprint Reviews, and Sprint Retrospectives throughout both sprints.</p>
<hr>
<h2>Sprint 1 Events</h2>
<h3>Sprint 1 Planning</h3>
<p><strong>Date:</strong> Thursday, October 06, 2025<br>
<strong>Time:</strong> 7:29 PM - 8:06 PM CDT<br>
<strong>Duration:</strong> 37 minutes<br>
<strong>Location:</strong> Slack Huddle (#all-fall-2025-csce-606-project-2-group-7)<br>
<strong>Attendees:</strong> Saswat, Sean Ge, Tasnia Jamal, Kate Brown<br>
<strong>Facilitator:</strong> Saswat<br>
<strong>Note Taker:</strong> Tasnia Jamal</p>
<h4>Pre-Planning Context</h4>
<p>Prior to this Sprint Planning session, the team had conducted extensive preliminary work to ensure a productive planning meeting. During the preceding days, the Product Owner had refined the Product Backlog, ensuring that the highest-priority items were clearly defined with comprehensive acceptance criteria. The team had also completed the initial repository setup, established the CI/CD pipeline foundation, and aligned on technical architecture decisions during earlier working sessions on October 14 and October 16.</p>
<p>The team entered Sprint Planning with a clear understanding of the Product Goal: to create a user-friendly web platform that connects learners with teachers for 1-on-1 skill sharing and enables students to find project collaborators based on complementary skills. This overarching goal guided all decisions made during the planning session.</p>
<h4>Sprint Goal Development</h4>
<p><strong>"Enable users to create accounts, authenticate securely, manage their profiles, and view community bulletin posts."</strong></p>
<p>The Sprint Goal was developed through collaborative discussion among all team members. The team recognized that establishing a solid foundation of user authentication and basic platform functionality was essential before implementing the more advanced collaboration features planned for future sprints.</p>
<p>The Sprint Goal addresses several key aspects of The 2020 Scrum Guide's definition of a Sprint Goal:</p>
<ol>
<li><strong>Single Objective:</strong> Focuses on establishing the foundational user experience</li>
<li><strong>Commitment:</strong> All team members committed to achieving this goal</li>
<li><strong>Flexibility:</strong> Allows for adjustments in implementation details while maintaining the core objective</li>
<li><strong>Coherence:</strong> Creates focus for the team to work together rather than on separate initiatives</li>
</ol>
<p>This goal was specifically chosen because it represents the minimum viable functionality needed for users to engage with the platform. Without user authentication, profile management, and content viewing capabilities, none of the advanced features (projects, teaching offers, collaboration) would be possible or meaningful.</p>
<h4>Product Backlog Review and Selection Process</h4>
<p>The team began by reviewing the entire Product Backlog, which at the time of Sprint Planning contained 27 user stories representing approximately 81 story points of work. The Product Owner presented each high-priority item, and the Development Team asked clarifying questions about acceptance criteria, technical constraints, and dependencies.</p>
<p><strong>Initial Estimation Discussion:</strong></p>
<p>The team engaged in Planning Poker estimation for the selected items. Initially, there was some variation in estimates, particularly around the authentication features. Some team members estimated authentication at 5 points due to the complexity of integrating Devise, implementing proper validation, and ensuring security best practices. However, after discussion about the team's prior experience with Devise and the availability of well-documented gems, the team converged on 3 points for most stories.</p>
<p>The estimation process followed these principles:</p>
<ul>
<li><strong>Relative Sizing:</strong> Stories were compared to each other rather than estimated in absolute time</li>
<li><strong>Complexity Factors:</strong> Technical complexity, uncertainty, and effort all contributed to estimates</li>
<li><strong>Team Capacity:</strong> Estimates considered the team's velocity potential and availability</li>
<li><strong>Risk Assessment:</strong> Items with higher technical risk received appropriate point allocations</li>
</ul>
<p><strong>Capacity Planning:</strong></p>
<p>The team discussed individual capacity for the sprint:</p>
<ul>
<li><strong>Saswat:</strong> Available for approximately 15-20 hours of development work</li>
<li><strong>Sean Ge:</strong> Available for approximately 15-20 hours of development work</li>
<li><strong>Tasnia Jamal:</strong> Available for approximately 15-20 hours of development work</li>
<li><strong>Kate Brown:</strong> Would join for specific features, approximately 15-20 hours available</li>
</ul>
<p>Considering exam schedules, other coursework, and personal commitments, the team determined they had approximately 55-70 hours of total development capacity for the two-week sprint. With a rough planning estimate of 1 story point representing 1.5-2 hours of work, the team felt comfortable committing to 34 story points.</p>
<h4>Product Backlog Items Selected</h4>
<p>After thorough discussion and consideration of dependencies, the following items were pulled into Sprint 1:</p>

ID | Story | Description | Estimated Points | Assigned To | Dependencies | Priority
-- | -- | -- | -- | -- | -- | --
AU-1 | Register New User Account | As a new visitor, I want to sign up with my name, email, and password so that I can access member-only features. Users must be able to create accounts with email validation and password requirements. | 3 | Saswat, Tasnia | None | Critical
AU-2 | Login to Account | As a registered user, I want to log in securely so that I can access my dashboard. Must include session management and remember-me functionality. | 3 | Saswat, Tasnia | AU-1 | Critical
AU-3 | Logout from Session | As a user, I want to logout safely so that my session ends and credentials are cleared. Must completely clear session and redirect appropriately. | 3 | Saswat, Tasnia | AU-2 | Critical
PR-1 | Edit Personal Profile | As a user, I want to update my profile so that my information is current. Include bio, location, skills, and profile picture upload capability. | 3 | Kate | AU-1 | High
PR-2 | View Public Profile | As a visitor, I want to view other users' profiles so that I can decide whether to collaborate or learn from them. Display comprehensive user information publicly. | 3 | Kate | PR-1 | High
PR-3 | View Personal Contributions | As a user, I want to see my teaching offers, projects, and posts on my profile so that I can track my contributions to the platform. | 3 | Kate | PR-1, PR-2 | High
BB-1 | View Public Bulletin Board | As a guest user, I want to view all bulletin posts so that I can explore teaching or collaboration opportunities without needing to login first. | 3 | Sean | None | High
BB-2 | Create Bulletin Post | As a logged-in user, I want to create a new bulletin post so that I can share opportunities or requests with the community. | 3 | Sean | BB-1, AU-2 | High
BB-3 | Edit/Delete Bulletin Post | As a post owner, I want to edit or delete my own bulletin posts so that I can keep my information up to date or remove outdated content. | 3 | Sean | BB-2 | Medium
BB-4 | Search and Filter Posts | As a user, I want to search posts by category (Projects, Tutoring, Learning, General, Skill) so that I can quickly find relevant ones without scrolling through everything. | 3 | Sean | BB-1, BB-2 | Medium
CI-1 | Automated Test Pipeline | As a developer, I want automated RSpec and Cucumber tests to run on each commit so that I catch regressions early and maintain code quality. | 1 | Saswat | None | Critical
CD-1 | Auto Deploy to Heroku | As a developer, I want to automatically deploy to Heroku after successful tests so that production stays up to date without manual intervention. | 1 | Saswat | CI-1 | Critical

<h2>Sprint 2 Events</h2>
<h3>Sprint 2 Planning</h3>
<p><strong>Date:</strong> Thursday, October 23, 2025<br>
<strong>Time:</strong> 7:00 PM – 7:52 PM CDT<br>
<strong>Duration:</strong> 52 minutes<br>
<strong>Location:</strong> Slack Huddle (#all-fall-2025-csce-606-project-2-group-7)<br>
<strong>Attendees:</strong> Saswat, Sean Ge, Tasnia Jamal, Kate Brown<br>
<strong>Facilitator:</strong> Saswat<br>
<strong>Note Taker:</strong> Tasnia Jamal</p>

<h4>Pre-Planning Context</h4>
<p>Following the successful delivery of the Sprint 1 foundation (authentication, profiles, and bulletin board), the team convened for Sprint 2 planning with a clear goal: implement the complete collaboration workflow. The Product Owner had refined the backlog during the prior week, ensuring that CRUD stories for Projects and Teaching Offers, Application Management, Notifications, and Email Confirmations were fully defined with acceptance criteria and dependencies mapped. Technical spikes from Sprint 1 informed estimates for this sprint’s database modeling and authorization logic.</p>

<h4>Sprint Goal Development</h4>
<p><strong>“Implement project and teaching offer CRUD operations, application management, notifications system, and email confirmations to enable full collaboration workflows.”</strong></p>
<p>The team reached this goal collaboratively after identifying that completing the user collaboration cycle—from creating opportunities to managing applications and receiving feedback—would mark the platform’s transition from a static listing site to an interactive community.</p>

<h4>Backlog Review and Selection Process</h4>
<p>The team reviewed all remaining Product Backlog Items, focusing on those delivering the end-to-end workflow. Items were grouped into five themes: Projects CRUD, Teaching Offers CRUD, Application Management, Notifications, and Email Confirmations. Planning Poker was used for estimation. The team had gained velocity confidence from Sprint 1 and committed to 59 story points, an increase of 25 points over the previous sprint due to reduced setup overhead and greater codebase familiarity.</p>

<h4>Capacity Planning</h4>
<p>All developers remained available for approximately 15–20 hours per week. Based on the previous velocity and improved coordination, the team targeted a two-week Sprint ending November 04, 2025, with a focus on feature completion before integration testing and bug stabilization.</p>

<h3>Daily Scrums</h3>
<ul>
<li>✅ Held daily at 7:30 PM CDT via Slack Huddle</li>
<li>✅ Each meeting limited to 15 minutes for status updates and blocker discussion</li>
<li>✅ Occasional extended sessions (30–45 min) for pair programming or debugging</li>
<li>✅ Tasnia or Saswat updated GitHub Project board immediately after each meeting</li>
</ul>
<p><strong>Common Themes During Daily Scrums:</strong></p>
<ol>
<li><strong>Progress Transparency:</strong> Team members shared daily progress on CRUD features and testing status to maintain sprint focus.</li>
<li><strong>Collaborative Debugging:</strong> Mid-sprint sessions focused on fixing controller logic for delete operations and notification badge updates.</li>
<li><strong>Continuous Integration:</strong> All code merged through PR review workflow with passing CI/CD tests before deployment to Heroku production.</li>
</ol>

<h3>Sprint Review</h3>
<p><strong>Date:</strong> Thursday, November 01, 2025<br>
<strong>Duration:</strong> 35 minutes<br>
<strong>Attendees:</strong> Team 7 members + Instructor (stakeholder)</p>
<p>The team demonstrated all completed features live on the production site:</p>
<ul>
<li>Projects and Teaching Offers creation, editing, and deletion flows</li>
<li>Application submission and accept/reject management interface</li>
<li>Real-time notification updates and read/unread tracking</li>
<li>Email confirmation process for new users via SendGrid</li>
</ul>
<p><strong>Stakeholder Feedback:</strong></p>
<ul>
<li>Instructor commended the team’s consistent velocity and end-to-end feature integration.</li>
<li>Suggested adding minor UI improvements to the notification panel and confirmation messages.</li>
<li>Requested test coverage summary and evidence of definition-of-done compliance for final report.</li>
</ul>
<p>Product Backlog was updated to include minor UI enhancements and possible future features (“messaging system,” “session scheduling”).</p>

<h3>Sprint Retrospective</h3>
<p><strong>Date:</strong> Friday, November 04, 2025<br>
<strong>Duration:</strong> 28 minutes<br>
<strong>Location:</strong> Slack Huddle (#all-fall-2025-csce-606-project-2-group-7)</p>
<h4>What Went Well</h4>
<ul>
<li>Team delivered 100% of committed stories (59 points) within sprint duration.</li>
<li>Pair programming and clear Git branching policy minimized merge conflicts.</li>
<li>Test coverage exceeded 90%, meeting Definition of Done criteria.</li>
<li>Real-time notification feature improved user engagement and team morale.</li>
</ul>

<h4>What Didn’t Go Well</h4>
<ul>
<li>Some CRUD delete actions initially failed due to missing authorization checks.</li>
<li>Integration tests were delayed until late in the sprint, causing last-minute bug fixes.</li>
<li>Team struggled to sync time zones for late-night standups during midterms week.</li>
</ul>

<h4>Action Items for Next Sprint / Future Work</h4>
<ul>
<li>Shift integration testing earlier in the sprint cycle.</li>
<li>Introduce automated UI tests using Capybara for key user flows.</li>
<li>Document API endpoints for potential frontend integration.</li>
</ul>

<h3>Scrum Events Compliance</h3>
<ul>
<li>✅ All four Scrum Events (Sprint Planning, Daily Scrum, Sprint Review, Sprint Retrospective) conducted and documented.</li>
<li>✅ Meetings held within recommended time boxes per Scrum Guide (2020).</li>
<li>✅ Sprint Goal achieved and fully demonstrable in production.</li>
<li>✅ Definition of Done criteria met for all backlog items.</li>
</ul>

<hr>
<h3>Evidence of Events</h3>
<ol>
<li><strong>Slack Huddle Recordings:</strong> 9 recorded sessions with AI-generated summaries.</li>
<li><strong>GitHub Commits and Pull Requests:</strong> Correlate directly with daily scrum progress updates.</li>
<li><strong>GitHub Projects Board:</strong> Updated daily to reflect task movement and status.</li>
<li><strong>Heroku Deployments:</strong> Multiple incremental deployments throughout the sprint.</li>
<li><strong>Instructor Review Notes:</strong> Feedback recorded during Sprint Review meeting.</li>
</ol>

<p><strong>Last Updated:</strong> November 4, 2025<br>
<strong>Maintained By:</strong> Team 7 – SkillConnect Development Team<br>
<strong>Status:</strong> Project Complete – All Scrum Events Successfully Conducted</p>

<h3>Scrum Events Compliance</h3>
<p>All Scrum Events met the objectives defined in The 2020 Scrum Guide:</p>
<h4>Sprint Planning ✅</h4>
<ul>
<li>✅ Initiated each Sprint</li>
<li>✅ Sprint Goal finalized before ending</li>
<li>✅ Product Backlog items pulled into Sprint</li>
<li>✅ Items decomposed into one-day-or-less work</li>
</ul>
<h4>Daily Scrum ✅</h4>
<ul>
<li>✅ Held at same time (7:30 PM) every working day</li>
<li>✅ Lasted at-most 60 minutes (often under 15 min for standup portion)</li>
<li>✅ All developers attended regularly</li>
<li>✅ Produced actionable plan for next day</li>
</ul>
<h4>Sprint Review ✅</h4>
<ul>
<li>✅ Penultimate event of each Sprint</li>
<li>✅ Work presented to key stakeholder (Instructor)</li>
<li>✅ Progress toward Product Goal discussed</li>
<li>✅ Product Backlog adjusted based on feedback</li>
</ul>
<h4>Sprint Retrospective ✅</h4>
<ul>
<li>✅ Last event of each Sprint</li>
<li>✅ Inspected Sprint performance</li>
<li>✅ Discussed what went well and problems encountered</li>
<li>✅ Identified improvements and added to next Sprint</li>
</ul>
<hr>

<h2>Evidence of Events</h2>
<p>All Scrum Events are evidenced by:</p>
<ol>
<li><strong>Slack Huddle Records:</strong> 10+ recorded huddle sessions with AI-generated notes</li>
<li><strong>GitHub Activity:</strong> Consistent commits throughout sprints following daily scrum discussions</li>
<li><strong>Project Tracker:</strong> GitHub Projects board updated regularly reflecting daily scrum decisions</li>
<li><strong>In-Person Reviews:</strong> Sprint Reviews conducted during class with instructor present</li>
<li><strong>Documentation:</strong> This comprehensive record of all events</li>
</ol>
<hr>
<p><strong>Last Updated:</strong> November 4, 2025<br>
<strong>Maintained By:</strong> Team 7 - SkillConnect Development Team<br>
<strong>Status:</strong> Project Complete - All Scrum Events Successfully Conducted</p></body></html>