# Backend

## Controlerek

### AuthController - Autentikációs logika

Kódmagyarázat:
Az AuthController osztály a felhasználók regisztrációját, bejelentkezését, valamint a tokenek generálását és érvényesítését kezeli.

`register`: Új felhasználó regisztrációja. Ha a felhasználónév már foglalt, hibaüzenetet ad vissza.

`login`: Felhasználói bejelentkezés, amely sikeres azonosítás esetén JWT tokent ad vissza.

`generate_token`: Egy órás lejáratú JSON Web Tokent generál, amely a felhasználói azonosítót tartalmazza.

`verify_token`: A kapott token érvényességét ellenőrzi, lejárt vagy érvénytelen token esetén hibaüzenetet ad vissza.

### PortfolioController - Portfóliókezelés

Kódmagyarázat:
A PortfolioController osztály a felhasználói portfóliókat kezeli, beleértve a portfólió létrehozását, részvények hozzáadását, törlését és a részvények aktuális árainak lekérdezését.

`create_portfolio:` Új portfólió létrehozása egy adott felhasználóhoz.

`get_portfolio:` Portfólió adatainak lekérése portfólióazonosító alapján.

`add_shares_to_portfolio:` Részvények hozzáadása egy portfólióhoz. Ellenőrzi, hogy a portfólió a megfelelő felhasználóhoz tartozik.

`get_portfolio_details:` A portfólió részvényeinek részletes adatait adja vissza, beleértve az aktuális árakat és a hozamokat.

`search_stock:` Keresés cégnév vagy szimbólum alapján.

## Modellek
### Portfolio Model
Ez a modell a portfólió adatait kezeli, beleértve a felhasználói ID-t, a portfólió nevét, leírását és létrehozási dátumát.

**Attribútumok**

`user_id`: A felhasználó azonosítója, akihez a portfólió tartozik

`name`: A portfólió neve.

`description`: Opcionális szöveges mező a portfólió leírására.

`created_at`: Automatikusan beállított időbélyeg a portfólió létrehozásakor.

**Metódusok**

`to_dict`
A portfólió objektumot szótár formátumba alakítja, hogy könnyen lehessen JSON válaszban vagy más formátumban használni.

`create_portfolio`
Egy új portfóliót hoz létre a megadott adatokkal. A description mező opcionális.

`get_by_user_id`# 
Lekéri egy felhasználó összes portfólióját az user_id alapján.

### Share Model
Ez a modell a portfólióhoz tartozó részvényeket kezeli, beleértve a részvény azonosítót, költségértéket, mennyiséget, és vásárlás dátumát.

**Attribútumok**

`portfolio_id`: Az a portfólió azonosítója, amelyhez a részvény tartozik.

`share_id`: Az adott részvény egyedi azonosítója.

`cost_value`: A részvény vételi ára.
`quantity`: A megvásárolt részvények darabszáma.
`date`: A vásárlás dátuma.
**Metódusok**
`to_dict`
Az objektumot szótár formátumra alakítja, hogy JSON vagy más adatstruktúrákban könnyen kezelhető legyen.

`create_share`
Új részvényt ad hozzá egy portfólióhoz.

`get_by_portfolio_id`
Lekéri az adott portfólióhoz tartozó részvényeket.

`get_by_portfolio_and_id`
Keresés portfólió és részvény ID alapján.

### User Model
Ez a modell a felhasználók kezelésére szolgál, beleértve a regisztrációt, belépést, és felhasználói adatok lekérdezését.

**Attribútumok**

`username`: Egyedi felhasználónév.

`password`: A felhasználó jelszava, biztonságosan hashelt formában tárolva.

`name`: Opcionális mező a felhasználó nevének tárolására.

**Metódusok**

`to_dict`
A felhasználó objektumot szótár formátumra alakítja.

`check_password`
Ellenőrzi a megadott jelszót a hashelt jelszóval.

`create_user`
Új felhasználót hoz létre, a jelszót hashelve tárolja.

`get_by_id`
Lekér egy felhasználót az ID alapján.

`get_by_username`
Lekér egy felhasználót a felhasználónév alapján.

### Adatbázis Kapcsolat
A modellek a db-ből származnak, amelyet a db_config modul határoz meg. Ez biztosítja az adatbázis kapcsolatot minden modell számára. Ügyelj arra, hogy az adatbázis konfiguráció megfelelően legyen beállítva.

**Fontos Megjegyzések**

A DoesNotExist kivétel a nem létező adatok kezelésére szolgál.

A metódusok kivételkezelést használnak, hogy a hibák könnyen diagnosztizálhatók legyenek.

Az ISO 8601 formátum biztosítja a dátumok szabványos megjelenítését.