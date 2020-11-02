SignSetta is an app that requires swift deployment and maintainability in order to appropriately display flashcards and scores to the users in real time. As such, SignSetta uses a MERN stack, consisting of MongoDB, Express.js, React.js, and Node.js. 

### Backend: MongoDB/Express

Our backend will be designed to work on both mobile and web. The frontend and backend are separate enough to the point that one can be modified without affecting the other. The user data, including a user's tier, flashcards learned, lessons being taken, and practice flashcards, along with the the flashcards themselves will be stored as nodes in a tree structure. 

Technical challenges:

* Learning how to find cards with a certain attribute
* Knowing when to filter data in the frontend in the backend
* Getting the user's cards and a category's cards


### Frontend: React/Node.js

The frontend will be built and displayed using the react-redux cycle. Flashcards will be displayed The Web app will also provide search capability for specific lessons and flashcards.

Technical challenges:

* Connecting AWS to mongoDB
* Reading data from MongoDB database and organizing for display
* Implementing different searches for individual flashcards and lessons
* Creating a functioning search bar
