# Sample State

Sample Homepage State

```javascript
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

```javascript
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
        username: "good_dog", 
        imgUrl: "oneprofilePicUrl.pix.internet" 
      },
      14: {
        id: 14,
        username: "wet_tarp", 
        imgUrl: "fourprofilePicUrl.pix.internet" 
      }
    },
    comments: {
      400: {
        id: 400,
        authorId: 5,
        body: "bark bark"
      },
      402: {
        id: 402,
        authorId: 14,
        imgUrl: "onecommentImageUrl.pix.internet"
      },
      417: {
        id: 417,
        authorId: 5,
        imgUrl: "twocommentImageUrl.pix.internet"
      }
    },
    favorites: {
      27: {
        faverId: 14
      },
      50: {
        faverId: 7
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    makeComment: ["comment body cannot be blank"]
  },
  session: { currentUserId: 3 }
}
```
