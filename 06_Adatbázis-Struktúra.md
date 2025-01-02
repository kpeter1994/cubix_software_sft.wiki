Az alábbi dokumentáció a portfóliókezelő alkalmazás SQLite adatbázisának struktúráját és relációit részletezi. 
Az adatbázis három táblából áll: Users, Portfolios, és Shares.

# 1. Táblák Struktúrája
## 1.1 Users (Felhasználók)
A `Users` tábla tárolja a regisztrált felhasználók adatait.
### Oszlopok:

* `id` (INTEGER): Egyedi azonosító, elsődleges kulcs.
* `username` (TEXT): A felhasználó egyedi neve.
* `password `(TEXT): Titkosított jelszó.
* `name`(VARCHAR): A felhasználó teljes neve.


`id |  username  |    password   |   name`

`1  |  john_doe  | hashed_value1 | John Doe`

`2  | jane_smith | hashed_value2 | Jane Smith`

## 1.2 Portfolios (Portfóliók)
A Portfolios tábla egy felhasználóhoz tartozó portfóliókat tárolja.
### Oszlopok:

* `id` (INTEGER): Egyedi azonosító, elsődleges kulcs.
* `user_id` (INTEGER): Kapcsolat a Users tábla id oszlopával (idegen kulcs).
* `created_at` (TIMESTAMP): A portfólió létrehozásának dátuma és időpontja.
* `name` (TEXT): A portfólió neve.
* `description` (TEXT): A portfólió leírása.


Példa adatok:

`id | user_id |    created_at    |     name     | description`

`1  |    1    | 2025-01-02 10:00 | My Portfolio | Tech stocks`

`2  |    2    | 2025-01-03 11:30 | Growth Fund  | High-risk shares`

## 1.3 Shares (Részvények)
A Shares tábla a portfóliókhoz hozzáadott részvények adatait tárolja.
### Oszlopok:

* `id` (INTEGER): Egyedi azonosító, elsődleges kulcs.
* `portfolio_id `(INTEGER): Kapcsolat a Portfolios tábla id oszlopával (idegen kulcs).
* `share_id` (VARCHAR): A részvény azonosítója (pl. tőzsdei ticker).
* `cost_value` (REAL): A részvény bekerülési értéke.
* `quantity` (INTEGER): A részvény darabszáma.
* `date` (DATE): A részvény hozzáadásának dátuma.

Példa adatok:

` id | portfolio_id | share_id | cost_value | quantity |    date`

`  1 |       1      |   AAPL   |   150.50   |     10   | 2025-01-02`

`  2 |       1      |   TSLA   |   200.00   |     5    | 2025-01-03`

# 2. Relációk
* Users ↔ Portfolios:
Egy felhasználó több portfólióval is rendelkezhet. Az összekapcsolást az Portfolios.user_id és Users.id biztosítja.

* Portfolios ↔ Shares:
Egy portfólió több részvényt is tartalmazhat. Az összekapcsolást az Shares.portfolio_id és Portfolios.id biztosítja.
