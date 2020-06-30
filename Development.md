## Home screen messages

- [Mockup](https://invis.io/GBUJ3D6CV3E#/390239857_Home_Stranica_-_Razvojni_Doga-aji)
- Show only if birthdays is entered
    - Show message: "Gvozden uskoro puni 3 meseca"
    - Show this message 10 days before Gvozden has 3 months 
    - Show button: "Pratite i podsticite detetov razvoj"
        - When this button is clicked it opens main growth screen

## Main development screen: No birthday is entered

- No mockup for this scenario. 
- Show development cards for all periods
    - Periods are hard coded [here](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit#gid=0)
    - All periods have no mark next to them like at the last card (7-9 months) at this [mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/397935205)
- Button "Popunite upitnik" is not shown
- Button "Vise o ovom razvojnom periodu" is shown
    - It opens a hard coded article id
    - There are two id for both genders

## Main development screen: Birthday is entered

- [Mockup](https://invis.io/GBUJ3D6CV3E#/397935205_Razvojne_Prekretnice_-_Prazno_Stanje_V2)
- Show button "Popunite upitnik" and red exclamation mark for a card for the current development period until all milestones are checked as completed. Change button "Popunite upitnik" to "Pogledajte upitnik o razvoju deteta" and red exclamation mark to green check mark when user checks all milestones as completed.
- Show button "Pogledajte upitnik o razvoju deteta" and green check mark for previous development periods if all milestones were checked as completed.
- Show button "Ažurirajte upitnik o razvoju deteta" and red exclamation mark for previous development periods if not all milestones were checked as completed. Change button "Ažurirajte upitnik o razvoju deteta" to "Pogledajte upitnik o razvoju deteta" and red exclamation mark to green check mark when user checks all milestones as completed.
- Do not show any buttons and any marks for the upcoming development periods.
- Show button "Vise o ovom razvojnom periodu" for all periods

## Edit period screen

- [Mockup](https://invis.io/GBUJ3D6CV3E#/397935209_Upitnik_O_Razvoju_Deteta)
- Milestones come from CMS
    - They are tagged by age
- Header title has text and date
    - title is hardcoded
- Screen title is the same as on period card on previous screen (it's taken from [here](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit#gid=0))
- Subtitle is always same for all periods
    - "Sposobnosti i veštine iz ovog perioda koje dete treba da osvoji:"
- Rows with checkboxes
    - Rows are all milestones taken from CMS filtered by child age tag
        - Milestone title is shown near the checbox
    - By clicking the arrow, milestone content is shown, as shown [here](https://invis.io/GBUJ3D6CV3E#/397935206_Upitnik_O_Razvoju_Deteta_-_Pitanja_Prenes-ena_Iz_Prethodnog_Meseca)
        - Milestone content is HTML returned by CMS as body text field in milestone entity
        - Read more is list of related articles. When clicked regular Article screen is opened
    - Milestones which are not checked are transferred to the next period and to all following periods until user checks them
        - All unchecked milestones (from the current and from all previous periods) are shown at the top of the screen with the hardcoded title "Sposobnosti i veštine iz prethodnog perioda koje dete treba da osvoji:"
       - All other milestones related to this period have hardcoded title "Sposobnosti i veštine iz ovog perioda koje dete osvaja:"
- Footer text
    - That is the warning text at the bottom of the screen
    - Texts will be give in column F of this document 
(https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit#gid=1372613002)
        - Are they always the same for one language?
