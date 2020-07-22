## Baby's birth data
[Mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390238732)
* User has already entered child gender/name during onboarding
* Until user enters baby birth data, notify him to enter it on the home screen until he enters it.
   - Ignore text of the message on the mockup, use:
       - Unesite podatke o rođenju deteta da biste imali uvid u sadržaje i funkcionalnosti aplikacije prilagođene uzrastu.
       - Enter data on child birth to benefit from the age specific content and app functionalities.
    - Ignore name of the button on the mockup, use:
       - Dodajte podatke o rođenju deteta
       - Enter data on child birth
If user hasn’t entered baby birth data till 24th day from baby’s birth, show from 25th till 40th day:
   - ”Podaci o merama deteta nisu ažurirani" (ignore text on mockup) 
   - Button "Ažurirajte podatke o merama deteta”
* If user has entered baby birth data in the meanwhile (between 25 and 40 days) for the period 0-30 days (column B), change message ”Podaci o merama deteta nisu ažurirani” to ”Podaci o merama deteta su ažurirani” and don’t show button "Ažurirajte podatke o merama deteta”
* If user still hasn't entered measurements for the period 0-30 days on 41st day stop showing homemessage and show "Podaci o merenju nisu uneti" at main Health Checkup screen [main Health Checkup screen](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/417519069) in Redovan lekarski pregled card of this age period. 

## Baby's data when he/she is 1 month old 
* If user hasn’t entered measurements for the next age period (1 month:31-60 days) between 31 and 54 days, show from 55th day till 70th day: 
- ”Podaci o merama deteta nisu ažurirani" (ignore text on mockup) 
- Button "Ažurirajte podatke o merama deteta”
* If user has entered baby birth data in the meanwhile (between 31 and 54 days) for the period 31-60 days (column B), change message ”Podaci o merama deteta nisu ažurirani” to ”Podaci o merama deteta su ažurirani” and don’t show button "Ažurirajte podatke o merama deteta”
* If user still hasn't entered measurement data for the period 31-60 days on 55th day stop showing homemessage and show "Podaci o merenju nisu uneti" at main Health Checkup screen [main Health Checkup screen](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/417519069) in Redovan lekarski pregled card of this age period. 

## All age periods if user has entered measurements for the previous age period
[Mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390238738)
* Follow column B in [this document (sheet Notifikacije za rast)](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit?usp=sharing) to see what is the timeframe of each age period. If user measures child at other time not indicated in column B, do not show notification for this measurement.
* Follow column C for dates when ”Podaci o merama deteta su ažurirani” should be shown
* Follow column D to see if user has entered measurements for the previous age period on time or not 
* Show one of the messages from column F according to results of growth chart as reflected in column E. This message is shown at the same row with the message "Podaci o merama deteta su ažurirani". Do not show this message for the period of 6/7 years because data for the growth chart for this age period is not available.

## All age periods if user has NOT entered measurements for the previous age period
[Mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390238739)
* Follow column G in [this document (sheet Notifikacije za rast)](https://docs.google.com/spreadsheets/d/10s6Pz8SD1mGd0xY52ewa980c94g4UukWIy7lgJAonxI/edit?usp=sharing)
for dates when ”Podaci o merama deteta nisu ažurirani”  and button "Ažurirajte podatke o merama deteta” should be shown
* Follow column D to see if user has entered measurements for the previous age period on time or not 
* Button "Ažurirajte podatke o merama deteta” leads to the [main Growth screen](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/420169349)
* If user doesn't enter measurements on time stop showing homemessage and show "Podaci o merenju nisu uneti" at main Health Checkup screen in Redovan lekarski pregled card of this age period




