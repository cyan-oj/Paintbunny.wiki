# Sample State
Sample Homepage State
```json
{
  entities: {
    drawings: {
      1: {
        id: 1,
        artistId: 5,
        imgUrl: "onesampleurl.pix.internet",
        commentCount: 14
      },
      2: {
        id: 2,
        imgUrl: "twosampleurl.pix.internet",
        artistId: 22,
        commentcount: 55
      },
      3: {
        id: 3,
        imgUrl: "threesampleurl.pix.internet",
        artistId: 5,
        commentCount: 3
      }
    },
    users: {
      11: {
        id: 5,
        username: "good_dog", 
        imgUrl: "oneprofilePicUrl.pix.internet"      
      },
      25: {
        id: 22,
        username: "evil_dog",
        imgUrl: "oneprofilePicUrl.pix.internet" 
      }
    },
  },
  ui: {
    loading: true/false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 3 }
}
```

Sample Image View State
```json
{
  entities: {
    drawing: {
      id: 3,
      artistId: 5,
      imgUrl: "threesampleurl.pix.internet",
      comments: [400, 402, 417]
    },
    users: {
      5: {
        id: 5,
        username: 
      }
      14: {

      }
    },
    comments: {

    },
    favorites: {

    }
  },
  ui: {
    loading: true/false
  },
  errors: {

  },
  session: { currentUserId: 3 }
}

```
