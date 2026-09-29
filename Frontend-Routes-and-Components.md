The app uses `HashRouter`, so these paths appear after `#` in the URL (for example, `/#/users/1`).

  * `/`
    * If not logged in:
      * `LoginForm` (includes the demo login)
      * `SignupForm` (opens in a modal)
    * If logged in:
      * `NavBar`
        * `SearchBar`
        * `NavBarModal` (account menu with log out)
      * `Newsfeed`
        * `NewsfeedModal` (create a post, opens in a modal)
        * `PostItem`
          * `Comment` (`comment_item.jsx`)
            * `Reply` (`replies_item.jsx`)
  * `/users/:usersId` (protected: requires login)
    * `NavBar`
    * `Profile` (profile photo, cover photo, and name)
    * `AboutMe` (view and edit the about me section)
    * `ProfilePosts`
      * `NewsfeedModal`
      * `PostItem`
  * Any other path redirects to `/`.

Search has no route of its own. `SearchBar` fetches all users and shows matching names in a dropdown under the navbar. Choosing a name goes to that user's profile.
