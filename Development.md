## Homescreen messages 

[Homescreen development messages](https://github.com/byteout/halo-beba/wiki/Homescreen-development-messages-(Development))

## Main development screen: No birthday is entered

* No mockup for this scenario. 
* If date birth is NOT entered, show same message as on [home screen](https://invis.io/GBUJ3D6CV3E#/390238732_Home_Stranica_-_Prvi_Bebini_Podaci) to enter it. 
   - Ignore text of the message on the mockup, use:
       - Unesite podatke o rođenju deteta da biste imali uvid u sadržaje i funkcionalnosti aplikacije prilagođene uzrastu.
       - Enter data on child birth to benefit from the age specific content and app functionalities.
    - Ignore name of the button on the mockup, use:
       - Dodajte podatke o rođenju deteta
       - Enter data on child birth
    - User can unhide this message and button anytime when he clicks "Unhide". 
*  Show development cards for all periods
    - Periods are hard coded [here](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit?usp=sharing)
    - Development period has title ([Column B in the Sheet Razvoj deteta srpski](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit?usp=sharing) and subtitle ([Column C in the Sheet Razvoj deteta srpski of this document](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit?usp=sharing)
    - title and subtitle are hardcoded
*  Development period has description ([Column D in the Sheet Razvoj deteta srpski](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit?usp=sharing) 
   - description is hardcoded
*  All periods have no exclamation or check mark next to them like at the last card (7-9 months) at this [mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/397935205)
* Button "Popunite upitnik" is not shown
*  Button "Vise o ovom razvojnom periodu" is shown
    - It opens a hard coded article id
    - There are two id for both genders

## Main development screen: Birthday is entered

- [Mockup](https://invis.io/GBUJ3D6CV3E#/397935205_Razvojne_Prekretnice_-_Prazno_Stanje_V2)
- Show button "Popunite upitnik" and blue mark for a card for the current development period until all milestones are checked as completed. Change button "Popunite upitnik" to "Pogledajte upitnik o razvoju deteta" and blue exclamation mark to green check mark when user checks all milestones as completed.
- Show button "Pogledajte upitnik o razvoju deteta" and green check mark for previous development periods if all milestones were checked as completed.
- Show button "Ažurirajte upitnik o razvoju deteta" and red exclamation mark for previous development periods if not all milestones were checked as completed. Change button "Ažurirajte upitnik o razvoju deteta" to "Pogledajte upitnik o razvoju deteta" and red exclamation mark to green check mark when user checks all milestones as completed.
- Do not show any buttons and any marks for the upcoming development periods.
- Show button "Vise o ovom razvojnom periodu" for all periods
- Show titles, description and hardcoded article as described above 

## Edit period screen

- [Mockup](https://invis.io/GBUJ3D6CV3E#/397935209_Upitnik_O_Razvoju_Deteta)
- Milestones come from CMS
    - They are tagged by age
- Screen title is the same as on period card on previous screen (it's taken from [here](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit?usp=sharing)
- Before user starts checking milestones time subtitle is always same for all periods
    - "Sposobnosti i veštine iz ovog perioda koje dete treba da osvoji:"
- Rows with checkboxes
    - Rows are all milestones taken from CMS filtered by child age tag
        - Milestone title is shown near the checkbox
    - By clicking the arrow, milestone content is shown, as shown [here](https://invis.io/GBUJ3D6CV3E#/397935206_Upitnik_O_Razvoju_Deteta_-_Pitanja_Prenes-ena_Iz_Prethodnog_Meseca)
        - Milestone content is HTML returned by CMS as body text field in milestone entity
        - Read more is list of related articles. When clicked regular Article screen is opened
    - Milestones which are not checked are moved to the top of the same screen. [Mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/397935207)
        - All unchecked milestones have hardcoded title "Sposobnosti i veštine iz ovog perioda koje dete treba da osvoji:"
       - All checked milestones have hardcoded title "Sposobnosti i veštine iz ovog perioda koje je dete osvojilo:"
- Footer text
    - That is the warning text at the bottom of the screen
    - Texts are given in column G of [this document](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit?usp=sharing) 


        
