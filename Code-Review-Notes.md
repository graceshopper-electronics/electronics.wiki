## Code Review 1 (9/17/20)

separate categories table
- allows product to have many categories and categories to have many products
- makes it easy to add categories
- easy to update categories
- makes filtering easier


What user ids do unauthenticated users have?

Cart Persistence
- merge existing cart when a user is unauthorized to the cart that's saved in the db
- logged in users don't need to deal with sessions

Session
- any time a client logs in, there is a session created for it which is created in a sessions table in the db
- how boilermaker sessions are set up
  - sessions are only created when a user logs in
  - the only thing the code is using is the user in the session content object
  - when you log out, the session is destroyed
  - when a info is added to the session, it is not destroyed
- another way to create a session is just by updating the session
- there is a session object that is attached to the req object



### Todos
- [ ] add rating (1-5) column to reviews table
- [ ] add category table that has a many to many relationship between categories and items
- [ ] add oauth set-up to project board



## Code Review 2 (9/19/20)

- reconsider how items are being stored in the cart - maybe only store the item id?
- include quantity in order table
- maybe adding unauthenticated users?
- make adding products more restful by including an item id
- fix price stuff for order history
- clean up data in store
- admin stuff before oauth



## Code Review 3 (9/23/20)

- [ ] add categories to seed
- [ ] work on login
- [ ] change css file to work
- [ ] resolve conflict for order history - by reordering routes and taking care of logic
- [ ] fix description form with some form validation
- [ ] make update category more intuitive
- [ ] change the axios request to grab reviews and post them to a thunk
- [ ] make a logout button
- [ ] make an add to cart notification
- [ ] add to cart from single item
- [ ] make the change quantity functionality more obvious
- [ ] change seed data to not be Chris's address
- [ ] fix order quantity bug
- [ ] decrease items inventories when you place order
- [ ] fix login refresh bug
- [ ] fix quantity merge bug so that the correct quantity is displayed on the front-end
- [ ] check order associations after the merge - check to see how many orders are being referenced
- [ ] fix 'categorey' typo
- [ ] use history.push from the route params to use the offset to make routes restful and make the page number show up in the browser
- [ ] make it possible to filter for multiple categories

