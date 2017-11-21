Component Hierarchy

## **Root**
### App
* Navbar
* MainPage
* Footer

***

## **Navbar**
### Session
* LoginForm:       route => login
* Signup:          route => signup
### Search (bonus)

***

## **MainPage**
### Landing Page
route => #/
1. LeftContainer
* CurrentReading => subContainer
* WantToRead => subContainer

2. MainContainer
* DiscoverBook => subContainer
* * BookReviews
* * BookRatings

3. RightContainer
* BookShelf => subContainer
* * BookReviews
* * BookRatings
* * AddBook w/Tags (bonus)

***

## Footer
### Nav            
route => #/footer
* About
* Github
* MainPage