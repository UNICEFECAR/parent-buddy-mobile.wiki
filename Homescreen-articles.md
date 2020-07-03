## Birthdate is not entered

- [Mockup](https://invis.io/GBUJ3D6CV3E#/390238732_Home_Stranica_-_Prvi_Bebini_Podaci)
- Popular articles title is hard coded
- Shows 6 main categories (from main menu)
    - Categories are shown in this order: Play & learning, responsive parenting, health & wellbeing, nutrition & breastfeeding, safety & protection, parenting corner
- Shows 5 articles per category
- Articles are randomly chosen each time user opens the app
- Click on "All articles" open show articles screen
    - It shows all articles according to the child age tag

## Birthdate is entered

- [Mockup](https://invis.io/GBUJ3D6CV3E#/390238736_Home_Stranica_-_Nakon_Prvih_Podataka_-_Default)
- "Danas izdvajamo" title is hard coded
- Shows 6 main categories (from main menu)
    - Categories are shown in this order: Play & learning, responsive parenting, health & wellbeing, nutrition & breastfeeding, safety & protection, parenting corner
- Shows 5 articles per category
- Articles are randomly chosen for current child age
    - If there are no articles for current child age choose next child age
- Click on "All articles" open show articles screen
    - It shows all articles from that category
    - First will show articles with child age tag of the current birthday
    - Then it will show all other articles from chosen category still sorted by age, ie. the further we go, the articles are for the elderly
   - The articles for the younger age are displayed at the end (wheel)


## Development period is in effect

- [Mockup](https://invis.io/GBUJ3D6CV3E#/390238737_Home_Stranica_-_Nakon_Prvih_Podataka_-_Razvojna_Prekretnica)
- This screen will have 2 sections of articles
    - Razvoj dece
    - Danas izdvajamo
        - Is described in previous section of this document
- Razvoj dece
    - Whole this section will be visible only when child is 10 days before development period, and 10 days after he reaches the period
    - Featured article is same as one in [child development functionality](https://github.com/byteout/halo-beba/wiki/Development#main-development-screen-no-birthday-is-entered).The same as in child development category it should be aligned with child age and child gender.
        - That article is referenced there with "It opens a hard coded article id"
    - Bellow the featured article there is a list of 5 articles
        - Those are random articles for current child age and within "development" category
    - Shows articles for each of the 3 remaining categories from development diary (Growth, Vaccination, Health checkups)
        - Articles are randomly chosen for current child age
            - If there are no articles for current child age choose next child age
        - Click on "All articles" open show articles screen
            - It shows all articles from that category
            - First will show articles with child age tag of the current birthday
            - Then it will show all other articles from chosen category, still sorted by age, ie. the further we go, the articles are for the elderly
            - The articles for the younger age are displayed at the end (wheel)

# Article screen
[Mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239227)
- Content (title, category, cover picture, body text, embedded pictures and videos) and related articles are taken from CMS
- If related articles are not given through CMS, show random articles from the same category.

# Articles and FAQ search results
[Mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239058)
- Search in title, body text and tags 
- Results are sorted by age



