## Home screen messages (PLEASE SKIP FOR NOW. IT IS NOT CONFIRMED YET)

- [Mockup](https://invis.io/GBUJ3D6CV3E#/390239857_Home_Stranica_-_Razvojni_Doga-aji)
- Show only if birthdays is entered
    - Show message: "Gvozden uskoro puni 3 meseca"
    - Show this message 10 days before Gvozden has 3 months 
    - Show button "Ažurirajte podatke o razvoju deteta" 10 days before Gvozden has 3 months in case user hasn't marked all milestones for the previous development periods
        - When this button is clicked it opens main development screen (NISAM STAVILA da vodi na upitnik za konkretni razvojni period jer moze da bude vise nepopunjenih perioda, a dugme moze da vodi samo na jedan ekran)
   
- Show "Gvozden je napunio 3 meseca" during first 10 days of development period 
- Show button: "Pratite i podstičite detetov razvoj" during first 10 days of each month of child's life independently whether he checked milestones or not 
        - When this button is clicked it opens screen with the milestones of current development period


## Main development screen: No birthday is entered

- No mockup for this scenario. 
- Show development cards for all periods
    - Periods are hard coded [here](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit#gid=0)
    - Development period has title ([Column B in the Sheet Razvoj deteta srpski](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit?usp=sharing) and subtitle ([Column C in the Sheet Razvoj deteta srpski of this document](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit?usp=sharing)
    - title and subtitle are hardcoded
- Development period has description ([Column D in the Sheet Razvoj deteta srpski](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit?usp=sharing) 
   - description is hardcoded

    - All periods have no exclamation or check mark next to them like at the last card (7-9 months) at this [mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/397935205)
- Button "Popunite upitnik" is not shown
- Button "Vise o ovom razvojnom periodu" is shown
    - It opens a hard coded article id
    - There are two id for both genders

## Main development screen: Birthday is entered

- [Mockup](https://invis.io/GBUJ3D6CV3E#/397935205_Razvojne_Prekretnice_-_Prazno_Stanje_V2)
- Show button "Popunite upitnik" and blue mark for a card for the current development period until all milestones are checked as completed. Change button "Popunite upitnik" to "Pogledajte upitnik o razvoju deteta" and red exclamation mark to green check mark when user checks all milestones as completed.
- Show button "Pogledajte upitnik o razvoju deteta" and green check mark for previous development periods if all milestones were checked as completed.
- Show button "Ažurirajte upitnik o razvoju deteta" and red exclamation mark for previous development periods if not all milestones were checked as completed. Change button "Ažurirajte upitnik o razvoju deteta" to "Pogledajte upitnik o razvoju deteta" and red exclamation mark to green check mark when user checks all milestones as completed.
- Do not show any buttons and any marks for the upcoming development periods.
- Show button "Vise o ovom razvojnom periodu" for all periods
- Show titles, description and hardcoded article as described above 

## Edit period screen

- [Mockup](https://invis.io/GBUJ3D6CV3E#/397935209_Upitnik_O_Razvoju_Deteta)
- Milestones come from CMS
    - They are tagged by age
- Screen title is the same as on period card on previous screen (it's taken from [here](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit#gid=0))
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
    - Texts are given in column G of [this document](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit#gid=0) 


        
