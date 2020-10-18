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








