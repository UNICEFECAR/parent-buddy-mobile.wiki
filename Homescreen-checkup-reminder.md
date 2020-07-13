
## Plan visit to a doctor:

* Show “Planirajte posetu doktoru u ovom mesecu” and button “Dodajte podsetnik za pregled” during the period indicated in column I of [this file](https://docs.google.com/spreadsheets/d/1qVufJjKML2Pk64Fz2-nxXXCfW59xlth-i8Q4IpBRi7Y/edit?usp=sharing)  
* When user enters data in [Health Check-up reminder screen for Redovni pregled](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239453) for the current age period indicated in column A of [this file](https://docs.google.com/spreadsheets/d/1qVufJjKML2Pk64Fz2-nxXXCfW59xlth-i8Q4IpBRi7Y/edit?usp=sharing)  or enters data in [Redovni lekarski pregled](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239437) for the current age period indicated in column A of [this file](https://docs.google.com/spreadsheets/d/1qVufJjKML2Pk64Fz2-nxXXCfW59xlth-i8Q4IpBRi7Y/edit?usp=sharing), the home message disappears.

## Checkup reminder

* When user clicks on "Dodajte podsetnik za pregled" it leads him to the screen Podsetnik za redovni lekarski pregled ([mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239453)) 

* When user has entered the checkup data, this screen is shown: 
https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390238953
     - This screen notifies about date and time of the checkup/ If user wants to change it, he clicks on "Promenite datum i vreme pregleda" It leads him to checkup reminder screen: https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390238952

* Home message "U (dan pregleda)(datum pregleda)(vreme pregleda) imate zakazan pregled" ([mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390238953) is shown from the moment user has entered the data about the health checkup **till the day before** the health checkup. 

* Home message "U (dan pregleda)(datum pregleda)(vreme pregleda) imate zakazan pregled" is changed to "Sutra u (vreme pregleda) imate zakazan pregled" **a day before** checkup to the message "Sutra u (vreme pregleda) imate zakazan pregled" ([mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390238954)) 

* Home message "Sutra u (vreme pregleda) imate zakazan pregled" is changed to "Danas u (vreme pregleda) imate zakazan pregled" ([mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390238955)) **on the day** of checkup 

* If user wants to change date and time of the checkup, he clicks on "Promenite datum i vreme pregleda" It leads him to the specific checkup reminder screen

* If user set up a reminder for Vanredni lekarski pregled at the main screen of Health Checkups ([mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/417519069)) show this reminder as home message too.

* If there are more than one health checkup reminder first show home message for the earliest health checkup. When the day of this health checkup is over, show home message for the next health checkup. 

## Enter data after a health checkup 

* **On the day** and when date and time of checkup has passed the home message changes to "Danas ste imali zakazan pregled. Ukoliko ste bili na pregledu, upišite podatke"  https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390238956
    - Button "Upišite podatke sa pregleda" which leads to ....screen??
    - "Dodajte novi podsetnik ako je pregled pomeren" which leads to Checkup reminder screen: https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390238952

* **The next day** when date and time of checkup has passed the home message changes to "Juče ste imali zakazan pregled. Ukoliko ste bili na pregledu, upišite podatke"  https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390238957
    - Button "Upišite podatke sa pregleda" which leads to ....screen??
    - "Dodajte novi podsetnik ako je pregled pomeren" which leads to Checkup reminder screen: https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390238952

* Till when ??? the home message "Imali ste zakazan pregled u (dan pregleda)(datum pregleda). Ukoliko ste bili na pregledu, upišite podatke"  https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390238958
    - Button "Upišite podatke sa pregleda" which leads to ....screen??
    - "Dodajte novi podsetnik ako je pregled pomeren" which leads to Checkup reminder screen: https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390238952

* Which screens should show the message about vaccination which a child should receive? How do we know which vaccination? Does it depend on child birth date? When the home message starts and expires? The message is "U ovom vremenskom periodu dete dobija...vakcinu"