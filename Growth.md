## 🚨 Assets we need 🚨

- Introductory texts and logic when they are shown.
    - Hard coded, not in CMS, localized
- Texts that should be shown bellow weight/height chart, and logic how they should be shown
    - Hard coded, not in CMS, localized
- Texts that should be shown bellow height/age chart, and logic how they should be shown
    - Hard coded, not in CMS, localized
- Explanation how to link related articles from interpretation cards

## Resources

- [Mockups](https://invis.io/GBUJ3D6CV3E#/390239334_Navigacija_-_Rast_Bebe)
- [Feature file](https://github.com/byteout/halo-beba/blob/master/mobile/features/child-growth.feature)
- [Texts](https://github.com/byteout/halo-beba/tree/master/mobile/assets/growth)
- [Tekstovi Razvoj i Rast deteta](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit#gid=384322259)
- [Introductory texts](https://docs.google.com/spreadsheets/d/18Hhd6XCvu7_8TDp4zqyZbMQNE-JY3S8uPY-A-ULA6Zg/edit#gid=0)
- [Growth chart data](https://docs.google.com/spreadsheets/d/1y5BX-e_wi4--daURWwYFIBNsIqiDre9ZESgwpnlB-J0/edit#gid=0)
    - Grey / orange data is created from this data

## Home screen notifications

- User has already entered child gender/name during onboarding
- Until user enters baby birth data, [notify him to enter it](https://invis.io/GBUJ3D6CV3E#/390238732_Home_Stranica_-_Prvi_Bebini_Podaci) on the home screen

## [User has not entered any growth measurement](https://invis.io/GBUJ3D6CV3E#/420169349_Rast_Bebe_-_Pocetno_Stanje)

- [If date birth is NOT entered](https://invis.io/GBUJ3D6CV3E#/390238732_Home_Stranica_-_Prvi_Bebini_Podaci), show same notification as on home screen to enter it
- [If date birth is entered / no measurements](https://invis.io/GBUJ3D6CV3E#/420169349_Rast_Bebe_-_Pocetno_Stanje)
    - Card: Info about that period
    - Card: Enter measurements

## [When there is at least one measurement](https://invis.io/GBUJ3D6CV3E#/415705068_Rast_Bebe_-_Nakon_Druge_Godine)

- Card 1: Growth description for current period
    - Hard coded text is shown, localized (not from CMS)
- Card 2: Chart - Weight for height
    - Column P3 for lower line
    - Column P97 for upper line
- Card 3: Interpretation for current "Weight for height"
    - It will show one of X texts (hard coded not from CMS, localized)
    - "More about growth" link
        - Opens listing of articles from growth category
- Card 4: Chart - Height for age
- Card 5: Interpretation for current "Height for age"
- Card 6: Last measurement data
