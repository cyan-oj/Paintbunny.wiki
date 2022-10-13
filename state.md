# Sample State

```javascript
{
  entities: {
    drawings: {
      1: {
        id: 1,
        artistId: 5,
        imgUrl: "onesampleurl.pix.internet",
        comments:[ 400, 417 ]
      },
      2: {
        id: 2,
        imgUrl: "twosampleurl.pix.internet",
        artistId: 22,
        comments: []
      },
      3: {
        id: 3,
        imgUrl: "threesampleurl.pix.internet",
        artistId: 5,
        comments: [ 1 ]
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
    comments: {
      400: {
        id: 400,
        authorId: 5,
        body: "bark bark"
      },
      402: {
        id: 402,
        authorId: 22,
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
        faverId: 5
      },
      50: {
        faverId: 22
      }
    },
  ui: {
    loading: true/false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 2 }
}
```
