# Zápisnica stretnutia tímu

**dátum:** 

7.decembra 2018

**čas:** 

12:30

**prítomní:**

Tomáš Velich, Balázs Horváth, Matej Rychtárik, Marián Bagyanszký

## Agenda

1. Úvod
2. Rozdelenie úloh
3. Rozdelenie - Controller
4. Rozdelenie - View
5. Problém pri implementácie
6. Záver

## Výsledky stretnutia

1. Úvod:

Stretnutie prebehlo v akváriách.

2. Rozdelenie úloh

Rozdelili sme úlohy pre implementáciu. Snažili sme ich rozdeliť rovnomerne, aby každý z nás mal rovnaký kus kódu na
implementáciu.
	
3. Rozdelenie - Controller

Controlleri sme rozdelili podľa toho, aké sú súvislosti medzi nimi.

Tomáš má na starosti HomeController - [CONTROLLER - home](../issues/38) a AuthController - [CONTROLLER - authentification](../issues/39)

Matej urobí UserController - [CONTROLLER - user](../issues/47) a PyramidController - [CONTROLLER - pyramid](../issues/40)

Balázs má na starosti ChallengeController - [CONTROLLER - challenge](../issues/45), DateController - [CONTROLLER - date](../issues/46) a CommentController - [CONTROLLER - comment](../issues/47)

Marián dostal za úlohu SetController - [CONTROLLER - set](../issues/42) a MatchController - [CONTROLLER - match](../issues/43)

4. Rozdelenie - View

Viewi sme rozdelili podľa toho, ako súvisia s Controllermi, ktoré sme už medzi nami priradili.

Tomáš má na starosti Auth - [VIEW - authentification](../issues/31) a Home - [VIEW - home](../issues/30).

Matej dostal za úlohu User - [VIEW - user](../issues/33) a Pyramid - [VIEW - pyramid](../issues/32).

Marián má na starosti Match - [VIEW - match](../issues/36).

Balázs má na starosti Challenge - [VIEW - challenge](../issues/37).

5. Problém pri implementácie

Pri implementácii sme narazili na problém. Vo frameworku Laravel sa nedá urobiť z danej tabuľky dvojitú
 referenciu na tú istú tabuľku cez funkciu BelongsTo.
Našli sme riešenie a Tomáš bude implementovať pivot tabuľku medzi tabuľkami Challenges a Users.

6. Záver

Na záver sme naplánovali stretnutie na budúci týždeň.

## Naplánované úlohy

Dostali sme od Profesora Pána Petroviča spätnú väzu na návrh. Do budúceho stretnutia zapracujeme všetky nedostatky.

Začneme implementovať rozdelené časti.