## Hogyan regisztrálhatok új felhasználót?
A regisztrációhoz meg kell adnod a következő adatokat miután a Create account menüpontot választod a főoldalon:

* Teljes név (name)
* Felhasználónév (username)
* Jelszó (password)

Ha a felhasználónév már foglalt, hibaüzenetet fogsz kapni.

## Mi történik regisztráció után?
Sikeres regisztráció esetén a rendszer generál egy JWT tokent, amelyet a válasz tartalmaz. Ezzel a tokennel azonosíthatod magad a későbbi API-hívások során.

## Mi a teendő, ha nem tudok belépni?
Győződj meg róla, hogy a felhasználónév és a jelszó helyes. Ha mégis problémába ütközöl, hibaüzenetet kapsz: "Invalid username or password".

## Mennyi ideig érvényes a belépési token?
A generált token egy óráig érvényes. Ezután újra be kell jelentkezned.

## Hogyan hozhatok létre új portfóliót?
A portfólió létrehozásához az "Új portfolió" kiválasztása után meg kell adnod a következő adatokat:

* Portfólió neve (name)
* (Opcionális) Leírás (description)
A mentés gomb megnyomásával létrejön a portfolió a felhasználódhoz.
Sikeres létrehozás esetén a rendszer generál egy portfóliót melynek lesz egy azonosítója, ehhez hozzá társul a felhasználóhoz tartozó azonosító és a létrehozás időpontja.

## Hogyan adhatok részvényeket egy portfólióhoz?
A portfólióhoz részvényeket a portfolóon belül, a részvény hozzáadása gomb segítségével adhatsz hozzá, az alábbi adatok megadásával:

* Részvény azonosító (symbol, pl AAPL, TSLA)
* Költségérték
* Mennyiség

Győződj meg róla, hogy a portfólió a te felhasználói fiókodhoz tartozik.

## Mi történik, ha törölni szeretnék egy portfóliót?
A törlést a portfólión belül végezheted el.
A portfólió törlése művelet nem vonható vissza. A portfólió véglegesen törlődik, és az adatai eltávolításra kerülnek a szerverünkről.
Abban az esetben ha törölni szeretnéd a portfóliót, a szerver "Portfolio törlése sikeres" üzenetet ad vissza.

## Hogyan tudom megnézni a portfólióm részleteit?
Ha van meglévő portfóliód,akkor a ">" ikonra kattintva tudod megnézni a részleteket, ugyan itt tudsz részvényeket hozzáadni.A rendszer visszaadja a részvények aktuális árait és a költségértékekhez viszonyított százalékos változást.

## Van lehetőségem letölteni a kimutatásokat?
![image](https://github.com/user-attachments/assets/badfa4d7-08e2-4b97-9a4e-671c377e8801)

Igen, a hamburger menü megnyomásával, megjelennek a letöltési lehetőségek.
A kimutatott részvényeket le lehet tölteni SVG, PNG és CSV file formátumban is.

## Nem látom a menü pontokat a hamburger menü lenyitásakor.
Ismert hiba, dolgozunk a mihamarabbi javításán!