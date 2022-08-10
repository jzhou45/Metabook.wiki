```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "demouser@email.com",
        first_name: "Demo",
        last_name: "User",
        birthday: 2000-01-01,
        gender: "Other"
      }
    }
    profiles: {
      1: {
        id: 1,
        user_id: 1,
        about_me: "I am a demo user."
      }
    }
    posts: {
      1: {
        id: 1,
        profile_id: 1,
        content: "This is my first post."
      },
      2: {
        id: 2,
        profile_id: 1,
        content: "This is my second post."
      }
      3: {
        id: 3,
        profile_id: 2,
        content: "This is not my post."
      }
    }
    friends: {
      1: {   
        id: 1,   
        user_id: 1,
        friend_id: 2
      }
      2: {
        id: 2,
        user_id: 1,
        friend_id: 3
      }
    }
    likes: {
      1: {
        id: 1,
        user_id: 1,
        post_id: 3
      }
    }
    comments: {
      1: {
        id: 1,
        user_id: 1,
        post_id: 3,
        comment: "That is indeed not my post."
      }
    }
  }
  ui: {
    loading: false,
    modal: false
  }
  errors: {
    signUpError: ["That email was already taken."],
    logInError: ["Invalid combination of email and password."]
  }
  session: {
    currentUserId: 1
  }
}
```