```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "demouser@email.com",
        firstName: "Demo",
        lastName: "User",
        aboutMe: "Could be blank",
        birthday: 2000-01-01,
        gender: "Other"
      }
    }
    posts: {
      1: {
        id: 1,
        userId: 1,
        content: "This is my first post."
      },
      2: {
        id: 2,
        userId: 1,
        content: "This is my second post."
      }
      3: {
        id: 3,
        userId: 2,
        content: "This is not my post."
      }
    }
    friends: {
      1: {   
        id: 1,   
        userId: 1,
        friendId: 2
      }
      2: {
        id: 2,
        userId: 1,
        friendId: 3
      }
    }
    likes: {
      1: {
        id: 1,
        userId: 1,
        postId: 3
      }
    }
    comments: {
      1: {
        id: 1,
        userId: 1,
        postId: 3,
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