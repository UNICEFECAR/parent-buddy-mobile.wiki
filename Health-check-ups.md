## Resources
* [Mock-ups](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239427)
* Interpretation texts in Serbian:  sheet Lekarski pregledi in [online doc](https://docs.google.com/spreadsheets/d/1qVufJjKML2Pk64Fz2-nxXXCfW59xlth-i8Q4IpBRi7Y/edit?usp=sharing)
* Interpretation texts in English: sheet Health Checkups - English in [online doc](https://docs.google.com/spreadsheets/d/1qVufJjKML2Pk64Fz2-nxXXCfW59xlth-i8Q4IpBRi7Y/edit?usp=sharing)

## Homescreen health checkup messages

[Homescreen health checkup messages](https://github.com/byteout/halo-beba/wiki/Homescreen-health-checkup-messages)

## Main Health checkups screen: Birthday is not entered 
* No mockup but use this [Mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/417519069) 
* If date birth is NOT entered, show same message as on [home screen](https://invis.io/GBUJ3D6CV3E#/390238732_Home_Stranica_-_Prvi_Bebini_Podaci) to enter it. 
   - Ignore text of the message on the mockup, use:
       - Unesite podatke o rođenju deteta da biste imali uvid u sadržaje i funkcionalnosti aplikacije prilagođene uzrastu.
       - Enter data on child birth to benefit from the age specific content and app functionalities.
    - Ignore name of the button on the mockup, use:
       - Dodajte podatke o rođenju deteta
       - Enter data on child birth
    - User can unhide this message and button anytime when he clicks "Unhide". 
* Show cards with all age periods as indicated in the file with Interpretation texts. 
    - Title is indicated in column B
    - Subtitle is indicated in column C
    - The duration of each period is indicated in column H
* All age periods cards have no mark next to them
* All age periods cards have these texts:
   - Podaci o vakcini nisu uneti
   - Podaci o merenju nisu uneti 
* When user clicks on "Vise o pregledima u ovom periodu", show  hardcoded article which ID is indicated in column F.
* User can not change data in age periods, but user can read hardcoded articles for all age periods
* Do not show buttons "Upišite podatke sa pregleda" and "Dodajte podsetnik za pregled" 
  
## Main Health checkups screen: Birthday is entered 
[Mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/417519069) 
* Show all age period cards as indicated in the file with Interpretation texts. The duration of each period is indicated in column H.
* All data collected from previous regular and additional health check-ups (date of check-up, vaccinations, weight and height, doctor's advice/comment) is reflected at this screen 
    - Ignore text on mockup, show "Dete je primilo vakcine:"
    - Vaccinations should be presented in the same way as in Vaccinations functionality.If user checks vaccinations here, it is reflected in Vaccinations and vice versa.
    - Measurements should be presented in the same way as in Growth functionality.If user enters data for measurements here, it is reflected in Growth and vice versa.
*  At this mock-up child is 17-24 months old. All health check-ups for the previous age periods should be shown marked with green checkmark as on the mockup of this screen if user has filled in mandatory fields in the health [check-up screen](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239437). He can say "yes" or "no" and it will mean that mandatory field has been filled in.
* If he said "yes" but hasn't entered required data in additional text boxes "Težina, g", "Visina, cm" and/or check boxes on vaccinations, when he clicks "Save" he has no ability to change these fields in the future. Such health check-up cards should be marked with blue exclamation mark as shown on the mockup. 
* All future periods should have no mark next to them
* When user clicks on "Vise o pregledima u ovom periodu", show  hardcoded article which ID is indicated in column F.   
* User can not change data in previous and future age periods, but user can read hardcoded articles for all age periods.

## There are two types of check-ups: regular (redovni) and additional (vanredni)
   - Current age has two cards for user to fill in: regular and additional check-up. Both cards are active only during current age period. 
   - There is only **one **regular check-up during one age period. It should be named "Sledeći redovan preventivni pregled"
   - There can be unlimited number of additional check-ups named "Vanredni lekarski pregled". That is why this card should be always available during the current age period. If user fills it in, another card appears.

## **Card "Sledeci redovan preventivni pregled"**
When user clicks "Upišite podatke sa pregleda" it leads him to this screen:
https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239435
* All fields except doctor's advice/comment are mandatory
* If user clicks "Da" for "Da li je dete izmereno" additional text boxes "Težina, g", "Visina, cm" are displayed as shown on [this mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/417451991)
* If user clicks "Da" for "Da li je dete primilo vakcinu?" check boxes on vaccinations are displayed. Each period has its own vaccinations indicated in column D. Each vaccination check box has help icon on the right side of the text (not accordion like on mockups). When you click on help icon, hardcoded article which ID is indicated in column E is opened. 
* Check boxes consist of vaccinations a baby hasn't received  in the previous periods "Vakcine iz prethodnog perioda" and vaccinations for the current age period "Vakcine planirane u ...periodu". If user checks vaccinations here it should be reflected in Vaccination functionality and vice versa. 

When user clicks "Dodajte podsetnik za pregled" it leads him to this screen:
https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239453

## Card "Vanredni lekarski pregled"(should be always available for the current age period)
When user clicks "Upišite podatke sa pregleda" it leads him to this screen:
https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239436
    - The same logics applies as with regular health check-up
 
When user clicks "Dodajte podsetnik za pregled" it leads him to this screen: 
https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239453 
   