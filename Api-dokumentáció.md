# Auth API
## Regisztráció
### Endpoint: `POST /register`
Leírás: Új felhasználó regisztrációja.

Kérelem:
`{`
  `"username": "user123",`
  `"password": "password123",`
  `"name": "John Doe"`
`}`

**Válasz siker esetén:**
`{`
  `"message": "Regisztráció sikeres",`
  `"user_id": 1`
`}`

**Válasz hiba esetén:**
`{`
  `"error": "Hiányzó felhasználónév vagy jelszó"`
`}`

## Bejelentkezés
### Endpoint:` POST /login`
Leírás: Felhasználó bejelentkezése.

Kérelem:
`{`
  `"username": "user123",`
  `"password": "password123"`
`}`

Válasz:
`{`
  `"user_id": 1,`
  `"username": "user123",`
  `"token": "jwt_token"`
`}`

## Hitelesítés ellenőrzése
### Endpoint: `GET /verification`
Leírás: Ellenőrzi, hogy a felhasználó jogosult-e a hozzáférésre.

Fejlécek: **Authorization: Bearer jwt_token**

Válasz:
`{`
  `"message": "Hozzáférés engedélyezve",`
  `"user": {`
    `"user_id": 1,`
    `"username": "user123",`
    `"name": "John Doe"`
  `}`
`}`

***

# Stock API
## Árfolyam lekérése 
### Endpoint: `GET /history-price`
Leírás: Lekéri a megadott részvény történeti árfolyamadatait.

**Kérelem paraméterek:**

`stock_symbol` (string): A részvény szimbóluma (pl. `AAPL`).
`start` (date): Kezdő dátum (YYYY-MM-DD formátumban).
`end` (date): Záró dátum (YYYY-MM-DD formátumban).
**Válasz siker esetén:**
`{`
  `"symbol": "AAPL",`
  `"data": [`
    `{`
      `"x": "2024-12-01",`
      `"y": [180.5, 182.0, 179.0, 181.0]`
    `}`
  `]`
`}`

**Válasz hiba esetén:**
`{`
  `"error": "Nem található adat a megadott időszakra."`
`}`

## Portfólió létrehozása
### Endpoint: `POST /create-portfolio`
Leírás: Új portfólió létrehozása.

Kérelem:
`{`
  `"name": "Tech Stocks",`
  `"description": "Tech cégek részvényei"`
`}`
Válasz:
`{`
  `"message": "Portfólió sikeresen létrehozva",`
  `"portfolio_id": 1`
`}`
## Felhasználói portfóliók lekérése
### Endpoint: GET /get-user-portfolios
Leírás: A felhasználó összes portfóliójának lekérése.

Válasz:
`{`
  `"portfolios": [`
    `{`
      `"portfolio_id": 1,`
      `"name": "Tech Stocks",`
      `"description": "Tech cégek részvényei"`
    `}`
  `]`
`}`

## Részvények hozzáadása portfólióhoz
### Endpoint: `POST /add-shares-to-portfolio`
Leírás: Részvények hozzáadása a portfólióhoz.

Kérelem:
`{`
  `"portfolio_id": 1,`
  `"share_data": [`
    `{`
      `"symbol": "AAPL",`
      `"quantity": 10,`
      `"price": 180.5`
    `}`
  `]`
`}`
Válasz:
`{`
  `"message": "Részvény(ek) hozzáadva a portfólióhoz"`
`}`

## Részvények lekérése portfólióhoz
### Endpoint: `GET /get-shares-for-portfolio`
Leírás: Egy adott portfólió részvényeinek lekérése.

Kérelem paraméter:

portfolio_id (integer): A portfólió azonosítója.
Válasz:
`{`
  `"shares": [`
    `{`
      `"symbol": "AAPL",`
      `"quantity": 10,`
      `"price": 180.5`
    `}`
  `]`
`}`
## Portfólió törlése
### Endpoint: `DELETE /delete-portfolio`
Leírás: Egy adott portfólió törlése.

Kérelem paraméter:
`portfolio_id` (integer): A portfólió azonosítója.
Válasz:

`{`
  `"message": "Portfólió törölve"`
`}`
## Részvény törlése portfólióból
### Endpoint: `DELETE /delete-share-from-portfolio`
Leírás: Egy adott részvény törlése egy portfólióból.

Kérelem paraméterek:

`portfolio_id `(integer): A portfólió azonosítója.
`share_id` (integer): A részvény azonosítója.
Válasz:
`{`
  `"message": "Részvény törölve"`
`}`
## Portfólió visszadás 
### Endpoint: `GET /get-portfolio-details`
Leírás: Visszaadja a portfóliót, ami tartalmazza a részvény bekerülési értékét, az aktuális árfolyamát és a változást %-ban megadva.

Válasz:
`{`
	`"details": [`
		`{`
			`"change_percentage": 70.11,`
			`"cost_value": "150.25",`
			`"current_price": 255.58999633789062,`
			`"quantity": 10,`
			`"share_id": "AAPL"`
		`},`
		`{`
			`"change_percentage": 29.14,`
			`"cost_value": "150.25",`
			`"current_price": 194.0399932861328,`
			`"quantity": 10,`
			`"share_id": "GOOG"`
		`}`
	`],`
	`"portfolio_id": 4,`
	`"portfolio_name": "Teszt portfolio"`
`}`



## Részvény aktuális ár
### Endpoint: `GET /current-price`
Leírás: Lekérdezi megadott részvény árát

Válasz:
`{`
	`"current_price": 194.0399932861328,`
	`"stock_symbol": "GOOG"`
`}`

## Keresés név vagy symbol alapján
### Endpoint:`GET `/search`
Leírás: Lekérdezi a részvényt név vagy symbolum alapján, adatbázison keresztül

Válasz:
`{`
	`"currency": "USD",`
	`"market_price": 454.13,`
	`"name": "Tesla, Inc.",`
	`"sector": "Consumer Cyclical",`
	`"symbol": "TSLA"`
`}`