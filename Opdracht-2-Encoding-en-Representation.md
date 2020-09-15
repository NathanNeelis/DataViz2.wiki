## Stap 1. Analyseren en Classificeren van de verzameling
#### Kenmerken:  
* Locatie
* Materiaal
* Kleur
* Houdbaarheid
* Dop/deksel
* Zoet/hartig
* Smaak
* Geur
* Zuivel
* Vet per 100g / 100 ml
* calorieën per 100g / 100ml
* Aangebroken
* Handbereik / snel vindbaar
* Vaste plaats
* Toegevoegde suikers
* Substantie
* Vorm
* Inhoud g / ml

![IMG_2589](https://user-images.githubusercontent.com/55492381/92521247-3081ae80-f21d-11ea-9627-e59d49348366.JPG)  
Deze foto geeft een weergave van de locatie van de producten in de koelkast.  
Van Bovenste plank naar groentela en aan de zijkant de producten in de deur.  

## Stap 2. Abstraheren
Een abstracte grafische weergaven van het kenmerk _locatie_.  

#### Schetsen
![Single_Locatie_Sketches](https://user-images.githubusercontent.com/55492381/92629411-911cf400-f2ce-11ea-8419-edb686678aa9.jpg)

####  Uitwerking Versie 1
In deze schets is te zien op welke locatie in de koelkast hoeveel items liggen.
![Single_Locatie_Def](https://user-images.githubusercontent.com/55492381/92629492-aa25a500-f2ce-11ea-882b-5612c95b4f6e.jpg)

####  Uitwerking Versie 2
In deze schets is te zien op welke locatie in de koelkast hoeveel items liggen.  Mijn feedback was om de grootte van de plank te weergeven naar hoeveel producten er liggen en de producten uit te tekenen in plaats van een cijfer neer te zetten.  

![Single_Locatie_Def_versie2](https://user-images.githubusercontent.com/55492381/93216453-09206980-f768-11ea-9250-d6ea309a36a7.jpg)  

## Stap 3. Toekennen van meerdere 'attributes' en ordenen
Dit is een grafische weergaven van de volgende attributen:  
* Locatie
* Verpakkingsmateriaal
* Zoet/hartig
* Aangebroken  

De ruwe data is [hier te downloaden.](https://github.com/NathanNeelis/DataViz2/blob/master/Koelkast-data-1(v2).csv)

#### Schetsen en aantekeningen voor de eindschets
![Locatie_sketches](https://user-images.githubusercontent.com/55492381/92629567-c9bccd80-f2ce-11ea-91fd-c08745c372c2.jpg)

#### Uitwerking Versie 1
Op deze schets is af te lezen op welke locatie hoeveel producten van welk materiaal liggen en of deze zoet of hartig zijn.  
Een circle betekent dat het verpakkingsmateriaal van plastic is.  
Een driehoek betekent dat het verpakkingsmateriaal van papier is.  
En een vierkant betekent dat het verpakkingsmateriaal van glas is.  
Als een product hartig is dan is deze oranje, als het zoet is dan roze en als het neutraal is heeft de vorm een blauwe kleur.  
Als de vorm een dikke omlijning heeft dan is het product nog nieuw en niet aangebroken. De rest van de producten zijn al open gemaakt.  
![Locatie_def](https://user-images.githubusercontent.com/55492381/92629619-df31f780-f2ce-11ea-890b-c0604e5f81c4.jpg)

#### Uitwerking Versie 2
Mijn feedback was dat locatie geen kenmerk is. Dus in plaats van locatie heb ik nu gekozen voor inhoud.  
Voor de inhoud heb ik locatie gebruikt, materiaal - vorm, smaak - kleur, en voor een nieuw product is er een pattern in gezet.  

![Locatie_def_Versie2](https://user-images.githubusercontent.com/55492381/93216723-5d2b4e00-f768-11ea-875d-3345a709f631.jpg)  

## Stap 4.1: herhaal
Dit is een grafische weergaven van de volgende attributen:  
* Houdbaarheid
* Kleur
* Inhoud
* Dop/deksel  

De ruwe data is [hier te downloaden.](https://github.com/NathanNeelis/DataViz2/blob/master/Koelkast-data-2.csv)  

#### Schetsen en aantekeningen voor de eindschets
![Houdbaarheid_Sketch](https://user-images.githubusercontent.com/55492381/92629688-fb359900-f2ce-11ea-91e2-41084926465c.jpg)

#### Uitwerking versie 1
In deze is af te lezen hoeveel producten in welk jaar over datum gaan.  
Aan de kleur van de circles is te zien welke kleur het product heeft.  
Aan de grootte is af te lezen hoeveel inhoud het product heeft volgens de verpakking.  
En tot slot heeft de circle een omlijning als deze een dop of een deksel op het product heeft.  
![Houdbaarheid_def](https://user-images.githubusercontent.com/55492381/92629703-fe308980-f2ce-11ea-802b-3f94d0b98cf1.jpg)  

#### Uitwerking versie 2
Mijn feedback was dat ik twee keer de grootte gebruikte als attribuut. Dus in deze versie 2 heb ik de houdbaarheid op locatie gezet.  
![Houdbaarheid_def_versie2](https://user-images.githubusercontent.com/55492381/93216791-73d1a500-f768-11ea-9eae-7777e147b408.jpg)

## Stap 4.2: herhaal
Dit is een grafische weergaven van de volgende attributen:  
* Substantie
* Vet per 100g / 100ml
* calorieën per 100g / 100ml
* Zuivel  

De ruwe data is [hier te downloaden.](https://github.com/NathanNeelis/DataViz2/blob/master/Koelkast-data-3.csv)

#### Schetsen en aantekeningen voor de eindschets
![vet_sketches](https://user-images.githubusercontent.com/55492381/92630202-c4ac4e00-f2cf-11ea-892c-09f34eb5908f.jpg)

#### Uitwerking Versie 1
In deze schets is af te lezen welke substansie het product heeft;  
Rood voor een vaste substansie en blauw voor een vloeibare substansie.  
Het vet percentage lees je van links (0) naar rechts (100) en de grootte van de circle geeft aan hoeveel calorieën het product bevat per 100 g/ml.  
Als de circle is ingekleurd betekent dit dat het een zuivel product is.  
![Vet_def](https://user-images.githubusercontent.com/55492381/92629760-11dbf000-f2cf-11ea-9a0f-5dfad5567c44.jpg)  
Tijdens de feedback kwam naar voren dat deze visualisatie goed was.  