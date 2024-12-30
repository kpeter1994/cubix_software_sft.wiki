A projekt során az egyes komponensek és funkciók tesztelése érdekében unit teszteket használtunk. A tesztek biztosítják, hogy a kódunk helyesen működjön, és a különböző komponensek megfelelően együttműködjenek. Az alábbiakban ismertetjük a projektben használt tesztelési megoldásokat.

# 1. Flask Alapú API Tesztelése
A Flask alkalmazásunk különböző végpontjainak tesztelésére unittest modult és a Flask beépített tesztelési funkcióit használtuk. Az API tesztelésében figyeltünk arra, hogy a megfelelő válaszokat kapjuk a felhasználói interakciók alapján, illetve hogy a hibakezelés is megfelelően működjön.

## Tesztelt API végpontok:
`POST /auth/register`: Regisztráció tesztelése

Tesztelés: Hiányos adatok, sikeres regisztráció.
Várható eredmény: Sikeres regisztráció, hibaüzenetek ha szükségesek.

`POST /auth/login:` Bejelentkezés tesztelése

Tesztelés: Hiányos adatok, sikeres bejelentkezés.
Várható eredmény: Sikeres bejelentkezés, hibás adatok esetén megfelelő hibaüzenet.

**Példa tesztkód:**
`class TestAuthRoutes(unittest.TestCase):`
    `def setUp(self):`
        `"""Tesztkörnyezet beállítása."""`
        `app = Flask(__name__)`
        `app.register_blueprint(auth, url_prefix="/auth")`
        `self.client = app.test_client()`

    `def test_register_missing_data(self):`
        `"""Regisztráció tesztelése hiányos adatokkal."""`
        `response = self.client.post("/auth/register", json={"username": "testuser"})`
        `self.assertEqual(response.status_code, 400)`
        `self.assertIn("Hiányzó felhasználónév vagy jelszó", response.json["error"])`

    `def test_register_successful(self):`
        `"""Sikeres regisztráció (mockolt controller)."""`
        `with unittest.mock.patch("controller.auth_controller.AuthController.register", return_value={"id": 1, "username": "testuser"}):`
            `response = self.client.post("/auth/register", json={"username": "testuser", "password": "testpass", "name": "Test User"})`
            `self.assertEqual(response.status_code, 201)`
            `self.assertEqual(response.json["username"], "testuser")`

# 2. Portfolio Controller Tesztelése
A PortfolioController osztály funkcióinak tesztelésére is mockolást alkalmaztunk. A mockolás lehetővé teszi, hogy izolált környezetben teszteljük a controller metódusokat anélkül, hogy az adatbázist valóban módosítanánk.

## Tesztelt funkciók:
create_portfolio: Portfólió létrehozása

Tesztelés: Új portfólió sikeres létrehozása.
Várható eredmény: Helyes válasz, portfólió létrehozása.
get_user_portfolios: A felhasználó összes portfóliójának lekérése

Tesztelés: A felhasználó portfólióinak lekérése.
Várható eredmény: A portfóliók helyes visszaadása.

Példa tesztkód:

`class TestPortfolioController(unittest.TestCase):`
    `@patch("model.portfolio.Portfolio.create_portfolio")`
    `@patch("model.share.Share.create_share")`
    `def test_create_portfolio(self, mock_create_share, mock_create_portfolio):`
        `mock_portfolio = MagicMock()`
        `mock_portfolio.id = 1`
        `mock_portfolio.user_id = 1`
        `mock_portfolio.created_at = datetime.now()`
        `mock_create_portfolio.return_value = mock_portfolio`

        `result = PortfolioController.create_portfolio(1, "Test Portfolio", "Test description")`

        `self.assertEqual(result["portfolio_id"], 1)`
        `self.assertEqual(result["user_id"], 1)`
        `self.assertIn("message", result)`
        `self.assertEqual(result["message"], "Portfólió sikeresen létrehozva!")`

# 3. Mockolás és Tesztelési Stratégiák
A tesztelés során a mockolás kulcsszerepet kapott, mivel így elkerülhetővé váltak az adatbázissal való közvetlen interakciók és más külső szolgáltatások. A mockolás során az osztályokat és metódusokat helyettesítettük előre meghatározott válaszokkal, így a tesztelt funkciók kizárólag a logika helyességére összpontosítottak.

# 4. Tesztelési Eszközök
unittest: A tesztelési keretrendszer, amely lehetővé tette az egyes funkciók, metódusok izolált tesztelését.
mock: A mock objektumok segítségével izolált tesztkörnyezetet hoztunk létre.
# 5. Futattás a CI/CD Pipelines-ban
A tesztek automatikusan futnak minden egyes push vagy pull request esetén a GitHub Actions segítségével. Ez biztosítja, hogy minden új változtatás előtti kód helyesen működjön és ne törjön meg semmilyen meglévő funkciót.

# 6. További Fejlesztés
A tesztelés folyamatosan bővül, és a jövőben további funkciók és edge case-ek is bekerülnek a tesztek közé, hogy még robosztusabbá váljon az alkalmazás.
