Redux State Shape

 {

    users: {

       1: {

          id: 1,

          username: "Demo",

          email: "demo@aa.io"

       },

    },

    reviews: {

       1: {

          id: 1,

          userId: 1

          title: "Sad Disco",

          artist: "flipturn",

          type: "song",

          rating: 5,

          review: "best song of the year",

          image_url: "image_url"
       },
       2: {
          id: 2,
          userId: 2
          title: "End of Summer",
          artist: "Tame Impala",
          type: "song",
          rating: 4,
          review: "its very different from his usual stuff but surprisingly I like it",
          image_url: "image_url"
       },
    },
    mixes: {
       1: {
          id: 1,
          userId: 1,
          title: "Back In My Day",
          description: "Classics and Oldies",
          spotifyUris: ["spotify:track:6rqhFgbbKwnb9MLmUQDhG6", "spotify:track:3TO7bbrUKrOSPGRTB5MeCz"]
       },
       2: {
          id: 2,
          userId: 2,
           title: "musicals",
           description: "movie and shows tunes",
           spotifyUris: ["spotify:track:7DZdbvYVYF3JSxnS81au7u", "spotify:track:2MfEQfjPh7upzVnX5Ziyj9"]
       },
       reactions: {
       1: {
          id: 1,
          userId: 3,
          reviewId: 1,
          type: "like",
       },
       2: {
          id: 2,
          userId: 3,
          reviewId: 2,
          type: "hot take",
       },
      follows
       1: {
          id: 1,
          followerId: 1,
          followedId: 2,
       },
    },
    session: {
       user: {
          id: 1,
          name: 'Demo'
       }
    },
    errors: [
          "Unauthorized",
          "Incorrect username/password combination",
          "Rating must be integer between 1 and 5"
       ]
 }