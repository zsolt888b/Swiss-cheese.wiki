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

# Program rétegei

A program n-rétegű architektúrában lett elkézítve:

* DAL: Data Access Layer
* Core
* BLL: Business Logic Layer
* Controller
* View

## Data Access Layer

Az adatokat MSSQL adatbázisban tároljuk. Adatelérés az Entity Framework Core lett felhasználva. Code First mappelési módszert használtunk.
Ez a rész található meg project „OnlineStore.DAL” -részében.

A következő táblák(entitások) lettek megvalósítva (és pár fontosabb oszlop kiemelve):

* User
   * Id (string)
   * Username
   * Password
   * Money
* File
   * Id (int)
   * Content (byte[])
   * Filename
   * Thumbnail (byte[])
   * Price
* Comment
   * Id (int)
   * Text
   * UploadTime (DateTime)

![1. ábra](https://github.com/zsolt888b/Swiss-cheese/blob/master/OnlineStore.Assets/Images/DAL.PNG)

Továbbá a user az IdentityUser-ből származik le, onnan örökölte a fontosabb property-it (username, password, role stb).

Adatbázis séme EntityFramework segítségével valósult meg. A kontextus az OnlineStoreDbContext, IdentityContext-ből származik. Ez be lett adva a Startup osztálbyan, és be lett állítva hogy SQL szervert használjon (szerver a lokális gépen található, elérési uta megtalálható az appsetting.json -ben).

A migráció mappában nyomon lehet követne az adatbázis sémaváltozásait.

## Core

Ebben a rétegben semmilyen logika nem valósult meg, csak a felhasznált adat modellek.

Három főbb dologra lehet lebontani:
* File (file-okkal kapcsolatos modellek)
   * CommentModel
   * FileModel
   * FileSearchModel
   * NewCommentModel
   * UploadModel
* Options (beállítások eléréséhez segítő modellek)
   * JwtOptions
* User (felhasználó kezeléshez segítőmodellek)
   * LoginModel
   * RegistrationModel
   * UserModel

## Business Logic Layer

A BLL (Buisness Logic Layer) réteg fele megvalósításáért, mely meghatározza az adatok tárolásának, létrehozásának, módosításának, lekérdezésének a módját.

### Mappelés

Fel lett használva egy úgynevezett automapper, ami objectum-objectum leképező könyvtér. Ezek a mi entitásainkat átalakítják a Core-ban leírt modellekre, DTO-kra. Ez megtalálható a Mapper könyvtárban.

Háromappelés lett megvalósítva:
* File -> FileModel
* User -> UserModel
* Comment -> CommentModel

Új entitás (pl. felhasználó) létrehozásnál nem bízzuk az automapperre, hanem kézzel hozzuk létre őket.

### Felhasználó elérése

Létre lett hozva egy saját osztály, a UserAcces, mellyel a belépett felhasználót tudjuk elérni a http kontextuson keresztül. Mivel Identity-t használtunk ezért a UserManager beépített osztály segítségével szedjük ki és adjuk vissza a belépett felhasználót. A metódus, amivel ez elérhető: GetUser.

![2. ábra](https://github.com/zsolt888b/Swiss-cheese/blob/master/OnlineStore.Assets/Images/UserAccess.PNG)

### Kiterjesztési eljárások

Ezek arra lettek létrehozva, hogy a már meglévő típusokhoz új metódusokat hozzunk létre. Ezek tisztán statikusak. Extensions mappában találhatók.

Két darab lett megvalósítva:

* ToByteArrayAsync: A feltöltött fájl egy byte tömbé alakítja
* IEnumerableExtension: A Where feltételt kibővíti egy előfeltétellel

### Szolgáltatás

A szolgáltatásokat a controllerek fogják felhasználni. Ezek alapvető műveleteket biztosítanak. CRUD műveleteket (Creat, read, Update, Delete).

Két szolgáltatás lett megvalósítva, melyek felhasználják a korábban megemlített komponenseket (UserAccess, Mapping, Extensions). Illetve az Identity-t is felhaználja, a UserManager, RoleManager, SIgnInManager-t. 

### Felhasználó kezelő komponens

UserService osztály a megvalósítása, igazából ez felel a felhasználók kezeléséhez.

A következő metódusokból áll:
* Task Register(RegistrationModel model)
   * be regisztrálja a modelben megadott felhasznált
   * általános szerepet kap (User)
   * a kódot hash függvény segítségével menti
* Task<string> Login(LoginModel model)
   * a modelben megadott felhasználót belépteti
   * visszaad egy stringet, ez a felhasználó JWT token-je
* Task Logout()
   * kilépteti a felhasználót
* Task<List<UserModel>> GetUsers()
   * kilistázza a felhasználókat
   * nem ad vissza sensitive adatot 
* Task EditUser(List<UserModel> users)
   * a megadott users-eket módosítja
   * csak akkor változtat, ha történt változás, felülírja az adatbázisban, majd lementi
* Task<UserModel> GetUser()
   * visszaadja az aktuálisan belépett felhasználót
* Task<bool> getRole()
   * Igazat ad vissza, ha a felhasználó Admin, különben hamisat

![3. ábra](https://github.com/zsolt888b/Swiss-cheese/blob/master/OnlineStore.Assets/Images/UserService.PNG)

### Fájl kezelő komponens

Ennek a komponensnek a segítségével tudunk CAFF fájlokat fel, letölteni, adminisztrátorok törölni, illetve commentálni. A FileService-ben található meg az implementációja.

* Task Upload(UploadModel uploadModel)
   * IFormFile-t byte tömbé alakítja, és lementi
* Task<(byte[],string)> Download(int fileId)
   * visszaadja maga a fájlt
   * és a nevét
* Task<List<FileModel>> GetFiles(FileSearchModel fileSearchModel)
   * kilistázza a fájlokat
   * név szerint lehet szűrni közöttük(keresni)
* Task DeleteFile(int fileId)
   * megadott Id alapján kitörli a fájlt
* Task Comment(NewCommentModel model)
   * felvesz egy új kommentet a modelben szereplő Id-hoz
* Task DeleteComment(int commentId)
   * „kitörli” a commethez tartozó szöveget
* Task<FileModel> GetFileDetails(int fileId)
   * visszaadja a kiválasztott fájlt részletessen
* Task<List<CommentModel>> GetCommentsForFile(int fileId)
   * visszaadja az adott fájlhoz a kommenteket
* Task<List<FileModel>> GetMyFiles()
   * kilistázza a felhasználó által feltöltött fájlokat

![4. ábra](https://github.com/zsolt888b/Swiss-cheese/blob/master/OnlineStore.Assets/Images/FileService.PNG)

### Autentikáció
   
Az autentikáció JWT-el lett megvalósítva, ez a JSON Web Token. Ez egy nyílt szabvány, mellyel a felek között lehet biztonságosan adatokat küldeni.
Be lett állítva, hogy ezt használja, ez megtalálható Startup osztályban. A generálása le van írva a „GenerateJwtToken” metódusban. 
Ez igazából létrehoz egy tokent a belépő felhasználónak, a token-hez hozzáadja a szerepkörét, illetve aláírja, el titkosítja. Ezt a token-t fogjuk elraktározni a felhasználónak miután belépett.
Ha bármilyen változtatás esik erre a token-re, amit nem a szerver intézett, akkor a token-t el fogja utasítani.

### Logolás

Minden főbb tevékenységet logolunk információként, illetve maga a szerver konzolját is, azaz bármilyen hiba lép fel, azt láthatjuk majd a logok között. 
A logok megtalálhatóak a Logs mappában. Minden nap létrehoz egy új logfájlt az adott dátummal. 

### Hibakezelés

Minden egyes hiba, ami fellép a program működése közben jelezzük a kliensnek. Itt a hibák inkább olyan jellegűek, ami tényleges információval szolgál a felhasználóknak. 
Például, hogy nem érheti el az adott műveletet mert incs meg a szerepköre, rossz adattokkal akar belépni az alkalmazásba, nincs elég pénze hogy letöltsön egy fájlt stb.

Ezeket egy middleware segítségével küldjük a kliensnek. Megvalósítása megtalálható a ExceptionhandlingMiddleware osztályban. 
Ez igazából elkapja minden egyes hibát majd átalakítja és elküldi a kliensnek JSON-ként.

## Vezérlő réteg

RESTfull alkalmazásként készült el a program az ASP.NET Core nak köszönhetően.

Megszorítások:
* egységes interface
* szerver-kilens modell
* állapotmentesség
* gyorsítótárazhatóság
* réteges felépítés
* kiegészíthetőség (opcionális)

Http utasításokat használ fel a klienssel, azaz GET, POST, PUT, DELETE. Továbbá az adatokan JSON-ként továbbítja. 
A lekéréseket, műveleteket az alkalmazáskontrollerei fogják kiszolgálni, felügyelni.
 
Két vezérlő lett megvalósítva, egy a felhasználók kezelésére, illetve egy a fájlok kezelésére. 
Mind a kettő a korábban leírt szolgáltatásokat használja fel. Mindegyik metóduson szerepel attribútumként hogy milyen utasítás (Get,Post…), illetve hogy ki érheti el. 
Ha nincs az Authorize attribútum fölötte akkor bárki, ha van akkor csak belépett felhasználó, továbbá ezt is lehet szűrni a szerepek megadásával.

![5. ábra](https://github.com/zsolt888b/Swiss-cheese/blob/master/OnlineStore.Assets/Images/Controllers.PNG)

## Prezentációs réteg

Ezt a réteget Angular-ban valósítottuk meg. Ez egy TypeSript alapú nyelv, nyílt forráskódú. 
Felhasznál továbbá még HTML-t és SCSS-t is. Ez megtalálható a Api project Client mappájában.


### App modul

Ez a kliens gyökér modulja, ami biztosítja az alkalmazás indító mechanizmusát. Magába foglalja még a funkcionális modulokat is, ez által fel tudja használni a program. 
Továbba még tartalmaz egy AppComponent-et, mely a többi komponens hierarchiáját kapcsolja össze a dokumentum objektum modellel. 
Minden ilyen komponens meghatároz egy osztályt, amely tartalmazza a logikját (.ts), egy HTMl sablont (.html), és egy stílus osztályt (.scss). Az AppRouting egy különleges komponens, itt lettek definiálva a komponensek elérési útjai.

### Http Interceptor

Ezek olyan komponensek, melyek elkapják a kimenő kéréseket, és mielőtt továbbítanak, átalakítják a kívánt formára. 
Egy ilyen a TokenInterceptor, ami minden egyes kimenő kérésre, ha be van lépve a felhasználó, hozzá teszi a JWT-jét, ezáltal tudja majd magát autentikálni a szervere. 
A másik az ErrorInterceptor, ez elkap minden egyes hibát, és megjeleníti a felületen.

### Guard
Olyan speciális komponensek, melyeknek az a feladata, hogy ellenőrzi a dolgok meglétét. 
A mi esetünkben két darab ilyen lett megvalósítva, az AuthGuard és a NotAuthGuard, mind a kettőnek a CanActivate metódusát hívja meg ami ellenőrizni, hogy van, illetve nincs JWT-je a felhasználónak, 
és ez alapján engedi/nem engedi tovább a felhasználót.

### App generator

Ebben az osztályban található meg az összes kontroller metódusai, azaz szolgáltatásai, 
amit http protokol segítségével kérünk le a szervertől. Ezeket egy úgynevezett „Nswag” segítségével generáltuk le, 
ami a Szerverünk kontrollerei alapján legenerálta nekünk a szolgáltatásokat, osztályokat.

### Általános komponensek

A komponensek létrejöttekor befecskendezzük a korábban leírt szolgáltatásokat, majd ezeket fogjuk meghívni. 
HTML oldal segítségével jelenítjük meg a beviteli mezőket, illetve a kapott adatokat.

Ezek a komponensek a következők:
* Register:
   * regisztráció
* Login: 
   * bejelentkezés
* Home
   * fájlok megjelenítése táblázatban
   * lehet névre szűrni
   * adminok tudnak itt törölni
   * részletes nézetre navigálni
* File details:
   * a fájlnak a kommentjeit lehet megtekinteni
   * lehet kommentelni
   * admin tud kommentet „moderálni”
* Uplaod:
   * fájlok feltöltésére szerepel
* Profile:
   * saját adatok megtekintése
   * feltöltött fájlokat megjeleníteni
* Users:
   * felhasználókat listázza ki
   * csak admin érheti el
   * lehet adatokon változtatni (nem sensitive adatokon)

# Védelem

## SQL injekció

Egy támadó rá akarja venni az adatbázist, hogy olyan kérést futtasson le, amely nem engedélyezett, ezáltal adatokat tud lopni, törölni.
Az egész szerver LinQ-t használ, ezért nem fogad el semmilyen szöveg alapú lekérdezést.

## XSS támadás

Cross-site scripting lehetővé teszi, hogy rossz indulatú kódot adjanak be a webszerverünkre. 
Ennek segítségével felhasználó adatokat lophatnak, vagy kiadhatják magukat másnak. Mivel Angular-t használtunk, ami szisztematikusan blokkolja, minden beadott adatot alapértelmezetten nem megbízhatóként kezel. 
Ezért kiszűri és megtisztítja a nem megbízható elemeket. 

## XSRF

Cross-site request forgery, a webhelyek közötti kérelmek hamisítását jelenti, azaz egy rossz indulatú webhely befolyásolja a használt böngészőt. 
Ez kihasználja a felhasználó korábbi munkamenetét a támadáshoz. Mivel a programunk JWT token-t használ autentiációként, amit a local storage-ben helyeztünk el. 
Ezt minden egyes kérésnél elküldjük, tehát nem tudják átvenni a böngészőnk felett az irányítást.

# Tesztelés

## Szerver teszt

A programunk teszteléséhet unit teszteket készítettünk. Ezeket az xUnit keretrendszer segítségével valósítottuk meg. 
A teszteléshez létrehoztunk egy ideiglenes adatbázist a memóriában. Felvettünk egy alap felhasználót és leteszteltük a fontosabb metódusait a programunknak. „TestServiceBase” a kiindulási osztályunk, 
ezt használtuk fel a tesztekhez. Az „AccessMock” segítségével mockoltuk a felhasználó elérést. 

![6. ábra](https://github.com/zsolt888b/Swiss-cheese/blob/master/OnlineStore.Assets/Images/UnitTests.PNG)

Másik módja volt a tesztelésnek az úgynevezett „Swagger”, ennek segítségével láthatjuk, tesztelhetjük a programunk végpontjait. 
Minden kérést lehet tesztelni. Láthatjuk az összes bemeneti modelt, illetve, hogy milyen választ kapunk a kéréseinkre. 
Továbbá használtunk Fiddler-t, illetve Postman-t ezek mind hasonlítanak a Swagger-hez.

![7. ábra](https://github.com/zsolt888b/Swiss-cheese/blob/master/OnlineStore.Assets/Images/Swagger.PNG)

# Elindítás

A program szerver oldalát Visual Studio 2019-segítségével tudjuk megcsinálni. 
IIS Express-t elindítjuk az Api projectünkön. Ekkor a szerver elindul, és létrehoz az adatbázisban egy Admin felhasználót. 
A felhasználó neve Adminuser, jelszava Adminuser123.

A klienst a Client mappába kell navigálni az Api projecten belül. 
A Src mappán belül, hogy elinduljon be kell írni parancssorra, hogy „ng serve”. 
Első indításkor „npm i” hogy a csomagokat telepítsük fel a klienshez.

Ezek után az IIS által elindított honlapon láthatjuk a programunkat, 
illetve a localhost:44300-as oldalon.