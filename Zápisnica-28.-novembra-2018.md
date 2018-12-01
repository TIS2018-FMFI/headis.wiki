# Zápisnica stretnutia tímu

**dátum:** 

28.novembra 2018

**čas:** 

15:30

**prítomní:**

Tomáš Velich, Balázs Horváth, Matej Rychtárik, Marián Bagyanszký

## Agenda

1. Úvod
1. Kontrolovanie minulotýždňových úloh
1. Konzultácia databázového modelu
1. Overenie požiadaviek servera
1. Záver

## Výsledky stretnutia

1. Úvod:
	Stretnutie prebehlo v akváriách.

2.Kontrola minulotýždňových úloh:
	Kontrolovani sme migrácie, čo sme urobili. Balázs mal na starosti tabuľky
	challenges, matches, dates, sets, points. Marián mal comments, seasons, available_dates.
	Matej mal create_users, posts, password_resets.
	Tie Issues boli zatvárané:
		
	
3. Konzultácia databázového modelu:
	Spolu sme ešte raz kontrolovali databázový model, ktorý mal na starosti Matej. 
	Konzultovali sme, že v ktorých tabuľkách potrebujeme dátumy. V niektorých 
	prípadoch sme zistili, že vygenerovať automaticky stĺpcov updated_at a
	created_at v laravelu je zbytočné, kvôli tomu sme namiesto nich pridali jediný
	stĺpec date.

	Po konzultovaní Matej upravil v migráciách dátumy podľa databázového modelu.

4. Overenie požiadaviek servera:
	Tomáš overil, že aké požiadavky musí spĺnať server pre aplikáciu.
	Zistil, že server musí mať nainštalovaný composer, MySQL verziu 5.7,
	a Php verziu 7.2.12. 

5. Záver
	Na záver sme si naplánovali stretnutia na sobotu o 17:30 a na budúci piatok o 12:30.

## Naplánované úlohy

Musíme vytvoriť issues na vygenerovanie testovacích dát pre tabuľky news,
points, seasons a available_dates.

Na budúce stretnutie opýtať profesora pána Petroviča, či škola nemá náhodou servera,
ktorá spĺňa naše požiadavky pre aplikáciu, alebo musíme to riešiť sami.

Do budúceho stretnutia ktorý je s profesorom pánom Petrovičom, štyria dokončíme prvú verziu návrha.