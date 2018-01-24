# Component Hierarchy

## Functional Component Hierarchy
+ `Root`
  + `App`
    + `NavBar`(top, logged out)
    + `SessionNavBar` (left, logged in)
    + `MainPage`

## NavBar
+ `NavBar`
  + `Session Buttons Container` + `SessionButtons`
    + State: `session`

## SessionNavBar
+ `SessionNavBar`
  + `Notes`
  + `Notebooks`
  + `Tags`