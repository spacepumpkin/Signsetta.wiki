SignSetta is an app that requires swift deployment and maintainability in order to appropriately display flashcards and scores to the users in real time. As such, SignSetta uses a MERN stack, consisting of MongoDB, Express.js, React.js, and Node.js. 

### Backend: MongoDB/Express

Our backend will be designed to work on both mobile and web. The frontend and backend are separate enough to the point that one can be modified without affecting the other. The user data, including a user's tier, flashcards learned, lessons being taken, and practice flashcards, along with the the flashcards themselves will be stored as nodes in a tree structure. 

Technical challenges:

Incorporating the user scores and tiers within the database along with a user's particular mastery of specific flashcards within lessons.
Connecting the Chrome extension’s data collection to the MongoDB database

### Frontend: React/Node.js

The frontend will be built and displayed using the react-redux cycle. Flashcards will be displayed The Web app will also provide search capability for specific lessons and flashcards.

Technical challenges:

Reading data from MongoDB database and organizing for display
Implementing different searches for individual flashcards and lessons
