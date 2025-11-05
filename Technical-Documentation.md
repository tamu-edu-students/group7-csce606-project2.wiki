# A 1-on-1 Learning and Project Collaboration Platform

## Purpose:
A web app where users can offer to teach skills one-on-one, learn from others, and find collaborators for personal or academic projects based on shared skills and interests. 

Features:
User Authentication & Profiles
User registration and login (Devise).
Editable profile with:
Bio, location, and profile picture (ActiveStorage).
Skills they can teach and want to learn.
Ratings, badges, and points. (Stretch goal)
Dashboard summarizing:
Teaching offers, sessions, messages, XP, and badges.
Skills Directory
Central list of all skills available on the platform.
Users can browse or search by skill (e.g., “Python”, “Guitar”).
Has categories/subcategories.
Teaching Offers
Teachers can create a Teaching Offer describing:
Skill, title, short description, availability.
Learners can browse offers and request sessions.
Teacher approves -> one-on-one session established.
Lifecycle:
Pending -> Learner requests session .
Approved -> Teacher accepts (Chat opens).
Completed -> Both confirm sessions are done.
Messaging System  (Stretch goal)
Auto-creates a chat when a session is approved.
One conversation per 1-on-1 session.
Allows coordination about timing, materials, etc.
Reviews and Ratings (Stretch goal)
Both teachers and learners can leave a review after a session.
Ratings (1-5) and comments displayed on user profiles.
Average rating recalculated dynamically.
Gamification  (Stretch goal)
Users can earn points for an activity.
Eg +10 for teaching, +5 for learning
After a certain amount of points, users can have titles and badges.
Leaderboard page ranks top users by points
Project Collaboration Hub
Users can post Project Listings describing what they’re building and what kind of people or skills they’re looking for along with the timeline and expected amount of time participants would have to invest.
Interested people with skillsets that match the requirements can join the projects.
Notifications
Email alerts for:
Session requests, approvals, reviews, messages, or project interests.
Admin dashboard (Stretch goal)
Admin dashboard to manage users, skills and reports.
