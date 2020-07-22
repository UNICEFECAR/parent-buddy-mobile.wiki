[Mockup ](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239765)

## Notifications1
* If user chooses to receive all homemessages "Želim da dobijam obaveštenja putem aplikacije", 
he receives:
   - all messages described in DataRecords1, DataRecords2, DataRecords3 
   - getDailyMessage: [Daily homescreen messages](https://github.com/byteout/halo-beba/wiki/Daily-homescreen-messages) 
   - getEnterBirthdayMessages: [Homescreen Enter Birthday messages](https://github.com/byteout/halo-beba/wiki/HomeMessages-to-show-%22Enter-birthday%22-message) 
* User will not receive messages described in DataRecords1, DataRecords2, DataRecords3 if he switches off "Želim da dobijam obaveštenja putem aplikacije"
* User has no ability to switch off getDailyMessage and getEnterBirthdayMessages
* "Želim da dobijam obaveštenja putem e-maila" is not available for now due to absence of email verification
* Ignore current text on mockup "Obaveštenja se objavljuju jednom nedeljno. Podsetnici o pregledima objavljuju se..." 
    - Instead use this text in Serbian: Obaveštenja se objavljuju različitom učestalošću, dnevno, nedeljno ili mesečno, i sastavni su deo funkcionalnosti aplikacije. Možete da odlučite da sakrijte obaveštenja na početnom ekranu. Takođe možete u potpunosti da onemogućite ovu funkciju u bilo kom trenutku u podešavanjima aplikacije, što će ograničiti punu upotrebu svih funkcionalnosti u aplikaciji. 
    - Instead use this text in English: Notifications are published with different frequency, from daily to monthly and are integral part of the app functionality. You can decide to hide notifications on your home screen. You can also fully disable this function at any point in the app settings what will result in limited app functionality.

## DataRecords1
* If user chooses to receive notifications "Želim da pratim rast i da me aplikacija podseća da unosim mere deteta" he receives these notifications:
   - getGrowthMessages: [Homescreen measurement messages (Growth)](https://github.com/byteout/halo-beba/wiki/Homescreen-measurement-messages-(Growth))

## DataRecords2
* If user chooses to receive notifications "Želim da beležim razvojne događaje i da me aplikacija podseća da unosim podatke" he receives these notifications:
   - getUpcommingDevelopmentPeriodMessage:[Homemessage about upcoming development period](https://github.com/byteout/halo-beba/wiki/Home-message-about-upcoming-development-period) 
   - getOngoingDevelopmentPeriodMessage:[Homescreen development messages (Development)](https://github.com/byteout/halo-beba/wiki/Homescreen-development-messages-(Development))
   - encourageChildDevelopmentMessage: [Homescreen development messages (Development)](https://github.com/byteout/halo-beba/wiki/Homescreen-development-messages-(Development))
   - updateMilestonesMessage:[Homescreen development messages (Development)](https://github.com/byteout/halo-beba/wiki/Homescreen-development-messages-(Development))

## DataRecords3 
* If user chooses to receive notifications "Želim da evedentiram posete doktoru i da me aplikacija podseća da unosim podatke" he receives these notifications (are not developed at the moment):
  - [Homescreen health checkup messages](https://github.com/byteout/halo-beba/wiki/Homescreen-health-checkup-messages) 
  - [Homescreen vaccination messages](https://github.com/byteout/halo-beba/wiki/Homescreen-vaccination-messages)
