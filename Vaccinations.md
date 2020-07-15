[Mock-ups](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239438)

## Main vaccination screen: No birthday is entered
* No mockup but use this [Mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/417911789) 
* Start with heading "Vakcinacije"
* Show cards for all age periods indicated in column A of [this document (sheet Imunizacija)](https://docs.google.com/spreadsheets/d/1qVufJjKML2Pk64Fz2-nxXXCfW59xlth-i8Q4IpBRi7Y/edit?usp=sharing)
    - Age periods and names of vaccinations will differ from country to country (do not hardcode them?)
    - Age period has title indicated in column B of [this document (sheet Imunizacija)](https://docs.google.com/spreadsheets/d/1qVufJjKML2Pk64Fz2-nxXXCfW59xlth-i8Q4IpBRi7Y/edit?usp=sharing)
    - Every card begins with subtitle "Vakcine" (ignore texts "Da li je dete vakcinisano?" i "Predstojeca vakcinacija" on mockup)
    - Show list of vaccinations for each period as indicated in column C of [this document (sheet Imunizacija)](https://docs.google.com/spreadsheets/d/1qVufJjKML2Pk64Fz2-nxXXCfW59xlth-i8Q4IpBRi7Y/edit?usp=sharing)
    - Below each vaccination show "Više o vakcini i bolestima od kojih štiti"
         - It opens a hard coded article id indicated in column D of [this document (sheet Imunizacija)](https://docs.google.com/spreadsheets/d/1qVufJjKML2Pk64Fz2-nxXXCfW59xlth-i8Q4IpBRi7Y/edit?usp=sharing)
    - All age periods and vaccinations have no exclamation or check mark next to them like at the last card (17-24 months) 
    - Do not show buttons "Upišite podatke sa vakcinacije" and "Dodajte podsetnik za posetu lekara"

## Main vaccination screen: Birthday is entered
* [Mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/417911789) 
* Start with heading "Vakcinacije"
* Show cards of all age periods indicated in column A of [this document (sheet Imunizacija)](https://docs.google.com/spreadsheets/d/1qVufJjKML2Pk64Fz2-nxXXCfW59xlth-i8Q4IpBRi7Y/edit?usp=sharing)
    - Age periods and names of vaccinations will differ from country to country (do not hardcode them?)
    - Age period has title indicted in column B of [this document (sheet Imunizacija)](https://docs.google.com/spreadsheets/d/1qVufJjKML2Pk64Fz2-nxXXCfW59xlth-i8Q4IpBRi7Y/edit?usp=sharing)
    - Every card begins with subtitle "Vakcina" (ignore texts "Da li je dete vakcinisano?" i "Predstojeca vakcinacija" on mockup)
    - Show list of vaccinations for each period as indicated in column C of [this document (sheet Imunizacija)](https://docs.google.com/spreadsheets/d/1qVufJjKML2Pk64Fz2-nxXXCfW59xlth-i8Q4IpBRi7Y/edit?usp=sharing)
    - Below each vaccination show "Više o vakcini i bolestima od kojih štiti"
         - It opens a hard coded article id indicated in column D of [this document (sheet Imunizacija)](https://docs.google.com/spreadsheets/d/1qVufJjKML2Pk64Fz2-nxXXCfW59xlth-i8Q4IpBRi7Y/edit?usp=sharing)

* Show additionally at the card of the current age period:
     - Red exclamation mark next to the name of age period. It changes to green check mark when all vaccinations from current age period are marked as received
     - Red exclamation mark next to vaccinations for which data at Redovni lekarski pregled screen or Vanredni lekarski pregled screen was not entered. When data for a vaccination is entered change red exclamation mark to green check mark and show date when the vaccination was received. 
     - Show buttons "Upišite podatke sa vakcinacije" and "Dodajte podsetnik za posetu lekara"  until all vaccinations are checked as received. 
    - Button "Upisite podatke sa vakcinacije" leads to [Redovni lekarski pregled screen](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239435). If user has already entered data in Redovni lekarski pregled for this period in Health Check-ups, it should lead to [Vanredni lekarski pregled screen](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239436). 
    - "Dodajte podsetnik za vakcinaciju" leads to [Podsetnik za redovni lekarski pregled screen](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239453). If user has already entered data in Redovni lekarski pregled for this period in Health Check-ups, it should lead to [Podsetnik za Vanredni lekarski pregled screen](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/422778387).
    - If user has already entered data for vaccinations in Health checkups functionality, show them with green green check mark and show date when the vaccinations were received. The same screens for data entry (Redovni and Vanredni lekarski pregled) are used in both functionalities.

* Cards of the previous age periods:
   - list all vaccinations for those periods including those which were entered through Health checkups functionality
   - have no buttons to enter data
   - marked accordingly if data for vaccinations was entered or not 
   - user can read about previous vaccinations through "Više o vakcini i bolestima od kojih štiti"

* Cards of future age periods:
   - list all vaccinations for those periods
   - have no buttons to enter data
   - have no marks
   - user can read about future vaccinations through "Više o vakcini i bolestima od kojih štiti"

## Health checkup screen
* When user clicked on "Upisite podatke sa vakcinacije" at the main vaccination screen it leaded him to [Redovni lekarski pregled screen](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239435). If user has already entered data in Redovni lekarski pregled for this period in Health Check-ups, it should lead to [Vanredni lekarski pregled screen](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239436).
* All fields except doctor's advice/comment are mandatory
* If user clicks "Da" for "Da li je dete izmereno" additional text boxes "Težina, g", "Visina, cm" are displayed as shown on the mockup
* If user clicks "Da" for "Da li je dete primilo vakcinu?" check boxes on vaccinations are displayed. Each period has its own vaccinations indicated in column C. Each vaccination check box has accordion. When you click on accordion you see "Vise o vakcini i bolestima od kojih stiti" with the link to hardcoded article which ID is indicated in column D.
* Check boxes consist of vaccinations a baby hasn't received in the previous periods "Vakcine iz prethodnog perioda" and vaccinations for the current age period "Vakcine planirane u ...periodu". 
  - If user checks vaccinations here it should be reflected in Health checkups functionality and vice versa. The same screens for data entry (Redovni and Vanredni lekarski pregled) are used in both functionalities.
  - If user checks previous vaccinations in this screen for this age period it should be reflected within this age period on the main Vaccination screen, not at the previous one. The reason for that is that date of the received vaccination will be aligned to current age period, not to the previous one.
