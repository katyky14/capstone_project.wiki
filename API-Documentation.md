
### Log in User

Log in a current user with valid credentials

> * Request
> > * Method: Post
> > * URL: /api/login

### Sign up a user

Creates new user with all the require information

> * Request
> > * Method: Post
> > * URL: /api/signup

### Get all business

Return all businesses 

> * Request
> > * Methods: GET
> > * URL: /api/business 

### Get all business owned by the current user

> * Require authentication
> * Request
> > * Methods: GET
> > * URL: /api/business/current

### Get details of a business by id

> * Request
> > * Methods: GET
> > * URL: /api/business/:business_id

### Create a business

> * Require authentication
> * Request
> > * Methods: POST
> > * URL: /api/business

### Edit a business

> * Require authentication
> * Request
> > * Methods: PUT
> > * URL: /api/business/:business_id

### Delete a business

> * Require authentication
> * Request
> > * Methods: DELETE
> > * URL: /api/business/:business_id

### Get all reviews by business id

> * Request
> > * Methods: GET
> > * URL: /api/business/:business_id/reviews

### Edit a review

> * Require authentication
> * Request
> > * Methods: PUT
> > * URL: /api/reviews/:reviews_id

### Delete a review

> * Require authentication
> * Request
> > * Methods: DELETE
> > * URL: /api/reviews/:reviews_id


