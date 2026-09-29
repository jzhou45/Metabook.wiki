This is the shape of the Redux store. The API returns snake_case keys for most fields and camelCase for photo URLs, and the store keeps them as the API returns them.

```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "demouser@email.com",
        first_name: "Demo",
        last_name: "User",
        about_me: "I'm the demo user!",
        profilePhoto: "<photo URL>",
        coverPhoto: "<photo URL>"
      },
      users: {
        // all users, keyed by id, from GET /api/users (used by search)
      }
    },
    posts: {
      posts: {
        // all posts, keyed by id, from GET /api/posts
        3: {
          id: 3,
          user_id: 2,
          content: "This is not my post.",
          photo: "<photo URL>",   // only if the post has a photo
          comments: [ /* top-level comments on the post */ ],
          likes: [ /* likes on the post */ ]
        }
      }
    },
    comments: {
      1: {
        id: 1,
        user_id: 1,
        commentable_id: 3,
        commentable_type: "Post",
        comment: "That is indeed not my post.",
        comments: [ /* replies */ ],
        likes: [ /* likes on the comment */ ]
      }
    }
  },
  session: {
    id: 1   // the logged-in user's id, or null
  },
  errors: {
    session: ["The email you entered isn't connected to an account or the password you've entered is incorrect."]
  },
  ui: {
    modal: {
      type: "makePosts",   // "signup", "makePosts", "navbar", or null
      props: {}
    }
  }
}
```

Many components also fetch data directly and keep it in local React state instead of the store. For example, each comment loads its author and replies itself.
