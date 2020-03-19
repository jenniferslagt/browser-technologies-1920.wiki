# OBA APP testen op verschillende browsers / devices
Tijdens het eerste project hebben we in een korte tijd een app gemaakt voor de OBA. Ik heb hierbij natuurlijk geen rekening gehouden met verschillende browsers. Echter heb ik mijn applicatie in een zo ver mogelijke mate responsive proberen te maken. 

Of deze app geschikt is voor verschillende browsers en devices, hebben we getest met 3 verschillende devices en 3 verschillende browsers! Via whichbrowser.net hebben we kunnen achterhalen op welke browsers er gesurfd wordt.

Bekijk hier mijn OBA APP:
https://jenniferslagt.github.io/project-1-1920/index.html


## Testen op 3 verschillende devices (en browsers)
### 1. Android tablet 
Gebruikte browser: Chrome 80 (on a HTC Nexus 0 running Android)
<br>

Het viel me op dat mijn app niet helemaal responsive is op deze tablet. Op de eerste pagina (na de loading state) wordt mijn achtergrond niet geschaald aan de schermgrootte. Dit komt omdat ik mijn background-image niet responsive heb gemaakt. 
Voorderest werkte mijn app optimaal! De pagina's waren allemaal responsive.

De home page en de resultaten pagina: 
![Schermafbeelding 2020-03-12 om 14 27 57](https://user-images.githubusercontent.com/45489420/76526383-ba6add80-646d-11ea-8819-e9e3738b8cf0.png)

Mogelijke oplossing:
Als oplossing zou ik eventueel de guide op de website "say no to image flow" kunnen gebruiken. Ook kan ik de width en de height beter aanpassen zodat die meeschalen met de schermgrootte van een device.

### 2. Nokia Lumia 620
Gebruiker browser: Mobile Internet Explorer 11.0 
<br>

JavaScript wordt bij deze Nokia niet ingeladen. Dit heeft veel gevolgen voor mijn OBA app:
* Mijn app is een single page die bestaat uit sections. Welke section er wordt weergegeven, is afhankelijk van de route. De route heb ik geschreven in JavaScript, waardoor er niet van sections geswitched kan worden.
* Daarnaast kan ik data ophalen met behulp van de OBA API. Dit zal niet werken omdat het in JavaScript geschreven is.
* Ook heb ik een bij een paar elementen interactie toegevoegd met behulp van JavaScript. Deze doen het ook niet meer.

Daarnaast werkt de loading state ook niet helemaal optimaal. De kaarten worden niet op de goede plek weergegeven.

De loading state en de resultaten pagina:
![Schermafbeelding 2020-03-12 om 14 59 32](https://user-images.githubusercontent.com/45489420/76529141-28b19f00-6472-11ea-9e02-af33ffa53921.png)

Mogelijke oplossing: 
Een mogelijke oplossing zou zijn dat ik alles in HTML en CSS moet gaan coderen. Interactie kan je namelijk ook toevoegen met CSS. Het is echter niet mogelijk om data via de API op te halen zonder JavaScript.


### 3. iPod touch
Gebruikte browser: Safari / 8536.25
<br>
Er wordt niks geladen als ik de applicatie open. Je komt direct op een wit scherm waarbij CSS deels is weggevallen. JavaScript doet het daarnaast ook niet. Er is geen interactie mogelijk.

De home page: <br>
![Schermafbeelding 2020-03-12 om 14 59 39](https://user-images.githubusercontent.com/45489420/76529149-2b13f900-6472-11ea-9281-58445b20357a.png)

Mogelijke oplossing:
Een mogelijke oplossing is om de applicatie grotendeels te maken in semantische HTML. Echter wordt de website dan wel heel saai.

## Testen op 3 verschillende browsers
Ik heb mijn applicatie getest op drie verschillende browsers:
1. Google Chrome
2. Firefox
3. Opera

In principe werkt de app op alle browsers. Echter zie ik wel een klein verschil bij Firefox, vergeleken met de anderen.
Aan de linkerkant zie je Google Chrome, daarna Firefox en tenslotte Opera:
![Schermafbeelding 2020-03-12 om 17 42 20](https://user-images.githubusercontent.com/45489420/76544807-ee9fc780-6488-11ea-9a24-edef15268f7d.png)
Zoals je ziet, ziet de button met de pijl en het knopje aan de bovenkant er anders uit. Ik denk dat dit komt doordat het symbool (of het font ervan) niet wordt ondersteund door FireFox. <br>
![Schermafbeelding 2020-03-12 om 22 42 36](https://user-images.githubusercontent.com/45489420/76569216-db095680-64b2-11ea-868e-32bbf1d9dd72.png)<br>
Mogelijke oplossing:
Ik denk dat de oplossing bij Firefox in een klein detail ligt. Zo zou ik voor dit symbool een png- of svg (met of zonder code) bestand kunnen inladen. Daarnaast bestaan er ook HTML entities, dit zijn bepaalde codes die een symbool vormen. Kortom: het is altijd handig om te checken of iets wel of niet wordt ondersteund door een browser. Zo zou ik bijvoorbeeld https://caniuse.com/ kunnen gebruiken.

## Testen op de screenreader
Om de "screenreader" te activeren op mijn Macbook, ben ik erachter gekomen dat er een VoiceOver is. Deze is de vinden via het apple panel op systeemvoorkeuren > toegangelijkheid > VoiceOver. Vervolgens kan je het activeren. (Daarnaast is er ook een shortcut voor). Daarnaast biedt Apple ook een training aan over hoe je met de VoiceOver te werk kan gaan.

<i>VoiceOver spreekt beschrijvingen uit van onderdelen op het scherm en kan worden gebruikt om de computer uitsluitend met het toetsenbord te bedienen.</i>

Ik heb de VoiceOver gebruikt op  mijn OBA APP. Het valt me op dat de VoiceOver begint bij de URL en dit ook duidelijk aangeeft met een zwarte border over het element. Met een monotone stem wordt er opgelezen wat er staat. Dit wordt ook weergegeven op het scherm binnen het zwarte kadertje. Je kan navigeren door je toetsenbord te gebruiken (en daarnaast ook je muis). Toen ik dit probeerde kwam ik er al snel achter dat ik perongeluk shortcuts activeerde waardoor ik op een "help menu" terecht kwam. 
<br>
Daarnaast kwam ik terecht op `input` elementen. Als de foucs hierop ligt, wordt de waarde van het attribuut `placeholder` opgelezen. Dit is dus erg belangrijk om te gebruiken. Daarnaast kan je op buttons "klikken" door op je control-option-spatie te drukken. Op deze manier kwam ik op mijn resultatenscherm. `img` elementen worden niet "opgelezen", aangezien ik daar geen `alt` attributen heb toegevoegd. Ook worden pop-us (met een `alert`) duidelijk voorgelezen.
<br>
Daarnaast kan je naar de detailpagina navigeren waarbij een artikel wordt weergegeven die uit tekst bestaat. Deze tekst kan geselecteerd worden, waardoor de screenreader dit gaat oplezen.
<br>
Een paar screenshots die weergeven wat er exact gebeurt:
![Schermafbeelding 2020-03-13 om 11 31 38](https://user-images.githubusercontent.com/45489420/76613351-3e7c9e00-651e-11ea-8ea1-e9357384ef32.png)

Kortom het is belangrijk om attributen te gebruiken bij je HTML elementen die niet direct voorzich kunnen spreken (bijvoorbeeld een afbeelding voor slechtziende mensen). Deze worden namelijk opgelezen door de screenreader en kan meer duidelijkheid bieden aan de gebruiker.

