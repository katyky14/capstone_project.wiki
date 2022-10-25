
### Log in User

> * Request
> > * Post
> > * URL: /api/session
> > * Headers: Content-Type: application/json
> > * Body:

> * Successful Response
> > * Headers:
> > * Content-Type: application/json

> * Error Response: Invalid Credentials
> > * Headers: Content-Type: application/json


## Business

### Get all business

> * Request
> > * URL: /api/business or restaurants
> > * Methods: GET
> > * Body: none
> * Successful Response
> > * Headers: Content-type: application/json
> > * Body: `{ 
Business [ { 
id, owner_id, address, city, state, country, description, title/name, price, image_url ]}`



