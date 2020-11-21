# Kiindulás

A program megvalósításához két fő részre kell a programot elkülöníteni, a szerver oldalra (backend), illetve a kliens oldalra (frontend).

A szerver megvalósítása egy Web API, azaz egy olyan alkalmazásprogramozási felület, mellyel a programozó számára olyan funkciókat biztosít, mellyel hozzáférhet az alkalmazáshoz, vagy más szolgáltatások bizonyos adataihoz, vagy jellemzőihez, mindezeket az interneten elérve, http(s) protokoll segítségével

A kliens egy egyoldalas applikáció (SPA – Single Page Application), ez egy olyan alkalmazás, mely a böngészőn működik és az oldalakat nem kell újratölteni. E miatt gyors, mivel a HTML, CSS, Scripteket egyszer tölti be az alkalmazás élettartama alatt, ellentétben a többoldalas alkalmazással, ahol minden kérésre újratölti az oldalt.

# Környezet

A backend megvalósítása egy ASP.NET Web API, egy olyan keret, amely http alapú szolgltatások kitelepítésére szolgál. Ezek elérhetőek különböző alkalmazásokban, platformokon, mint például mobilon, weben stb. 
Használt program: Visual Studio 2019
Nyelv: C#, .NET Core 3.1
	
A frontend Angular-ban készült. AngularJS újragondolása, Google fejlesztetti ki. Az kiindulási program az Angular CLI-vel készült.
Használt prgoram: Visual Studio Code (ajánlott), vagy bármely más hasonló IDE
Nyelv: TypeScript

# Program

A backend belépési pontja a Program osztály statikus „Main” metódusa.
A következők történnek a program elindításakor:

* CreatWebHostBuilder összeállítja a hosztolási környezetet
* Build felépíti
* Run futtatja

A startup osztállyal írjuk le az alkalmazás szerkezetét. Ez tartalmazza az alkalmazás konfigurációját, meg a függőség befecskendezési konténert. (ASP.NET Core biztosít egy IoC tárolót, mellyel a szolgáltatásokat be lehet tölteni dinamikusan. A szolgáltatások be lettek regisztrálva a Startup osztályban az élettartamukkal együtt, melyek lehetnek a következők:

* singleton
* scoped
* trainsient

A Configure metódusban adjuk meg a „middleware” csővezetékeket, melyek a http kérések feldolgozására futnak le. Ezeken a csöveken a http kérések végig haladnak, valamelyik middleware előállítja a választ, majd azt visszaküldi a csővezetéken.
