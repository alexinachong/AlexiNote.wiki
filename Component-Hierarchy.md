# Component Hierarchy

## Functional Component Hierarchy
+ `Root`
  + `App`
    + `NavBar`(top, logged out)
    + `SideNavBar` (left, logged in)
    + `MainPage`(logged out)
    + `SessionPage`(sign up/log in)

## App
+ `App`
  + `NavBarContainer`
  + `SideNavBarContainer`
  + `ExpandedNavPopOutContainer`
  + `RichTextEditorContainer`
  + `NoteContainer`

## NavBar
+ `NavBar`
  + `SessionButtonsContainer` + `SessionButtons`
    + State: `session`

## SideNavBar
+ `SideNavBar`
  + `NavBarNotes`
  + `NavBarNotebooks`
  + `NavBarTags`

## MainPage
+ `Body`
+ `Footer`

## SessionPage
+ `SessionFormContainer`
  + `SignUpForm`
  + `LogInForm`
