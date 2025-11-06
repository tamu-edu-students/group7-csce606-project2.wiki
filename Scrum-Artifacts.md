<html><head></head><body><h1>Product Backlog</h1>
<h2>Product Goal</h2>
<p><strong>Create a user-friendly web platform that connects learners with teachers for 1-on-1 skill sharing and enables students to find project collaborators based on complementary skills, fostering a vibrant community of peer learning and collaboration.</strong></p>
<h3>Target State</h3>
<p>By the end of the project, Bulletin will:</p>
<ul>
<li>Enable users to create profiles showcasing their teachable skills and learning interests</li>
<li>Allow teachers to post teaching offers and manage incoming session requests</li>
<li>Provide a project collaboration hub where users can find teammates based on required skills</li>
<li>Include a bulletin board for community announcements and opportunities</li>
<li>Support user authentication and authorization for secure access</li>
</ul>
<hr>
<html>
<body>
<!--StartFragment--><html><head></head><body>
<h1>🧩 Project: Bulletin</h1>
<blockquote>
<p>A one-on-one skill-sharing and collaboration platform built with Rails, featuring a bulletin board, projects, teaching offers, messaging, notifications, and gamification.</p>
</blockquote>
<hr>
<h2>🗓️ Increment 1 — Core Platform &amp; Authentication (Sprint 1)</h2>
<h3>🎯 Goal</h3>
<p>Deliver the foundational platform with user authentication and Bulletin posting.</p>
<h3><strong>Features</strong></h3>
<ul>
<li>
<p>Signup/Login (AU-1 → AU-4)</p>
</li>
<li>
<p>Profile Page (PR-1 → PR-3)</p>
</li>
<li>
<p>Bulletin Board (BB-1 → BB-5)</p>
</li>
<li>
<p>Initial Models (User, BulletinPost, Project, TeachingOffer)</p>
</li>
<li>
<p>Basic Navigation UI</p>
</li>
<li>
<p>CI/CD pipeline setup</p>
</li>
<li>
<p>RSpec &amp; Cucumber configuration</p>
</li>
</ul>
<h3>✅ Definition of Done</h3>
<ul>
<li>
<p>All features functional and integrated in the Rails app.</p>
</li>
<li>
<p>Each model and controller covered by RSpec unit and request specs.</p>
</li>
<li>
<p>Cucumber feature tests pass for main user flows (sign up, login, post bulletin).</p>
</li>
<li>
<p>CI pipeline runs automatically on commit and reports pass/fail status.</p>
</li>
<li>
<p>Code coverage ≥ 80% for new features.</p>
</li>
<li>
<p>App deploys successfully to the production environment.</p>
</li>
</ul>
<hr>
<h2>🗓️ Increment 2 — Collaboration &amp; Skill Sharing (Sprint 2)</h2>
<h3>🎯 Goal</h3>
<p>Enable users to teach, learn, and collaborate on projects with notification support.</p>
<h3><strong>Features</strong></h3>
<ul>
<li>
<p>Projects (PJ-1 → PJ-5)</p>
</li>
<li>
<p>Learner’s Hub (LH-1 → LH-5)</p>
</li>
<li>
<p>In-App and Email Notifications (NT-1 → NT-2)</p>
</li>
<li>
<p>Updated CI/CD: sequential RSpec → Cucumber → Coverage jobs</p>
</li>
</ul>
<h3>✅ Definition of Done</h3>
<ul>
<li>
<p>Users can create projects, teaching offers, and express interest in them.</p>
</li>
<li>
<p>Notifications generated automatically for relevant interactions.</p>
</li>
<li>
<p>RSpec and Cucumber suites fully passing in CI.</p>
</li>
<li>
<p>CI jobs run sequentially and continue even if one fails (<code inline="">if: always()</code>).</p>
</li>
<li>
<p>Manual exploratory testing completed on production build.</p>
</li>
</ul>
<hr>
<h2>🗓️ Increment 3 — Engagement, Reviews &amp; Admin (Stretch/Optional) </h2>
<h3>🎯 Goal</h3>
<p>Enhance user engagement, moderation, and overall platform quality.</p>
<h3><strong>Features</strong></h3>
<ul>
<li>
<p>Chat &amp; Messaging</p>
</li>
<li>
<p>Comments System</p>
</li>
<li>
<p>Reviews &amp; Ratings</p>
</li>
<li>
<p>Gamification System (points, badges)</p>
</li>
<li>
<p>Admin Dashboard</p>
</li>
<li>
<p>Accessibility Audit (WAVE)</p>
</li>
<li>
<p>Finalized CI/CD with coverage job and documentation</p>
</li>
</ul>
<h3>✅ Definition of Done</h3>
<ul>
<li>
<p>Messaging, reviews, and gamification fully functional in UI and DB.</p>
</li>
<li>
<p>Admin Dashboard supports basic moderation actions.</p>
</li>
<li>
<p>Accessibility scan via WAVE shows no critical violations.</p>
</li>
<li>
<p>RSpec and Cucumber suites fully green.</p>
</li>
<li>
<p>Coverage ≥ 90% project-wide.</p>
</li>
<li>
<p>Updated documentation: ADRs, architecture overview, contribution guide.</p>
</li>
<li>
<p>Application demo-ready for presentation or deployment.</p>
</li>
</ul>
<hr>
<h2>🧠 Increment 4— Optimization &amp; Discoverability (Optional)</h2>
<h3>🎯 Goal</h3>
<p>Extend discoverability, personalization, and analytics beyond the MVP.</p>
<h3><strong>Stretch Features</strong></h3>
<ul>
<li>
<p>Advanced Search &amp; Filters</p>
</li>
<li>
<p>Skill Categories → Subcategories</p>
</li>
<li>
<p>Group Learning Sessions</p>
</li>
<li>
<p>Analytics Dashboard</p>
</li>
<li>
<p>Extended Gamification (leaderboards, tiers)</p>
</li>
</ul>
<h3>✅ Definition of Done</h3>
<ul>
<li>
<p>All stretch features implemented and integrated without breaking core flows.</p>
</li>
<li>
<p>Search and filters return correct results by category/skill.</p>
</li>
<li>
<p>Email notifications sent via configured SendGrid mailer (sandboxed for dev/test).</p>
</li>
<li>
<p>Analytics visible to admin users only.</p>
</li>
<li>
<p>New features meet same test &amp; coverage standards (≥ 85%).</p>
</li>
<li>
<p>Documentation updated and ADRs created for all architectural changes.</p>
</li>
</ul>
<hr>
<h2>🧾 Increment Summary + Definition of Done</h2>

Increment | Focus Area | Definition of Done Highlights
-- | -- | --
1 | Core foundation | Auth, Bulletin, Profiles, CI/CD setup; coverage ≥ 80%; deployable
2 | Collaboration | Projects, Learner’s Hub, Notifications; sequential CI; coverage summary visible
3 | Engagement | Messaging, Comments, Reviews, Gamification, Admin tools; coverage ≥ 90%; accessible
Stretch | Optimization | Categories, Analytics; coverage ≥ 85%; full docs updated
</body>
</html>
<hr> 

![Burn Up Chart](https://imgur.com/AESrUV2.png)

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
<p><strong>Last Updated:</strong> 11/05/2025<br>
<strong>Maintained By:</strong> Team 7 - Bulletin Development Team</p></body></html>