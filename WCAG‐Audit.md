## Lighthouse Accessibility Test
> Hiermee heb ik de toegankelijkheid van de website getest:

<img width="1919" height="800" alt="image" src="https://github.com/user-attachments/assets/adfbcc1d-f4f9-405c-8ee9-7e6f8aaf9e61" />

### Problemen die eruit kwamen:
* Laag contrast gebruikt bij h2-teksten waardoor ze moeilijk leesbaar zijn voor veel gebruikers.
* Button heeft geen tekst, sommige gebruikers zijn afhankelijk van teksten op een page (voor de screen readers).

### Goede uitkomsten:
<img width="711" height="666" alt="image" src="https://github.com/user-attachments/assets/2c43cb47-1d41-48b7-b741-7e2f242d0ba0" />
* Overige elementen scoren goed op toegankelijkheid.

## Oplossen in code voor de problemen:
*  Je zou in css de kleur van h2 tekst kunnen veranderen in bijvoorbeeld wit of een andere kleur die wel duidelijk leesbaar (met voldoende contrast) is op een donkerblauw achtergrond.
## Handmatige test 
> ## Keyboard Navigatie Test
* Ik heb getest of de website goed navigeer baar is met het toetsenbord.
* - Als je op tab drukt kan je gelijk alle links skippen.
* - Als je op tab drukt kan je naar alle belangrijke stukken van de page.
*De website is goed te gebruiken met alleen het toetsenbord. Alle belangrijke elementen zijn bereikbaar en zichtbaar in focus.
> ## Screenreader Test
* - Ik heb met de ingebouwde Windows-screenreader (Ctrl + Win + Enter) getest of de website goed werkt voor gebruikers met een screenreader.
* - De screenreader leest koppen en tekst goed voor.
* - Buttons zonder tekst worden niet herkend.
* - De structuur van de website wordt goed weergegeven.
* - Als ik de kleuren contrast test merk ik dat dit niet voor alle gebruikers leesbaar zal zijn en dat de screenreader de buttons zonder tekst niet leest.
> ## Interactieve Elements Test
* -Alle knoppen zijn zichtbaar en klikbaar
* -Sommige knoppen missen een label of tekst, waardoor ze niet worden voorgelezen door screenreaders.
> ## Headings & Landmarks Test
* Ik heb de headingsmap gebruikt: 
<img width="1516" height="807" alt="image" src="https://github.com/user-attachments/assets/eb02698f-6993-4adb-90b3-6303817b0fb5" />
* -De website heeft één duidelijke h1, gevolgd door logische h2.
* -header, main en footer zijn aanwezig.
* -Het nav-element voor de navigatie ontbreekt, dit kan verbeterd kan worden voor screenreader gebruikers.

