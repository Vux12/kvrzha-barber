# ✂ Kvrzha Berber – Zakazivanje termina

## Struktura projekta

```
├── index.html    ← Frontend (otvori u browseru)
└── server.js     ← Backend API (Node.js)
```

---

## Pokretanje Backend-a

### 1. Instaliraj Node.js (ako nemaš)
Preuzmi sa https://nodejs.org

### 2. Instaliraj zavisnosti
```bash
npm init -y
npm install express cors uuid
```

### 3. Pokreni server
```bash
node server.js
```

Server će raditi na: **http://localhost:3001**

---

## Pokretanje Frontend-a

Otvori `index.html` u browseru (Chrome, Firefox, Edge...).

> ⚠️ **Napomena:** Frontend traži backend na `http://localhost:3001`. Pokreni backend pre otvaranja stranice.

---

## API Endpointi

| Metod | URL | Opis |
|-------|-----|------|
| `GET` | `/api/slots?date=YYYY-MM-DD` | Zauzeti termini za datum |
| `POST` | `/api/book` | Zakazivanje novog termina |
| `GET` | `/api/appointments` | Lista svih termina |
| `DELETE` | `/api/appointments/:id` | Otkazivanje termina |
| `GET` | `/api/health` | Status servera |

---

## Produkcija

Za produkcijsku upotrebu preporučujemo:
- **Baza podataka**: SQLite (npm install better-sqlite3) ili PostgreSQL
- **Deploy**: Railway, Render, ili VPS
- **Autentifikacija**: JWT za admin panel
- Promeni `API_URL` u `index.html` na URL deployovanog backend-a
