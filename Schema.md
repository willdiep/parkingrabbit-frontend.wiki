# Database Schema
## Users
| column name     | data type |                   details |
|-----------------|-----------|--------------------------:|
| id              | integer   |     not null, primary key |
| fname           | string    |                  not null |
| lname           | string    |                  not null |
| email           | string    | not null, indexed, unique |
| password_digest | string    |                  not null |
| session_token   | string    | not null, indexed, unique |
| timestamps      |           |                           |
* index on email, unique: true
* index on session_token, unique: true

## Bookings
| column name | data type |               details |
|-------------|-----------|----------------------:|
| id          | integer   | not null, primary key |
| listing_id  | integer   |     not null, indexed |
| guest_id    | integer   |     not null, indexed |
| start_date    | date      |              not null |
| end_date   | date      |              not null |
| timestamps      |           |                           |
* index on listing_id, foreign key referencing listing
* index on guest_id, foreign key referencing user

## Listings
| column name | data type |                   details |
|-------------|-----------|--------------------------:|
| id          | integer   |     not null, primary key |
| host_id     | integer   |         not null, indexed |
| title       | string    |                  not null |
| description | text      |                  not null |
| address     | string    | not null, indexed, unique |
| city        | string    |         not null, indexed |
| lat         | float     |                  not null |
| long        | float     |                  not null |
| price       | float     |                  not null |
| timestamps      |           |                           |
* index on host_id, foreign key referencing user
* index on address, unique: true
* index on city

## Listing Amenities
| column name | data type |               details |
|-------------|-----------|----------------------:|
| id          | integer   | not null, primary key |
| listing_id  | integer   |     not null, indexed |
| amenity_id  | integer   |     not null, indexed |
| timestamps      |           |                           |
* index on listing_id, foreign key referencing listing
* index on amenity_id, foreign key referencing amenity

## Amenities
| column name | data type |               details |
|-------------|-----------|----------------------:|
| id          | integer   | not null, primary key |
| name        | string   |              not null |
| timestamps      |           |                           |

## Reviews
| column name | data type |               details |
|-------------|-----------|----------------------:|
| id          | integer   | not null, primary key |
| listing_id  | integer   |     not null, indexed |
| author_id   | integer   |     not null, indexed |
| body        | text      |              not null |
| accuracy    | integer   |              not null |
| communication    | integer   |              not null |
| cleanliness    | integer   |              not null |
| location    | integer   |              not null |
| check_in    | integer   |              not null |
| value    | integer   |              not null |
| timestamps      |           |                           |
* index on listing_id, foreign key referencing listing
* index on author_id, foreign key referencing user