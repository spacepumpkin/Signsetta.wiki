# HTML
`GET / StaticPagesController#root`

# API Endpoints(Backend)
## session
* POST `/api/session` - new session, login
* DELETE `/api/session` - end session, logout

## user
* GET `/api/users/:id` - gets current user profile
* POST `/api/user` - sign up user

## lessons
* GET `/api/lessons/:id` - gets current lesson

## categories
* GET `/api/categories/:id` - gets current category
* GET `/api/categories` - category index

## practice cards
* GET `/api/cards/:category_id` - gets current category cards