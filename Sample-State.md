# Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "slime_jimmy",
        image_url: "slime_jimmy.jpg",
        description: "good vibes only",
        email: "slime_jimmy@gmail.com",
      },
      2: {
        id: 2,
        username: "agron",
        image_url: "agron.jpg",
        description: "bad vibes only",
        email: "agron@gmail.com",
      },
      3: {
        id: 3,
        username: "alton brown",
        image_url: "alton_brown.jpg",
        description: "good eats only",
        email: "alton_brown@gmail.com",
      }
    },
    tracks: {
      11: {
        id: 11,
        user_id: 1,
        title: "alright",
        image_url: "alright.jpg",  
      },
      25: {
        id: 25,
        user_id: 2,
        title: "home alone with you",
        image_url: "home_alone.jpg",  
      }
    }
    comments: {
      11: {
        id: 11,
        user_id: 1,
        body: "wow fire",
        track_id: 11,  
        parent_comment_id: null,
      },
      25: {
        id: 25,
        user_id: 2,
        body: "simply amazing",
        track_id: 11,  
        parent_comment_id: 11,
      }
    }
    track_playing: {
      1: {
        id: 1,
        user_id: 2,
        title: "home alone with you",
        image_url: "home_alone.jpg", 
        length: 200,
      },
    },
  },
  ui: {
    loading: true,
  },
  errors: {
    login: ["Incorrect username/password combination"],
    musicCreation: ["title can't be blank"],
  },
  session: { currentUserId: 25 }
}
```