Welcome to the Programmeringsprojekt-JS wiki!

Generel ide:
En forslags-quiz til bacheloruddannelser på CBS.

Outline:
1. Analyse:
* Set udefra
* Der skal være en log ind funktion/opret bruger
* Viden om-forside
* Tage en uddannelsesquiz
* Få info om bachelorprogrammerne
* slet konto/få info om bruger
* Forum-funktion for folk med samme resultat
* Slutresultat = 3. forslag til uddannelser baseret på quiz-svar.
* Chatbot, man kan kontakte for at få info om uddannelsesstedet og kontakt, etc.

2. Design:
 - Strukturmæssige behov:
   * UI med login, opret/slet bruger
   * Database med brugere
   * Liste over uddannelser, formuleret på en måde hvor vi kan matche dem til quiz-spørgsmål
   * Algoritme der matcher svar til uddannelser i procent
   * Quiz-funktion (multiple choice), der giver input til algoritmen
   * Chatbot, der kan outputte svar på simple, preprogrammerede spørgsmål (kontakt studievejledningen, etc.)
   


Klassediagram:
![](https://scontent-arn2-1.xx.fbcdn.net/v/t1.15752-9/71083781_1213513248821099_384524178583191552_n.png?_nc_cat=108&_nc_oc=AQl8wNVITeNtM82QOK6CprfBe8uC8S5dK9eCLTO9cGCh7TTrToY8lKLXWIKqAHRzAmc&_nc_ht=scontent-arn2-1.xx&oh=99289dd74282998251e3ad249fccfe37&oe=5E38A23E)