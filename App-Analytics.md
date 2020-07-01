**App should collects the following data: **

**By country** (% or number out of total number): 

1. Number of:
- installs
- registered users
- logged users
- sessions
2. % or number out of total number:
- time spent in application
- the most popular articles by article and category
- the most popular FAQ by FAQ and category
- the most popular content/screens/functionalities 
- the less popular content/screens/functionalities 

**App should collects the following data if a user agrees to share his data in Terms and Conditions:**

**By country:**
% or number out of total number:
- child age
- child gender
- parent gender
- parents who created profile for one child, two children, three children, etc.
- number of profiles which haven't marked all milestones in the previous development periods 
- number of profiles which haven't marked that they received all vaccinations in the previous development periods

**These predefined logs should be added as well or can help to achieve collection of analytics described above:**

logAppOpen
* App Open event. By logging this event when an App is moved to the foreground, developers can understand how often users leave and return during the course of a Session. Although Sessions are automatically reported, this event can provide further clarification around the continuous engagement of app-users.
* logLogin - Login event. Apps with a login feature can report this event to signify that a user has logged in.
* logSearch
Search event. Apps that support search features can use this event to contextualize search operations by supplying the appropriate, corresponding parameters. This event can help you identify the most popular content in your app.
* logSelectContent
Select Content event. This general purpose event signifies that a user has selected some content of a certain type in an app. The content can be any object in your app. This event can help you identify popular content and categories of content in your app.

**Other analytics will be added in later phase when the first bunch of data is collected.**

