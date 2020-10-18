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

-kép

## Biztonsági követelmények és célok

A funkcionális követelmények nagyvonalakban példát adnak a rendszer működésére, azonban számos biztonsági követelményt nem fednek le, melyek megvalósítása nélkül a rendszer nem lenne teljes, a kiszabott feladatnak megfelelő. A rendszert felhasználók körébe kettő, szigorúan véve három féle személy tartozik: a regisztrált felhasználó, az adminisztrátor (és a nem regisztrált felhasználó). Külön kérdéseket vet fel, hogy melyik személynek milyen jogai vannak. Nyilván az adminisztrátor is lehet egy egyszerű felhasználója a rendszernek, viszont fordítva nem szeretnénk, hogy a felhasználók összesége adminisztrációs jogokkal is rendelkezzen.

A rendszerrel felhasználó személyek ugyanakkor nem feltétlenül úgy fognak viselkedni, mint amire számítunk, így tehát bizonyos interakciós csatornákra különös tekintettel oda kell figyelnünk, ezeket szaggatott piros vonallal jelezzük az alábbi ábrán:

-kép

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

-kép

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

-kép

A regisztrált felhasználóknak képesnek kell lenniük bejelentkezni, ezért szükségszerű bevezetni egy authentikációt végző komponenst, amely le tudja kérdezni az adatbázisból a felhasználók adatait, majd ez után eldönti, hogy engedélyezi-e a bejelentkezést. Ezek alapján megállapítható egy új logikai asset, amely a felhasználók adatainak tárolását foglalja magában. Ezt a felépítést a 5-ös ábra szemlélteti:

-kép

Az eddigieken felül még egy user csoportot tudunk megállapítani, amely az admin. Az admin-nak minden, az eddigi user-ek kapcsán felsorolt jogosultsága megvan, továbbá képes törölni a fájlokat, valamint a felhasználók adatihoz is korlátozott hozzáférése van. Az admi user-el kiegészített felépítményt a 6-os ábra szemlélteti:

-kép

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







