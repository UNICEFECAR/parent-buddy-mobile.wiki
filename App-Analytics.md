## GENERAL CUSTOM EVENTS
- userHasRegistered - # of users registered
    - When user used CMS to register account
    - **Byteout will send an event to Google when each registration happens. Then Unicef will collect number of registered users from Google report and other related information (gender, age, location, etc). The same logics applies to all required data in this Wiki marked with #**
- userHasLoggedIn- # of log ins
    - When user has logged in with any method
- appHasOpened - # of repeated visits to the app 
    - When user opens previously closed app
- articleHasOpened
    - When user opens an article - # of articles opened
    - Payload should have categoryName/ID/date when opened (so that Unicef can monitor uptake through time)
- faqHasOpened - # of FAQ opened
    - When user opens FAQ accordion item
    - Payload should have categoryName/ID
- mainMenuItemClick
    - When user clicks one of the items in the drawer menu
    - Payload should have menu item name (Growth, Development, ...)
    - do not log click on Growth and/or Development and/or Health Check-ups and/or Vaccinations if user clicks on them but hasn't choose to follow them
- logSearch - # of searches – Unicef will extract frequent words searched for from Google report
    - When user searches for a search term
    - log Search Query, unique anonymous User ID and timestamp in one record
- logSurveySubmit
    - When user clicks Submit in survey - # number of users who participated in surveys or provided feedback, their gender, their child's age and gender
    - Payload should have survey name/ID/date when submitted
- ExitApp - Unicef will extract total usage time of the application
    - When user quits application
- Unicef will additionally extract from Google report:
    - number of users who uninstalled the app
    - frequency of use - # of users  who use the app at least once per week,  once per month
  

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

**If new events are added/edited in the future, the app should be recompiled.**