# Projekt célja

A projekt egy portfóliókezelő alkalmazás, amely lehetővé teszi a felhasználók számára, hogy saját portfóliót hozzanak létre, és ehhez részvényeket adhassanak hozzá. Az alkalmazás az aktuális piaci adatok alapján folyamatosan frissíti a portfólió értékét, valamint megmutatja, hogy a hozzáadott részvények vásárlási értékéhez képest mekkora a nyereség vagy a veszteség. Fontos megjegyezni, hogy az alkalmazás nem kínál lehetőséget részvényvásárlásra vagy kereskedésre, csak a portfólió nyilvántartását és elemzését teszi lehetővé.

# Használt Technológiák
A projekt megvalósítása során a következő technológiai stack-et alkalmaztuk:

## Python – Flask (Backend)
A Flask keretrendszer felelős az alkalmazás backend funkcióinak kezeléséért, beleértve a felhasználói beléptetést, autentikációt és az adatok lekérdezését.

## Nuxt.js (Frontend)
A Nuxt.js biztosítja az alkalmazás frontend felületét, amely magában foglalja a felhasználói bejelentkezést és a portfóliók kezelésére szolgáló fő oldalt.

## SQLite (Adatbázis)
Az SQLite adatbázis tárolja a felhasználók regisztrációs és beléptetési információit, például a felhasználóneveket, hashelt jelszavakat, valamint a portfóliókhoz és részvényekhez kapcsolódó adatokat.

## Webszerver (Hosting)
Az alkalmazás egy saját webszerverről fut, amely lehetővé teszi a helyi fejlesztést, Docker konténeres futtatást és távoli elérhetőséget a [weben](https://cubix.createweb.hu/login) keresztül.

# Funkciók

* Regisztráció és bejelentkezés: A felhasználók biztonságosan regisztrálhatnak és bejelentkezhetnek.
* Portfólió létrehozása: Minden felhasználó egyedi portfóliót hozhat létre.
* Részvények hozzáadása: A felhasználók manuálisan adhatnak hozzá részvényeket a portfóliójukhoz.
* Valós idejű adatfrissítés: Az alkalmazás valós idejű adatok alapján kiszámítja a portfólió értékét.
* Nyereség/veszteség megjelenítése: A felhasználók láthatják, hogy a részvények hozzáadáskori értékéhez képest hogyan változott a portfólió értéke százalékosan.

# Használati útmutató

## Regisztráció:
* Nyisd meg az alkalmazást, és hozz létre egy fiókot a regisztrációs felületen. (Create account)
* Add meg a szükséges adatokat (Név, e-mail cím, jelszó).

## Részvények keresése:
* A dashboardon írd be azt a stock symbolt (például AAPL, GOOG, TSLA), melynek az értékeit szeretnéd lekérni historikusan, és nyomd meg a "Keresés" gombot.

## Portfólió létrehozása:
* A bejelentkezés után hozd létre a saját portfóliódat, a jobb oldalt található "Új portfólió" gomb segítségével. Adj neki egy nevet, és egy leírást (opcionális).

## Részvények hozzáadása:
* Keresd meg a hozzáadni kívánt részvényeket, és add meg a vásárlási árat és mennyiséget a "Részvény hozzáadása" gomb segítségével".

## Portfólió nyomon követése:
* Az alkalmazás automatikusan frissíti a részvények aktuális értékét, és megmutatja a nyereséget vagy veszteséget a kiválasztott portfólión belül.

## Részvények letöltése:
![image](https://github.com/user-attachments/assets/badfa4d7-08e2-4b97-9a4e-671c377e8801)
A hamburger menü megnyomásával, megjelennek a letöltési lehetőségek.
A kimutatott részvényeket le lehet tölteni SVG, PNG és CSV file formátumban is.