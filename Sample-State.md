# Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "slime_jimmy",
        image_url: "image1.jpg"
      },
      2: {
        id: 2,
        body: "agron",
        image_url: "image2.jpg"
      },
      3: {
        id: 3,
        username: "user3",
        image_url: "image3.jpg"
      }
    },
    tracks: {
      11: {
        id: 11,
        user_id: 1,
        title: "song1",
        image_url: "songImage1.jpg",  
      },
      25: {
        id: 25,
        user_id: 2,
        title: "song2",
        image_url: "songImage1.jpg",  
      }
    }
    comments: {
      11: {
        id: 11,
        user_id: 1,
        body: "body1",
        track_id: 11,  
        parent_comment_id: null,
      },
      25: {
        id: 25,
        user_id: 2,
        body: "body2",
        track_id: 11,  
        parent_comment_id: 11,
      }
    }
    track_playing: {
      1: {
        id: 1,
        user_id: 2,
        title: "song2",
        image_url: "songImage1.jpg", 
        length: 200,
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    musicCreation: ["title can't be blank"],
  },
  session: { currentUserId: 25 }
}
```