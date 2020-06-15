## Resources

- Growth mockup screens start from [here](https://invis.io/GBUJ3D6CV3E#/390239334_Navigacija_-_Rast_Bebe)
- [Introductory texts](https://docs.google.com/spreadsheets/d/18Hhd6XCvu7_8TDp4zqyZbMQNE-JY3S8uPY-A-ULA6Zg/edit#gid=0)
- [Interpretation texts](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit#gid=1372613002)
- [Growth chart data](https://docs.google.com/spreadsheets/d/1y5BX-e_wi4--daURWwYFIBNsIqiDre9ZESgwpnlB-J0/edit#gid=0)
    - Grey / orange data is created from this data
- [Feature file](https://github.com/byteout/halo-beba/blob/master/mobile/features/child-growth.feature)

## Home screen notifications

- User has already entered child gender/name during onboarding
- Until user enters baby birth data, [notify him to enter it](https://invis.io/GBUJ3D6CV3E#/390238732_Home_Stranica_-_Prvi_Bebini_Podaci) on the home screen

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
    - Which text is shown depends only on baby birth date
- Card 2: Chart - Weight for height
    - Chart data is taken from [here](https://docs.google.com/spreadsheets/d/1y5BX-e_wi4--daURWwYFIBNsIqiDre9ZESgwpnlB-J0/edit#gid=0)
    - Data is different for child gender and age
    - Grey are is created from lower line (SD4neg) and upper line (SD4)
    - Full screen chart has orange areas. Lower line (SD4neg-SD3neg), Upper line (SD3-SD4)
    - Chart given [here](https://docs.google.com/spreadsheets/d/1y5BX-e_wi4--daURWwYFIBNsIqiDre9ZESgwpnlB-J0/edit#gid=1960408362) is not what we discussed. We said there is one area, not two, need clarifications 🚨🚨🚨
- Card 3: Interpretation for current "Weight for height"
    - Texts are taken from [here](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit#gid=1372613002)
        - Data is not given in the format thats used in mobile app, need clarifications 🚨🚨🚨
        - Column A contains data range for which message is shown. How can this be used on both charts? 🚨🚨🚨
        - Column E contains text to show
        - Column F contains child age that should be taken into account
        - Column D contains linked article ID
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
        - Data is not given in the format thats used in mobile app, need clarifications 🚨🚨🚨
    - Texts are hard coded and localized
    - "Vise o rastu deteta" open article screen
        - ID of article is hard coded
- Card 6: Last measurement data
