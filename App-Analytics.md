## GENERAL CUSTOM EVENTS
- userHasRegistered
    - When user used CMS to register account
- userHasLoggedIn
    - When user has logged in with any method
- appHasOpened
    - When user opens previously closed app
- articleHasOpened
    - When user opens an article
    - Payload should have categoryName
- faqHasOpened
    - When user opens FAQ accordion item
    - Payload should have categoryName
- mainMenuItemClick
    - When user clicks one of the items in the drawer menu
    - Payload should have menu item name (Growth, Development, ...)
- logSearch
    - When user searches for a search term
## ONLY IF USER AGREES
App should collects the following data if a user agrees to share his data in Terms and Conditions.
- onChildAgeSave
    - When user saves child age
- onChildGenderSave
    - When user saves child gender
- onParentGenderSave
    - When user saves parent gender
- onAdditionalChildEntered
    - When user enters additional child

If new events are added/edited in the future, the app should be recompiled. 