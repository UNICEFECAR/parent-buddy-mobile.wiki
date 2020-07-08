## Resources

- Growth mockup screens start from [here](https://invis.io/GBUJ3D6CV3E#/390239334_Navigacija_-_Rast_Bebe)
- [Introductory texts](https://docs.google.com/spreadsheets/d/18Hhd6XCvu7_8TDp4zqyZbMQNE-JY3S8uPY-A-ULA6Zg/edit#gid=0)
- [Interpretation texts](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit#gid=1372613002)
- [Growth chart data](https://docs.google.com/spreadsheets/d/1y5BX-e_wi4--daURWwYFIBNsIqiDre9ZESgwpnlB-J0/edit#gid=0)
    - Grey / orange data is created from this data

## Home screen messages (CONFIRMED)

- User has already entered child gender/name during onboarding
- Until user enters baby birth data, [notify him to enter it](https://invis.io/GBUJ3D6CV3E#/390238732_Home_Stranica_-_Prvi_Bebini_Podaci) on the home screen
-  When child's measurements are not updated ([mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390238739)), show "Podaci o merama deteta nisu ažurni" and button "Ažurirajte podatke o merama deteta" during a child's age shown in column F in [this document (sheet Notifikacije za rast)](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit#gid=404259616)
   - Button "Ažurirajte podatke o merama deteta" leads to the [main Growth screen](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/420169349)
- When child's measurements are updated ([mockup] (https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390238738)) and we know that they are updated if user entered measurement data during period indicated in column C, show "Podaci o merama deteta su ažurni" during a child's age shown in column B in [this document(sheet Notifikacije za rast)](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit#gid=404259616)
   - Show one of the messages from column E according to results of growth chart as reflected in column D during a child's age shown in column B


## Main growth screen: If user has not entered any growth measurements

- If date birth is NOT entered, show same notification as on [home screen](https://invis.io/GBUJ3D6CV3E#/390238732_Home_Stranica_-_Prvi_Bebini_Podaci) to enter it
- If date birth is entered and no measurements given it looks like [this](https://invis.io/GBUJ3D6CV3E#/420169349_Rast_Bebe_-_Pocetno_Stanje)
    - Card: Info about that period
    - Card: Enter measurements

## Main growth screen: When there is at least one measurement

- Looks like [this](https://invis.io/GBUJ3D6CV3E#/415705068_Rast_Bebe_-_Nakon_Druge_Godine) mockup
- Card 1: Growth description for current period
    - Texts are taken from [here](https://docs.google.com/spreadsheets/d/18Hhd6XCvu7_8TDp4zqyZbMQNE-JY3S8uPY-A-ULA6Zg/edit#gid=0)
    - Texts are hard coded and localized
    - Which text is shown depends only on baby birth date **(ON THE AGE IN DAYS, SAME TEXT CAN APPEAR EVEN IF NEW DATA ARE ENTERED IF MEASUREMENT HAPPENS BETWEEN GIVEN DAYS. @Aleksandra Jovic PLEASE ONCE AGAIN CHECK WITH AMIR IF GREY AREA IS BETWEEN SD4NEG AND SD4POS AND IF ORANGE IS BETWEEN SD3 AND SD4. IF YOU ARE SURE PLEASE JUST CONFIRM THAT IT IS IT).**
- Card 2: Chart - Weight for height
    - Chart data is taken from [here](https://docs.google.com/spreadsheets/d/1y5BX-e_wi4--daURWwYFIBNsIqiDre9ZESgwpnlB-J0/edit#gid=0)
    - Data is different for child gender and age
    - Grey are is created from lower line (SD4neg) and upper line (SD4)
    - Full screen chart has orange areas. Lower line (SD4neg-SD3neg), Upper line (SD3-SD4)
- Card 3: Interpretation for current "Weight for height"
    - Texts are taken from [here](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit#gid=1372613002)
        - Column A contains data range for which message is shown
            - For first chart use rows starting with "Vrednost težine za dužinu/visinu deteta"
        - Column D contains text to show
        - Column E contains child age that should be taken into account
        - Column C contains linked article ID
        - All other columns are irrelevant for mobile app
    - Texts are hard coded and localized (should not be entered in CMS)
    - "Vise o rastu deteta" open article screen
        - ID of article is hard coded. Its taken from column D
- Card 4: Chart - Height for age
    - Chart data is taken from [here](https://docs.google.com/spreadsheets/d/1y5BX-e_wi4--daURWwYFIBNsIqiDre9ZESgwpnlB-J0/edit#gid=186025346)
    - Data is different for child gender and age
    - Interpretation of columns is similar as for first chart
- Card 5: Interpretation text for current "Height for age"
    - Texts are taken from [here](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit#gid=1372613002)
        - For second chart use rows starting with "Vrednost dužine/visine deteta"
    - Texts are hard coded and localized
    - "Vise o rastu deteta" open article screen
        - ID of article is hard coded
- Card 6: Last measurement data

**## Besides all measurements entered in this functionality, all measurements entered at Health Check-up functionality should be also reflected in Growth functionality (both in charts and interpretation texts) and not vice versa (Data entered in Growth functionality is NOT reflected in Health Check-ups).**
** - Measurements which are transferred from Health Check-up can not be edited in Growth. User can enter measurements in Growth for another day but not for the day he entered measurement in Health Check-up. **

## All measurements screen

- Looks like [this](https://invis.io/GBUJ3D6CV3E#/390239339_Sve_Mere) mockup
**- All measurements entered at Health Check-up functionality should be reflected at this screen**

## Enter measurement screen

- Looks like [this](https://invis.io/GBUJ3D6CV3E#/415705070_Novo_Merenje_-_Kod_Kuc-e) mockup
- Fields related to vaccination will not be created at this point because we dont have vaccination finished - **It was decided not have vaccination at this feature at all on the meeting 23.06.2020 as it is shown in mock-up**

## Full screen chart screen

- Looks like [this](https://invis.io/GBUJ3D6CV3E#/415733042_Rast_Bebe_-_Maximized_Chart) mockup


 