# Redux State
​
```javascript
{
   feed: {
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
   following: {
      1: {
         id: 1,
         userName: "john_smith",
       },
      2: {
         id: 2,
         userName: "jane_doe",
       },
   },
   comments: {
      1: {
         id: 1,
         userId: 2,
         imgId: 1,
         content: "some comment",
         edited: false,
      },
      2: {
         id: 2,
         userId: 3,
         imgId: 1,
         content: "some comment2",
         edited: false,
      },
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
         name: 'Demo'
      }
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 20 characters in length"
      ]
}
```