```js
{
  session: {
     isAuthenticated: Boolean,
     user: {  
              id: 1245,
              username: "jon_snow100",
              email: "ilikebeans12@sugar.com",
              password: "roeiqtoi45j904ij2092hy085092o",
              cards: [1,3,6,2],
              profilePicture: "image_url",
              timestamps: datetime
     },
     isSignedIn: Boolean
  },
  errors: {
     session_errors: []
  },
  entities: {
     cards: {
       1: {
         frontside: "img_url" ,
         backside: "this is a description",
         category: "alphabet"
       }
     },
     categories: {
       1: {
          name: "alphabet",
          cards: [1]
       }
     }
  }
}