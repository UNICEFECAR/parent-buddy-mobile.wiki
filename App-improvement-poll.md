[Mockup](https://projects.invisionapp.com/share/GBUJ3D6CV3E#/screens/390239596_Unapre-enje_Aplikacije_-_1)

We haven't decided how to code it yet, but we have:

## Suggestion 1
* We hard code questions
* Questions are localized
* Unicef can not change questions from Drupal
* Answers are sent to Drupal
* Panta needs to create new content type for this and create API endpoint that can CREATE that content

## Suggestion 2
* We could use the same mechanism that we want to use for [Polls](https://github.com/byteout/halo-beba/wiki/Polls)
* Good thing about this approach is that Unicef will be able to change questions through Drupal
* Bad thing is that both Misha and Panta need to create more code and this solution would take more time
* Good thing is that then we would basically finish polls also
