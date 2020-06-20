# Backend Routes
## HTML
* ```GET / StaticPagesController#root```
## API Endpoints
### Users
* ```POST/api/users``` - Sign up
### Session
* ```POST/api/session``` - Log in
* ```DELETE/api/session``` - Log out
### Listings
* ```GET/api/listings``` - All listings
* ```GET/api/listings/:id``` - Show specific listing
### Bookings
* ```GET/api/bookings``` - All bookings (filtered by current user or listing ID)
* ```POST/api/listings/:id/bookings``` - Create new booking for specific listing
* ```PATCH/api/bookings/:id``` - Edit booking
* ```DELETE/api/bookings/:id``` - Delete booking
### Reviews
* ```GET/api/reviews``` - All reviews (filtered by listing ID)
* ```POST/api/listings/:id/reviews``` - Create new review for specific listing
* ```PATCH/api/reviews/:id``` - Edit review
* ```DELETE/api/reviews/:id``` - Delete booking




