# Redux State
​
```javascript
{
   feed: {
      images: {
         1: {
             id: 1,
             userId: 1,
             imgUrl: "url.com",
             caption: "text here",
             totalLikes: 0,
             createdAt: timestamp
         },
         2: {
             id: 2,
             userId: 1,
             imgUrl: "url2.com",
             caption: "text here2",
             totalLikes: 0,
             createdAt: timestamp
         },
      },
      loading: false,
      errors: []
      
   },
   following: {
      users: {
         1: {
            id: 3,
            userName: "john_smith3",
            profileImgUrl: "url.here"
         },
         2: {
            id: 4,
            userName: "jane_doe4",
            profileImgUrl: "url.here"
         },
      },
      loading:  false,
      errors: []
   },
   followers: {
      users: {
         1: {
            id: 1,
            userName: "john_smith1",
            profileImgUrl: "url.here"
         },
         2: {
            id: 2,
            userName: "jane_doe2",
            profileImgUrl: "url.here"
         },
      },
      loading:  false,
      errors: []
   },
   comments: {
      comments: {
         1: {
            id: 1,
            userId: 2,
            imgId: 1,
            content: "some comment",
            edited: false,
            createdAt: timestamp
         },
         2: {
            id: 2,
            userId: 3,
            imgId: 1,
            content: "some comment2",
            edited: false,
            createdAt: timestamp
         },
      },
      loading:  false,
      errors: []
   },
   likes: {
      1: {
         id: 1,
         userId: 2,
         imgId: 1,
      },
      2: {
         id: 2,
         userId: 3,
         imgId: 1,
      },
   },
   session: {
      user: {
         id: 1,
         name: 'Demo',
         profileImgUrl: "url.here"
      }
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 20 characters in length"
      ]
}
```