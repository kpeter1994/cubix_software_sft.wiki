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

## Routek
### Auth Route
Az auth útvonalak a felhasználók hitelesítésére és regisztrációjára szolgálnak.

`Register (/register, POST)`

Célja: Új felhasználó regisztrálása.
Adatbevitel:
`username (str)`: Felhasználónév.

`password (str)`: Jelszó.
`name (str)`: Teljes név (opcionális).

Válasz:
Sikeres regisztráció esetén JSON objektum az új felhasználó adataival.
Hiba esetén megfelelő hibaüzenet és HTTP státuszkód.

***

`Login (/login, POST)`

**Célja:** Felhasználó beléptetése a rendszerbe.
Adatbevitel:

`username (str)`: Felhasználónév.

`password (str)`: Jelszó.

**Válasz:**
Sikeres bejelentkezés esetén a felhasználó hitelesítési tokenje.

***

`Verification (/verification, GET)`

**Célja:** Ellenőrizni, hogy a felhasználó hitelesítve van-e.
Hitelesítés szükséges: Igen.

**Válasz:**
Sikeres hitelesítés esetén a felhasználó adatai.

### Stock Route
A stock útvonalak részvényekkel és portfóliókezeléssel kapcsolatos műveleteket támogatnak.

`History Price (/history-price, GET)`

**Célja:**Egy részvény történeti áradatainak lekérése adott időszakra.

**Adatbevitel:**

`stock_symbol (str)`: A részvény szimbóluma (pl. AAPL).

`start (str)`: Kezdődátum (YYYY-MM-DD).

`end (str)`: Végdátum (YYYY-MM-DD).

**Válasz:**
Az adott időszakra vonatkozó gyertyatartó adatok.

***

`Create Portfolio (/create-portfolio, POST)`

**Célja:** Új portfólió létrehozása a felhasználó számára.

**Adatbevitel:**

`name (str):` Portfólió neve.

`description (str):` Portfólió leírása (opcionális).

**Válasz:**
Az új portfólió azonosítója.

***

**Get User Portfolios (/get-user-portfolios, GET)**

**Célja:**A felhasználó összes portfóliójának lekérdezése.

**Válasz:**
A felhasználó portfólióinak listája.

`Add Shares to Portfolio (/add-shares-to-portfolio, POST)`

**Célja:** Részvények hozzáadása egy adott portfólióhoz.

**Adatbevitel:**

`portfolio_id (int):` A portfólió azonosítója.

`share_data (list):` A részvények adatai (pl. részvény szimbólum és mennyiség).

***

`Get Shares for Portfolio (/get-shares-for-portfolio, GET)`

**Célja:** Egy adott portfólióhoz tartozó részvények lekérdezése.

**Adatbevitel:**

`portfolio_id (int)`: A portfólió azonosítója.

***

`Delete Portfolio (/delete-portfolio, DELETE)`

**Célja:** Egy portfólió törlése.

**Adatbevitel:**

`portfolio_id (int)`: A törlendő portfólió azonosítója.

***

`Delete Share from Portfolio (/delete-share-from-portfolio, DELETE)`

**Célja:** Egy részvény eltávolítása egy adott portfólióból.

**Adatbevitel:**

`portfolio_id (int)`: A portfólió azonosítója.

`share_id (int)`: A törlendő részvény azonosítója.

***

`Get Portfolio Details (/get-portfolio-details, GET)`

**Célja:** Egy adott portfólió részletes adatainak lekérdezése.

**Adatbevitel:**

`portfolio_id (int)`: A portfólió azonosítója.

***

`Current Price (/current-price, GET)`

**Célja:** Egy részvény aktuális árfolyamának lekérdezése.

**Adatbevitel:**

`stock_symbol (str)`: A részvény szimbóluma.

***

`Search Stock (/search, GET)`

**Célja:** Részvények keresése szöveges kifejezés alapján.

**Adatbevitel:**

`query (str):` Keresési kifejezés.

## .toml file

A pyproject.toml fájl egy szabványosított konfigurációs fájl, amelyet a Python-projektekhez használnak. Tartalmazza a projekt metaadatait, függőségeit és az építési folyamat specifikációját. Ebben az esetben a fájl a következő szekciókat tartalmazza:

### [build-system]
`requires`: Meghatározza, hogy a projekt építéséhez mely csomagok szükségesek.

`setuptools>=42`: A projekt építésére használt eszköz.

`wheel`: Szükséges a Python csomagolásának támogatásához.

`build-backend`: Az építési folyamatot a setuptools.build_meta kezeli.

### [project]
`name`: A projekt neve (portfolio).

`version`: A projekt aktuális verziója (0.1.0).

`description`: Rövid leírás a projektről (Portfolió).

`authors`: A projekt szerzőinek listája, névvel és e-mail címmel.

`dependencies`: A projekt által használt külső függőségek, például:

`flask`: A webes keretrendszer.

`bcrypt`: A jelszavak hashelésére.

`PyJWT`: JSON Web Token kezeléséhez.

`peewee`: Egy könnyű ORM az adatbázisok kezeléséhez.

`flask-cors`: CORS támogatás hozzáadására.

`yfinance`: Pénzügyi adatok lekérdezésére.

`pytest`: A tesztelési keretrendszer.

### [tool.setuptools]

`packages`: A projekt könyvtárai, amelyeket csomagként kell kezelni:

`db`: Adatbázis kezelés.

`model`: Az adatmodellek.

`routes`: Az API útvonalai.

`controller`: Az üzleti logikát kezelő kontrollerek.

`middleware`: Köztes rétegek, például autentikáció.