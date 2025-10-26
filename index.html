Aby uruchomić ten projekt w lokalnym środowisku, wykonaj poniższe kroki krok po kroku.

## 🔧 Wymagania wstępne
Zanim zaczniesz, upewnij się, że masz zainstalowane:
- **Node.js (>=18)** i **npm** lub **yarn**
- **Docker Desktop** (jeśli chcesz używać bazy danych PostgreSQL w kontenerze)
- **Git** (opcjonalnie, do zarządzania repozytorium)

---

## 🧩 Krok 1 — Skonfiguruj frontend

1. W terminalu:
   ```bash
   mkdir frontend
   cd frontend
   npm create vite@latest . -- --template react
   npm install
   ```
2. Zainstaluj Tailwind CSS:
   ```bash
   npm install -D tailwindcss postcss autoprefixer
   npx tailwindcss init -p
   ```
3. W pliku `tailwind.config.js` dodaj ścieżki:
   ```js
   export default {
     content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
     theme: { extend: {} },
     plugins: [],
   }
   ```
4. W pliku `src/index.css` wklej:
   ```css
   @tailwind base;
   @tailwind components;
   @tailwind utilities;
   ```
5. Usuń domyślny kod w `App.jsx` i wklej zawartość prototypu z kanwy.
6. Uruchom frontend:
   ```bash
   npm run dev
   ```
7. Otwórz przeglądarkę: [http://localhost:5173](http://localhost:5173)

---

## ⚙️ Krok 2 — Skonfiguruj backend

1. Wróć do katalogu głównego projektu i utwórz folder `backend/`.
2. Skopiuj pliki backendu z kanwy (`Dockerfile`, `docker-compose.yml`, `src/`, `prisma/`, `package.json`, `.env.example`).
3. Zduplikuj plik `.env.example` i zmień nazwę na `.env`:
   ```bash
   cp .env.example .env
   ```
4. Uruchom backend (z Dockerem):
   ```bash
   docker-compose up --build
   ```
5. Po uruchomieniu wejdź do kontenera i wykonaj migracje:
   ```bash
   docker exec -it <nazwa_kontenera_backend> bash
   npx prisma migrate deploy
   node src/seed.js
   ```
6. API backendu będzie dostępne pod adresem: [http://localhost:4000/api/products](http://localhost:4000/api/products)

---

## 💳 Krok 3 — Integracja frontu z backendem

W pliku `src/App.jsx` (frontend) możesz zmienić zapytania z lokalnych danych na API:
```js
useEffect(() => {
  fetch('http://localhost:4000/api/products')
    .then(res => res.json())
    .then(data => setProducts(data));
}, []);
```

---

## 🚀 Krok 4 — Podgląd działania
Po uruchomieniu obu części:
- **Frontend:** [http://localhost:5173](http://localhost:5173)
- **Backend API:** [http://localhost:4000](http://localhost:4000)

---

## 🧱 Krok 5 — Deploy (opcjonalnie)

- **Frontend (Vercel):** zrób `npm run build` → dodaj repo na GitHub → połącz z Vercel.
- **Backend (Render / Railway / Fly.io):** użyj `Dockerfile` i ustaw zmienne środowiskowe (`DATABASE_URL`, `STRIPE_SECRET_KEY`).

---

Po wykonaniu tych kroków otrzymasz w pełni działający lokalny sklep z częściami samochodowymi — z frontem React + Tailwind oraz backendem Express + PostgreSQL + Stripe.
