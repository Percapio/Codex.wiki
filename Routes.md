## FrontEnd Routes
* /login
* /signup
* /books -> DiscoverBooks
* /books/:id -> BookReview, BookRatings, CurrentReading, WantToRead
* /books/bookshelf/:id -> Bookshelf
* /books/new -> AddBook w/Tags

***

## API Endpoints
### Users
* POST `/api/users` -> sign up

### Books
* GET `/api/books` -> returns book feed
* GET `/api/books/:id` -> returns specific book
* GET `/api/books/bookshelf/:id` -> returns specific bookshelf
* PATCH `/api/books/bookshelf/:id` -> edits a specific bookshelf
* DELETE `/api/books/bookshelf/:id` -> deletes a specific bookshelf
* POST `/api/books` -> creates a specific book