> This is the original plan, written in August 2022 before the build started. Each item is marked with what shipped. The plan changed during the build: friending was dropped, and liking and search moved from bonus features into the app.

Metabook is a clone of [Facebook](https://www.facebook.com/) and aimed to reproduce the profile, wall/newsfeed, and friend functionality of Facebook.

1. Hosting on Heroku (08/12/22): **Shipped.** Hosted on Heroku until Heroku ended its free tier in November 2022.

2. New account creation, login, and guest/demo login (08/13/22, 2 days): **Shipped.**
    * Users will be able to sign up, log in and log out of their own account or demo account
    * Users are required to make an account before proceeding onto the site
    * User will be shown login page if not logged in, and be redirected to temporary home page once logged in.

3. Profiles (8/15/22, 2 days): **Partly shipped.**
    * Users will have a profile that contains their photos: shipped (profile and cover photos)
    * Users will have a profile that contains their information: shipped (About Me)
    * Users will be able to update their profile: shipped
    * Users will be able to delete their profile: not shipped

4. Friending (8/17/22, 3 days): **Not shipped.**
    * Users will be able to view other users' profiles: shipped, through search and by clicking a user's name
    * Users will be able to add other users as friends: not shipped
    * Users will be able to unfriend users they added as friends: not shipped

5. Comments/Posting (8/20/22, 3 days): **Shipped, with changes.**
    * Users will be able to post and view onto their own walls/profiles: shipped
    * Users will be able post and view friends' posts: shipped as posts from all users, since friending was not built
    * Users will be able to comment on their own posts and friends' posts: shipped, on any post, with replies to comments
    * Users will be able to update their previous comments and posts: shipped
    * Users will be able to delete their comments and posts: shipped

6. News Feed (8/23/22, 3 days): **Shipped, with changes.**
    * Home page after logging in will now be the user's news feed: shipped
    * News feed will show the most recent posts from user and friends: shipped as the most recent posts from all users
    * Users should be able to interact with posts like how they would on their own profile or friends' profiles: shipped

7. Production README (8/26/22, 0.5 days): **Shipped.**

BONUS FEATURES (future implementation):
* Liking: **shipped**, on both posts and comments
* Searching: **shipped**, as a user search in the navbar
* Editing profile picture, cover photo, and about me section: **shipped**
* Notifications: not shipped
* Messaging: not shipped
