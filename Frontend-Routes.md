```
Our components are organized as follows:

* Root
* * App
* * * NavBar
* * * (main component goes here)
* * * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* /
* * 

* /login
* * SessionForm

* /signup
* SessionForm

* /feed
* * PinIndex
* * * PinIndexItem

* /users/:userId
* * ProfileComponent
* * BoardIndex
* * * BoardIndexItem
* /users/:userId/boards/:boardId
* * * * BoardPinsIndex
* * * * * BoardPinsIndexItem

* /pins/new
* * PinForm

* /pin/:pinId
* * pinShow

* /pins/:pinId/edit
* PinForm

* /boards/new
* * BoardForm

* /board/:boardId
* * boardShow

* /boards/:boardId/edit
* BoardForm

* /users/:userId/following
* * followedUsersIndex

* /users/:userId/followers
* * followersIndex
```