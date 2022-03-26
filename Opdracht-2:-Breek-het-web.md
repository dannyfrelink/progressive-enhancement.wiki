Voor deze opdracht ga ik bekijken hoe je het web kan breken. Hiervoor bekijk ik voor 2 features wat voor impact het heeft als ik dit uitzet op de website. De 2 features die ik ga bekijken zijn: Cookies niet toestaan en localStorage doet het niet. 

## Cookies niet toestaan

### Wat gebeurt er als je cookies niet toestaat:
_"What happens if you don’t accept cookies? – The potential problem with refusing to accept cookies is that some website owners may not allow you to use their websites if you don’t accept their cookies. Another downside is that without acceptance, you may not receive the full user experience on certain websites. More on that, below."_ (Johansen, 2021)

Wanneer je ervoor kiest om cookies niet te accepteren, kan het zijn dat je toegang tot een website geweigerd wordt. Dit is allemaal sinds de introductie van GDPR (General Data Protection Regulation). Dat komt omdat sommige websites gewoon simpelweg niet meer werken zonder de toegang tot cookies. Voor de optimale ervaring op een website, wordt het dus aangeraden om cookies te accepteren, behalve als je bang bent voor eventuele schending van de privacy. (Gola, 2019)

### Hoe kan je cookies uitzetten:

_Chrome:_
1. On your computer, open Chrome.
2. At the top right, click More Moreand then Settings.
3. Under "Privacy and security," click Site settings.
4. Click Cookies.
5. From here, you can:
- Turn on cookies: Next to "Blocked," turn on the switch.
- Turn off cookies: Turn off Allow sites to save and read cookie data. (Google, z.d.)

### Breek Airbnb:

Ik besluit de stappen die ik hierboven heb beschreven, te doorlopen om zo mijn cookies uit te zetten. Vervolgens ga ik op airbnb.nl aan de gang met het testen van de functionaliteiten. Het geeft me met een popup onderin het scherm, als nog de optie om mijn cookies aan te zetten voor de website (zie afbeelding hieronder). Helaas kan ik er niet voor kiezen om deze popup te sluiten en zal ik dus de hele website met deze popup zitten.

![Home pagina (geen cookies)](https://github.com/dannyfrelink/browser-technologies-2122/blob/main/images/opdracht2-cookies-home.png)

Vervolgens ga ik verder met een aantal functionaliteiten op de website. Ik begin met het inloggen. Ik kan kiezen voor de opties om een derde partij te gebruiken voor het inloggen of door middel van mijn telefoonnummer. Wanneer ik voor een derde partij kies, wordt ik door gelinkt naar deze website. Helaas is het niet mogelijk om hierbij in te loggen, aangezien ik hiervoor cookies moet hebben ingesteld. Ook hierbij is weer een popup die je niet weg kan klikken en het inloggen kan pas beginnen als cookies zijn geaccepteerd. Ik probeer de optie van het invullen van een telefoonnummer en kom hierbij terecht op een loading state, waar nooit een einde aan komt. Hierbij ontvang ik geen feedback dat de aanmelding niet doorgevoerd wordt vanwege cookies.

![Inlog pagina (geen cookies)](https://github.com/dannyfrelink/browser-technologies-2122/blob/main/images/opdracht2-cookies-inlog.png)

Tot slot de basis functionaliteiten van Airbnb, namelijk het zoeken van accommodaties. Deze feature op de website is nog steeds mogelijk zonder cookies. Je kan nog steeds zoeken op plaatsen waar je heen wilt, met hoeveel gasten en op welke data. Dit levert verder allemaal geen problemen op. De problemen beginnen bij het eventueel willen opslaan van een accommodatie. Of zelfs nog een stapje verder, namelijk het willen reserveren van een accommodatie. Wanneer je een accommodatie wilt opslaan, wordt je doorverwezen naar het inlogscherm. Hierbij zijn uiteraard opnieuw de bovengenoemde problemen van toepassing.

![Zoeken pagina (geen cookies)](https://github.com/dannyfrelink/browser-technologies-2122/blob/main/images/opdracht2-cookies-zoeken.png)

Voor het reserveren van een accommodatie wordt je gelinkt naar de reservering pagina. Echter wordt deze niet geladen en kan je eindeloos een wit scherm bekijken. Wederom wordt hierbij geen feedback gegeven dat dit probleem komt door de cookies. De enige mogelijkheid om verder te zoeken op de website is door op het 'vorige' pijltje van de browser te klikken.

![Reserveren pagina (geen cookies)](https://github.com/dannyfrelink/browser-technologies-2122/blob/main/images/opdracht2-cookies-reserveren.png)

## LocalStorage doet het niet

### Wat is localStorage:

LocalStorage is een manier om data op te slaan in je browser. Het is vrijwel gelijk aan sessionStorage, maar met een klein verschil. Het verschil is dat de data uit sessionStorage geleegd wordt wanneer de pagina herladen wordt. LocalStorage daarentegen blijft opgeslagen als de pagina wordt gesloten en later herladen wordt (uiteraard niet in incognito vensters). (Mdn, z.d.)

### Hoe zet je localStorage uit:

Om de webStorage in een browser uit te schakelen, moet je gebruik maken van het blokkeren van cookies. Dit betekent dat door dit te testen, je dezelfde resultaten zal krijgen als bij het uitzetten van cookies. Ik heb gekeken of er verschil zat tussen verschillende browsers, zodat ik eventueel het zou kunnen testen op een andere browser. Veel van de browser lost het op deze manier op, maar Firefox is hierop een uitzondering. Ik besluit dus om Firefox te gebruiken voor het testen van de website. 

_To enable/disable Web Storage in Firefox:_
Type about:config in the address bar to view advanced settings (you may need to click an "Accept the Risk and Continue" button in order to view settings). Search for "dom.storage.enabled", and double-click on the entry (or use the adjacent toggle button) to toggle its enabled/disabled state. (Midas, 2022)

Na veel proberen, lukt het mij niet om de website goed te testen zonder localStorage. Ik probeerde mijzelf aan te melden (terwijl ik bovenstaande stappen had gebruikt voor het uitschakelen van localStorage), maar dat ging niet helemaal als gepland. Aangezien ik meerdere keren de melding krijg om cookies toe te staan, en ik dit moest doen om verder te kunnen testen, is denk ik de localStorage weer aangezet. Ik log in op Airbnb en dit deed het allemaal. Echter, wanneer ik de website refresh, zou mijn inlog (lijkt mij) weer teniet worden gedaan en zou ik dus weer uitgelogd moeten zijn. Dit gebeurd helaas niet en het blijkt dus dat mijn inlog tóch ergens opgeslagen is in de browser. Ik beslit dus het verder testen hierbij te stoppen.

## Fixen

Ik moet zeggen dat de problemen die veroorzaakt worden door het uitzetten van cookies & localStorage vooral plaats vinden bij het inloggen. Ik denk dat het inloggen zonder localStorage geen probleem zou moeten zijn, maar dit heb ik niet optimaal kunnen testen. Voor het inloggen zonder cookies waren wel meerdere problemen. Het is wel mogelijk om een login te maken zonder cookies, door bijvoorbeeld een session login met PHP te maken:

_"Otherwise, you can set your session.use_only_cookies to "0" to force the appendage of a session ID to URLs within your php. This approach, however, has several draw backs. Mainly that of keeping the state within the URL, as opposed to the Cookie header. If a user were to copy and paste the URL of the page they were on, and someone else were to click on it, they would both be using the same session."_ (Azabani, 2010)

```php
<?php
     ini_set("session.use_cookies", 0);
     ini_set("session.use_only_cookies", 0);
     ini_set("session.use_trans_sid", 1);
     ini_set("session.cache_limiter", "");
     session_start();
```

Naast deze oplossing, zou localStorage ook een eventuele oplossing zijn. Daarnaast zou je ook nog server side een inlog systeem kunnen maken om zonder cookies een inlog systeem te genereren. (Greenwood, z.d.) Hierdoor zouden de inlog problemen die nu aanwezig zijn, opgelost kunnen worden.

## Bronnen

https://www.airbnb.nl/

Johansen, A. G. (2021, 1 mei). Should you accept cookies? 5 times you definitely shouldn't. Norton. Geraadpleegd op 24 maart 2022, van https://us.norton.com/internetsecurity-privacy-should-i-accept-cookies.html#:%7E:text=What%20happens%20if%20you%20don,user%20experience%20on%20certain%20websites.

Gola, M. (2019, 3 december). What happens if we don’t allow ‘cookies’? Curvearro. Geraadpleegd op 24 maart 2022, van https://www.curvearro.com/blog/2019/12/03/what-happens-if-we-dont-allow-cookies/

Google. (z.d.). Turn cookies on or off - Computer - Google Account Help. Geraadpleegd op 24 maart 2022, van https://support.google.com/accounts/answer/61416?hl=en&co=GENIE.Platform%3DDesktop

MDN. (2022, 18 februari). Window.localStorage - Web APIs | MDN. Geraadpleegd op 24 maart 2022, van https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage

MIDAS. (2021, 26 december). How to enable, disable, or clear your browser’s “Web Storage” cache. Geraadpleegd op 24 maart 2022, van https://mid.as/kb/00103/enable-disable-or-clear-web-storage-cache#:%7E:text=To%20enable%2Fdisable%20Web%20Storage%20in%20Chrome%3A,both%20Web%20Storage%20and%20cookies.

Azabani, D. (2010, 18 september). PHP session without cookies. Stack Overflow. Geraadpleegd op 24 maart 2022, van https://stackoverflow.com/questions/3740845/php-session-without-cookies

Greenwood, S. (z.d.). Is there a way to keep a login session without using any cookies? Quora. Geraadpleegd op 24 maart 2022, van https://www.quora.com/Is-there-a-way-to-keep-a-login-session-without-using-any-cookies