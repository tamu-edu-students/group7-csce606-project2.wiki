<html><head></head><body><h1>Product Backlog</h1>
<h2>Product Goal</h2>
<p><strong>Create a user-friendly web platform that connects learners with teachers for 1-on-1 skill sharing and enables students to find project collaborators based on complementary skills, fostering a vibrant community of peer learning and collaboration.</strong></p>
<h3>Target State</h3>
<p>By the end of the project, SkillConnect will:</p>
<ul>
<li>Enable users to create profiles showcasing their teachable skills and learning interests</li>
<li>Allow teachers to post teaching offers and manage incoming session requests</li>
<li>Provide a project collaboration hub where users can find teammates based on required skills</li>
<li>Include a bulletin board for community announcements and opportunities</li>
<li>Support user authentication and authorization for secure access</li>
</ul>
<hr>
<h2>Product Backlog Items</h2>
<p>The following items are ordered by priority (highest priority first). Story points follow Fibonacci sequence (1, 2, 3, 5, 8, 13).</p>
<h3>Sprint 1 Items</h3>

ID | User Story | Story Points | Priority | Status
-- | -- | -- | -- | --
AU-1 | As a new visitor, I want to sign up with my name, email, and password so that I can access member-only features. | 3 | High | Completed
AU-2 | As a registered user, I want to log in securely so that I can access my dashboard. | 2 | High | Completed
AU-3 | As a user, I want to log out safely so that my session ends and credentials are cleared. | 1 | High | Completed
PR-1 | As a user, I want to update my profile so that my information is current. | 5 | High | Completed
PR-2 | As a visitor, I want to view other users' profiles so that I can decide whether to collaborate or learn from them. | 3 | Medium | Completed
BB-1 | As a guest user, I want to view all bulletin posts so that I can explore teaching or collaboration opportunities. | 3 | Medium | Completed


<p><strong>Future Sprints Total:</strong> 56 story points</p>
<hr>
<h2>Stretch Goals</h2>
<p>The following features are identified as stretch goals and will be prioritized after core functionality is complete:</p>
<ul>
<li><strong>Chat and Messaging System:</strong> Real-time chat between matched users</li>
<li><strong>Comments on Bulletin Board Posts:</strong> Community engagement feature</li>
<li><strong>Email Notifications:</strong> External notification system</li>
<li><strong>Reviews and Ratings:</strong> 5-star rating system with written reviews</li>
<li><strong>Gamification:</strong> XP points, badges, and leaderboard</li>
<li><strong>Admin Dashboard:</strong> User and content moderation tools</li>
<li><strong>Google OAuth:</strong> Social login integration</li>
</ul>
<hr>
<h2>Definition of Done</h2>
<p>A Product Backlog item is considered "Done" when:</p>
<ol>
<li>
<p><strong>Code Quality:</strong></p>
<ul>
<li>All acceptance criteria met</li>
<li>Zero Rubocop offenses in Models, Controllers, Helpers, and Tests</li>
</ul>
</li>
<li>
<p><strong>Testing:</strong></p>
<ul>
<li>Acceptance tests (Cucumber) written with happy and sad paths</li>
<li>Unit tests (RSpec) written for all models and controllers</li>
<li>All tests passing</li>
<li>Acceptance test coverage ≥ 90%</li>
<li>Unit test coverage ≥ 90%</li>
<li>Total coverage ≥ 90%</li>
</ul>
</li>
<li>
<p><strong>Deployment:</strong></p>
<ul>
<li>Code merged to main branch</li>
<li>Deployed to production environment (Heroku)</li>
<li>Feature verified working in production</li>
</ul>
</li>
<li>
<p><strong>Documentation:</strong></p>
<ul>
<li>Code commented where necessary</li>
<li>README updated if needed</li>
<li>User stories marked as complete in GitHub Projects</li>
</ul>
</li>
</ol>
<hr>
<h2>Backlog Refinement</h2>
<p>The Product Backlog is refined during:</p>
<ul>
<li><strong>Sprint Planning:</strong> Items are selected and broken down for the upcoming Sprint</li>
<li><strong>Sprint Review:</strong> New items added based on stakeholder feedback</li>
<li><strong>Ongoing:</strong> Items are continuously refined, re-prioritized, and re-estimated as the team learns more</li>
</ul>
<hr>
<h2>Notes</h2>
<ul>
<li>Story points are estimated using Planning Poker during Sprint Planning</li>
<li>Priority is determined by Product Owner based on business value and dependencies</li>
<li>Items may be re-ordered as priorities change</li>
<li>Large items (&gt;8 points) should be broken down into smaller stories</li>
</ul>
<hr>
<p><strong>Last Updated:</strong> 11/04/2025<br>
<strong>Maintained By:</strong> Team 7 - SkillConnect Development Team</p></body></html>