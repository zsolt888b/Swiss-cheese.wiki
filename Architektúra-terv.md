# Bevezetés

A projektünk célja egy online áruház elkészítése, melyben a felhasználók animált képeket tudnak feltölteni és vásárolni egymástól. Az áruházban egyedi formátumú képek tölthetőek fel. Ez az egyedi formátum a CAFF (CrySyS Animated File Format), melyet az alkalmazásnak támogatnia kell. A rendszer webes formában érhető majd el, böngésző segítségével. Ennek megfelelően egy HTTP(S) protokollon keresztül elérhető szolgáltatást kell elkészítenünk, amely hozzáférést ad az áruházhoz. A rendszer elkészítését a tanult biztonságkritikus fejlesztési és tesztelési folyamatainak keretei között kell elvégezni. A kész projekttől a következőket várjuk el: 

* a felhasználók feltölthessenek animált képeket az áruházba
* a felhasználók megjeleníthessenek, illetve letölthessenek általuk kiválasztott képeket
* az adminisztrátorok törölhessenek képeket és módosíthassanak bizonyos adatokat

# Követelmények

A projekttől elvárt főbb funkciók mellett még többféle követelményt kell megfogalmaznunk, melyek a projekt részleteit írják majd körül. Ezek a funkcionális és biztonsági követelmények, valamint esetlegesen felbukkanó nem funkcionális követelmények is. A szöveges meghatározások mellett, a követelményeket grafikusan UML use case diagrammokkal is szemléltetjük az átláthatóság érdekében.

## Funkcionális követelmények

R1.	 A felhasználók tudnak regisztrálni és belépni a rendszerbe, illetve képeket tudnak feltölteni, vásárolni és letölteni

R2.	 Az adminisztrátor törölhet képeket és módosíthat adatokat

Szükséges, hogy a rendszert elérhetővé tegyük távolról is.

![1. ábra](https://github.com/zsolt888b/Swiss-cheese/blob/master/OnlineStore.Assets/Images/UseCase.png)

*                                          1. ábra*

## Biztonsági követelmények és célok

A funkcionális követelmények nagyvonalakban példát adnak a rendszer működésére, azonban számos biztonsági követelményt nem fednek le, melyek megvalósítása nélkül a rendszer nem lenne teljes, a kiszabott feladatnak megfelelő. A rendszert felhasználók körébe kettő, szigorúan véve három féle személy tartozik: a regisztrált felhasználó, az adminisztrátor (és a nem regisztrált felhasználó). Külön kérdéseket vet fel, hogy melyik személynek milyen jogai vannak. Nyilván az adminisztrátor is lehet egy egyszerű felhasználója a rendszernek, viszont fordítva nem szeretnénk, hogy a felhasználók összesége adminisztrációs jogokkal is rendelkezzen.

A rendszerrel felhasználó személyek ugyanakkor nem feltétlenül úgy fognak viselkedni, mint amire számítunk, így tehát bizonyos interakciós csatornákra különös tekintettel oda kell figyelnünk, ezeket szaggatott piros vonallal jelezzük az alábbi ábrán:

![2. ábra](https://github.com/zsolt888b/Swiss-cheese/blob/master/OnlineStore.Assets/Images/Interactions.png)

*                                          2. ábra*

A képáruház rendszer biztonsági követelményeit célszerűnek találtuk a hat, széles körben ismert kategóriába sorolni: CIA és AAA. A kategóriákhoz külön felsoroljuk a besorolható követelményeket:

* Bizalmasság (confidentiality)
  * A felhasználók adatait csak saját maguk, illetve az adminisztrátorok tekinthetik meg
  * Az adminisztrátorok kitörölhetnek a felhasználó által feltöltött képet abban az esetben, ha az nem kívánt tartalommal bír
* Integritás (integrity)
  * A felhasználók csak saját adataikat módosíthatják
  * Az adminisztrátorok módosíthatnak bizonyos adatokat, viszont különleges adatokat (pl. születési dátum) nem
  * A felhasználók csak olyan képeket tölthetnek le, melyet megvásároltak
* Elérhetőség (availability)
  * A képek bárhonnan letölthetőek, ahol az alapvető eszközök (internet, böngésző) adottak
  * Az adminisztrátoroknak lehetővé kell tenni a gyors moderálási lehetőséget
* Autentikáció (authentication)
  * A felhasználók csak bejelentkezés után vásárolhatnak, és tölthetnek fel képeket
* Autorizáció (authorization)
  * az adminisztrátori joghoz és vele együtt a moderálási privilégiumokhoz nem férhet hozzá bármely felhasználó
* Auditálás (auditing)
  * A felhasználó tevékenységeket (regisztrálás, kép letöltése stb.) naplózzuk

A biztonsági követelményekkel együtt már szélesebb körben leírtuk a rendszert, és hogy milyen rendszerek megvalósítására lesz szükségünk: biztonságos adattárolás, fájl kiszolgáló rendszer, hozzáférés alapú (ide értendő a megvásárlás fogalma is) védelem, naplózás, fiókok menedzselése és moderálási lehetőség.

![3. ábra](https://github.com/zsolt888b/Swiss-cheese/blob/master/OnlineStore.Assets/Images/UserUseCase.png)

*                                          3. ábra*

## Threat assesment

A threat assement során két dolgot szükséges azonosítani: az egyes asset-eket, valamint az azokat veszélyeztető külső tényezőket. Míg az asset-eket a use-case diagrammok alapján, addig a veszélyeket a STRIDE módszer alapján fogjuk megállapítani.

### Assetek megállapítása

Az asset-ek megállapítása során három különböző típust szükséges megkülönböztetni:

* Fizikai asset
* Emberi asset
* Logikai asset

Az áruházat weboldalára ellátogató felhasználók mindössze egy use-case-ben szerepelnek. Ez már tartalmaz bizonyos biztonsági szempontból fontos szerepet betöltő funkcionalitást, mint például a regisztráció, a bejelentkezés vagy a személyes adatok módosítása. Ezt a 3. ábra jól szemlélteti. Fontos megjegyezni, hogy a regisztrálatlan felhasználók megtekinthetik a weboldal tartalmát, azonban azokat letölteni, feltölteni vagy kommentelni hozzájuk csak regisztráció után tudnak (esetlegesen egyéb más feltételek teljesülése mellett).

Mindenféleképpen szükség lesz fizikai assetek-re, nevezetesen olyan hardver elemekre amelyek képesek futtatni az alkalmazás mögött húzódó programokat, valamint erőforrást biztosítanak a tárolásért felelős adatbázis számára. Ezek mellett egy darab emberi asset-et tudunk meghatározni, mely maga a felhasználó.

A logikai asset-ek meghatározásához az egyes use-case-ek megvalósításához szükséges folyamatokat kell figyelembe venni. Az egyes felhasználók számára szükséges a távoli elérés biztosítása amelyet böngészőn keresztül lesznek képesek elérni. Alapvetően regisztráció nélkül is jogosultságuk lesz a webszerveren találtható képek megtekintésére (keresésére), azonban azok letöltése, feltöltése csak bejelentkezés után lehetséges. Éppen ezért szükség lesz egy olyan komponensre, amely azért felelős, hogy csak olyan felhasználóknak engedélyezzen fel- illetve letöltést, amely felhasználók be vannak jelentkezve. Ez megfelel egy logikai asset-nek. Ez a funkcionalitás a fájl kezelőben lesz implementálva. A nem regisztrált felhasználókat tartalmazó struktúra az 4-es ábrán látható:

![4. ábra](https://github.com/zsolt888b/Swiss-cheese/blob/master/OnlineStore.Assets/Images/Assets1.png)

*                                          4. ábra*

A regisztrált felhasználóknak képesnek kell lenniük bejelentkezni, ezért szükségszerű bevezetni egy authentikációt végző komponenst, amely le tudja kérdezni az adatbázisból a felhasználók adatait, majd ez után eldönti, hogy engedélyezi-e a bejelentkezést. Ezek alapján megállapítható egy új logikai asset, amely a felhasználók adatainak tárolását foglalja magában. Ezt a felépítést a 5-ös ábra szemlélteti:

![5. ábra](https://github.com/zsolt888b/Swiss-cheese/blob/master/OnlineStore.Assets/Images/Assets2.png)

*                                          5. ábra*

Az eddigieken felül még egy user csoportot tudunk megállapítani, amely az admin. Az admin-nak minden, az eddigi user-ek kapcsán felsorolt jogosultsága megvan, továbbá képes törölni a fájlokat, valamint a felhasználók adatihoz is korlátozott hozzáférése van. Az admi user-el kiegészített felépítményt a 6-os ábra szemlélteti:

![6. ábra](https://github.com/zsolt888b/Swiss-cheese/blob/master/OnlineStore.Assets/Images/Assets3.png)

*                                          6. ábra*

## Támadó modell kidolgozása

A támadó modell kidolgozásához az előző fejezetben megállapított asset-ek lehetséges gyengeségeit és támadhatóságait vesszük figyelembe. Ehhez a STRIDE rendszert alkalmazzuk, melynek elemei a következőek:

* Megszemélyesítés
* Hamisítás
* Tevékenység letagadása
* Információ szivárgás
* Szolgáltatás-megtagadás
* Jogosultsági szint emelése

Ezek alapján a következő veszélyforrássokat állapítjuk meg:

* Megszemélyesítés
  * nem regisztrál felhasználó szeretne fel/le -tölteni / törölni
  * regisztrált felhasználó szeretne képet törölni (csak az admin tud!)
  * admin szerenté egy felhasználó jelszavát olvasni
* Hamisítás
  * a felhasználó kép helyett ártalmas kódot tölt fel a szerverre
* Tevékenység letagadása:
  * az admin user logolásának megmódosítása külsőleg
* Információ szivárgás:
  * kép letöltése nem bejelentkezett felhasználóként
  * más felhasználó adatainak elérése
* Szolgáltatás-megtagadás:
  * a webszerver túlterhelése
* Jogosultsági szint emelése
  * regisztrált felhasználó megpróbálja admin-ná változtatni a szerepkörét

## Szükséges biztonsági funkcionalitások:

Az előző pontban felmértük az egyes asset-ekre leselkedő veszélyeket, ebben a pontban pedig a veszélyek megelőzéséhez szükséges funkcionalitásokra térünk ki.

A megszemélyesítéssel kapcsolatos támadások ellen az authentikációs komponens megfelelő működésére van szükség. Az authentikáció felhasználó és jelszó alapján történik. A felhasználók személyes adatait és az authentikációhoz szükséges jelszót védeni kell a szivárgás és az illetéktelen hozzáférés ellen. Ezért a személyes adatokat titkosítani kell tárolás és átvitel során, a jelszavakat pedig biztonságosan (hash-elve) kell tárolni. A felhasználói fiókok biztonságához jelszó policy-t vezetünk be.

Ha sikeres a bejelentkezés, szükség van még authorizációs funkcionalitásra, ugyanis meg kell állapítani, hogy az adott felhasználó rendelkezik-e admin jogosultsággal, vagy sem. Külön érdemes kitérni a nem regisztrált felhasználók szerepkörére, ugyanis mindenféleképpen elkerülendő, hogy a keresésen kívül bármilyen műveletet képesek legyenek végrehajtani az egyes adatbázisokban.

Fontos biztonsági szempont továbbá a feltöltött képek megfelelő ellenőrzése. A fájl formátumát, valamint tartalmát is szükséges ellenőrizni, ugyanis a fálj mögött esetlegesen rejtőző ártalmas kódokat feltétlenül ki kell szűrni és megakadályozni az adatbázisba való eljutását.

Az adminisztrátorok tevékenységét nem korlátozza semmiféle biztonsági követelmény: hozzáférhetnek személyes adatokhoz, képeket törölhetnek, felhasználói fiókokat tilthatnak le. Éppen ezért fontos az adminisztrátorok tevékenységeinek naplózása.

# Architektúra tervek

Az online áruház ezen követelmények ismeretében elkezdhetjük megtervezni. A rendszer struktúráját komponens diagram segítségével, míg a viselkedését szekvencia diagrammok segítségével vizualizáljuk. 

![7. ábra](https://github.com/zsolt888b/Swiss-cheese/blob/master/OnlineStore.Assets/Images/ComponentDiagram.png)

*                                          7. ábra*

## A rendszer struktúrája

Az online áruház komponensi láthatók a 7. ábrán. A rendszer hat interfészt nyújt a felhasználó számára:

* Regisztráció: Ezene az interfészen tud a felhasználó be regisztrálni, hogy az alkalmazást tudja használni.
* Bejelentkezés: A felhasználó ezen az interfészen tud belépni az alkalmazásba.
* Felhasználói adat módosítás: Itt tudja a felhasználó a saját adatait módosítani.
* Fájl feltöltés: Ezen az interfészen tud a felhasználó új fájlt feltölteni.
* Kommentelés: A felhasználó ezen az interfészen tud a kiválasztott fájlra megjegyzést hozzáfűzni. Adminisztrátor törölhet nem megfelelő kommenteket.
* Fájl kezelés, keresés, letöltés, törlés: Ezen az interfészen tudnak a felhasználók a fájlok között keresni(szűrni), letölteni. Adminisztrátor még törölni, módosítani is tud.

A felhasználók adatait az adatbázisban tároljuk (felhasználó tábla).  Egy komponens segítségével fogjuk kezelni a felhasználókat (regisztráció, belépés, kilépés, szerepkör lekérdezése). A fájlokat is adatbázisba tároljuk (felhasználókkal együtt) és szintúgy egy saját komponense lesz, amivel ezt kezeljük. A felhasználó azonosítóját szükség van, hogy le, illetve fel tudjon tölteni, kommentelni, ezért átadjuk azt is az alkalmazás kezelőnek (tudnunk kell hogy például ki töltötte fel a fájlt, stb.). Szintúgy szükség van a felhasználó jogára, hogy eltudjuk dönteni, hogy egyes felhasználóknak mire van engedélyük (például a sima felhasználó nem törölhet fájlt). Továbbá naplózzuk az elvégzett tevékenységeket, azaz bejelentkezéseket, feltöltést, letöltést stb.

![8. ábra](https://github.com/zsolt888b/Swiss-cheese/blob/master/OnlineStore.Assets/Images/UmlSecDiagram.png)

*                                          8. ábra*

UMLsec segítségével jelenítjük meg az alkalmazásunk biztonsági követelményeit a 8. ábrán látható módon. Az alkalmazás szempontjából kritikus fontosságú erőforrások az adatbázis, és a logok, ezért <<critical>> sztereotípiával láttunk el. Az adatbázison tagged value-al jeleztük a kritikus fontosságú aspektusokat. Az adatbázist és naplókat felhasználó komponensek dependenciákon keresztül mutatják függésüket az erőforrásoktól. A dependenciákon szintén sztereotípiákkal jelezzük a felhasználás során biztosítandó biztonsági követelményeket. A felhasználók számára elérhető interfészeken tagged value-k mutatják, hogy az azt megvalósító komponenseknek a rendszer milyen aspektusait kell megvédeniük.

## A rendzser viselkedése

A rendszer viselkedésének bemutatása érdekében szekvencia diagrammokat készítünk az use-case diagrammokhoz. Ilyen diagrammok készültek a fájl fel, illetve a letöltéshez.

A felhasználó fájl feltöltés viselkedését a <diagramszám> ábra mutatja be. Először lekérdezi a felhasználó adatait, szerepkörével együtt (csak a felhasználó tölthet fel CAFF fájlt). Miután ez megtörtént ellenőrizzük a feltöltendő fájl formátumát. Ha megfelelő a fájl kiterjesztése (CAFF), akkor elfogadjuk a kérést, különben elutasítjuk. Az auditálás követelmeképpen minden tevékenységet le logolunk. Hasonló módon történik a fájl letöltése, ami látható a 9. ábrán, csak akkor azt vizsgáljuk meg, hogy a felhasználónak van elég pénze az egyenlegén (feltöltött fájlok pénzbe kerülnek). A többi hasonló módon történik, kivéve, hogy az adminisztrátor szerepű felhasználók tudnak csak adatokat módosítani, illetve törölni.

![9. ábra](https://github.com/zsolt888b/Swiss-cheese/blob/master/OnlineStore.Assets/Images/Seq1.png)

*                                          9. ábra*

![10. ábra](https://github.com/zsolt888b/Swiss-cheese/blob/master/OnlineStore.Assets/Images/Seq2.png)

*                                          10. ábra*

# Tesztelés

## Natív komponens tesztelése

A weboldal natív komponense, a CAFF feldolgozó program C nyelven kerül implementálásra.

A C nyelv legtöbb ismert sebezhetősége memória kezeléssel kapcsolatos, ugyanis a memória kezelés teljes egészében a fejlesztőkre van bízva. A komponens tesztelése során a helyes memória tesztelésén lesz a hangsúly. A program működését valid és invalid CAFF fájlok esetén is teszteljük.

Valid CAFF fájl esetén a tesztelés célja az esetleges memória szivárgások észlelése, a tesztelés valgrind valamint gdb programokkal történik.

Mivel CAFF fájlokat feltölthetnek a user-ek, ezért szükséges ellenőrizni, hogy hogyan reagál a program különböző invalid CAFF fájlokra. Egy invalid fájl lehet hiányos (hiányzó header data frame) vagy tartalmazhat helytelen dataframe hosszúságot. Amennyiben dinamikusan foglalunk memóriát a data frame megadott hosszúsága alapján, egy rosszul megadott data frame hosszúság kihasználható a szoftver támadására. A tesztelés során különböző módokon invalid CAFF fájlok hatását vizsgáljuk a komponensre. Először csak “szemmel” megnézzük, hogy elcrashel-e tőle a komponens, ezután az előzőek példájára valgrind valamint gdb programmal vizsgáljuk az esetleges memória szivárgásokat.

## Web Api teszt

### Sebezhetőségi pontok vizsgálata

Fejlesztés közben aktívan fogjuk a program sebezhetőségi pontjait vizsgálni. Ilyen pontok lehetnek a következők:

* Adatbázis elleni támadás (SQL injekció)
* Scriptelés (XSS)
* Másnak való megszemélyesítés, munkamenet lopás (XSRF)

Ehhez különböző programok lesznek felhasználva, hogy felismerjük ezeket, illetve megfelelő védelmet alakítsunk ki ellenük (például Arachni).

### Unit teszt

A sebezhetőségi pontok vizsgálatán kívül, hogy a program mind e-mellett rendesen is működjön egység teszteket fogunk készíteni minden egyes komponenshez a web szerveren. A felhasznált keretrendszer xUnit keretrendszer. A teszt adatokat egy ideiglenes memóriában tárolt adatbázison fogjuk tesztelni. Továbbá, hogy élőben is lássuk a metódusok műveletét (használaton kívül), különböző programok segítségével tesztelhetjük saját adatokkal, ahol láthatjuk majd, hogy a szerver mit válaszolt a kérésinkre (ilyen programok például a swagger, postman, stb.)







