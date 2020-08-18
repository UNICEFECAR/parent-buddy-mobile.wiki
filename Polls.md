## Tech solution
1. Unicef will use Drupal to create polls. 
2. Drupal will send web page to the mobile app and user will see this web page and interact with it
3. Results of the polls will be accessible from the Drupal for Unicef to analyze.
4. User will not be able to use polls offline, he must be connected to the internet. This is because we use Drupal.

## There are two types of design:
* Anketa o poboljsanju aplikacije [Mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239596_Unapre-enje_Aplikacije_-_1) 
* All other polls created in CMS should have this design: [Mockup 1](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239668) and [Mockup 2](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239674)

## Poll entity in CMS should have these fields:
* Title of the poll which will be shown as a homemessage (like "Kakvo je vaše roditeljsko iskustvo?" on [mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239669))  
* Poll ID, creation date, and tags should be returned through API for polls
* Questions:
   - All questions to be presented at one screen
   - Do not limit number of questions but put a Note in CMS "3 questions is an optimal number for a survey but you can add more questions if needed"
* Description of the question (like "Izaberite jedan ili više odgovora" on [mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239676))
* Answers which are available in one of these forms:
    - Yes, No ([mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239670))
    - Multiple choice ([mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239676))
    - Scale to choose time or some other data ([mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239672)). It will look slightly differently in accordance with available Drupal modules.
    - Empty textarea ([mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239678))
    - All forms should have field "Comment (Not mandatory)"
* Additional explanation next to Submit button (like "Vaše anonimne odgovore koristimo da unapredimo kvalitet aplikacije" on [mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239678)
* Date when polls should be shown in the mobile app will be identified by:
    - Date when they are added in CMS
    - Child age tag (the same as they are in the CMS right now)

## Possibility to add export of polls results to Excel  

## Mobile app
* All polls except Anketa o poboljsanju aplikacije are available only through homemessages. Anketa o poboljsanju aplikacije is available through About us screen ([mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239595)). This poll should have special tag so we can identify it.
* Show home message indicated in the CMS field "Homemessage text" and button "Popunite kratku anketu" according to the child age predefined tags. Show message for 20 days after child enters some age, and don't show the message after the user has taken the poll.
* If poll doesnt have the tag, show it immediatelly after its created, and 20 days after it was created. Hide the poll if user has taken it

## Multilanguage support
* Each country should have ability to create its own polls in its language
* Each country should have ability to translate polls to its language (is it necessary? NOT CONFIRMED YET)