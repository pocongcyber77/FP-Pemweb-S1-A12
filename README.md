<<<<<<< HEAD
# Final Project Website Programming 2025 - WordIT

This is the backend repository for WordIT. A Website where you can play, learn, and having fun at the same time.

## How To Start

1. Make sure you have `Bun` installed. [Bun Website](https://bun.com/)

2. Install the dependencies
```bash
bun install
```

3. Create an env file. For development, name it `.env.development`
```conf
POSTGRES_USER=""       # Hanya gunakan huruf kecil, angka, dan simbol underscore
POSTGRES_PASSWORD=""
POSTGRES_HOST="localhost"
POSTGRES_PORT="5432"
POSTGRES_NAME=""   # Hanya gunakan huruf kecil, angka, dan simbol _ atau -

DATABASE_URL="postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@${POSTGRES_HOST}:${POSTGRES_PORT}/${POSTGRES_NAME}?schema=public"

JWT_ACCESS_SECRET=""

HOST="localhost"
PORT="4000"
BASE_URL="http://${HOST}:${PORT}"

NODE_ENV="development"
```

4. Create your database on docker
```bash
bun docker:up:dev
```

5. Migrate the `Prisma Schema` to your database
```bash
bun migrate:dev
```

6. Fill your database with dummy data
```bash
bun seed:dev
```

7. Run the project
```bash
bun start:dev
```

## How to Dev

- Please follow the current project format

- There are 2 ways to use validation. First, you can use `validateBody` middleware to validate and rewrite your req.body
```ts
.post(
  '/register',
  validateBody({
    schema: RegisterSchema,
    file_fields: [{ name: 'profile_picture', maxCount: 1 }], // If your req has file field, register the field name like the example on the left. Otherwise, you can remove this entire line
  }),
  async (
    request: Request<{}, {}, IRegister>, // Fill the 3rd spot on Request type generic so your req.body can have the format you want
    response: Response,
    next: NextFunction,
  ) => {
    /* controller logic here... */
  })
```

- Second, you can use `AdditionalValidation.validate` function to validate other thing such as `req.params` or `req.query`
```ts
// Since Pagination query has default value of page and perPage, you can still access query.page and query.perPage eventhough they're not assigned in request.query
const query = AdditionalValidation.validate(
  UserPaginationQuerySchema,
  request.query,
);
```

- Before commiting your work, check your code format
```bash
bun lint
```

- To run a quick fix on your code, run
```bash
bun lint:fix
```

- If you've just create a new prisma model, please create a dummy data in a file and name it using format `[name].data.csv`. Then update the `seeder.ts`

## Folder & Files Explanation

- Check pagination example on `user` module
=======
# Counting Dots Game

**Final Project Pemrograman Website 2025**

Sebuah game edukatif berbasis web yang menggabungkan ketangkasan dan kemampuan matematika dasar. Player harus mengklik balon yang berisi angka dan menjatuhkannya ke gerbong kereta yang sesuai untuk menyelesaikan setiap level.

## 📋 Informasi Project

### Repository
- **Nama Project**: Counting Dots Game
- **Tipe**: Web Game Application
- **Framework**: React 19.2.0 dengan TypeScript
- **Build Tool**: Vite 7.2.4
- **Backend**: Express.js (Node.js)

### Konsep Game

Game ini adalah **game edukatif** yang bertujuan untuk melatih kemampuan pemain dalam:
- Mengenali dan mencocokkan angka
- Koordinasi mata-tangan (eye-hand coordination)
- Kecepatan reaksi dan akurasi
- Problem solving sederhana

### Tujuan Project

1. **Tujuan Edukasi**: Meningkatkan kemampuan numerik dan konsentrasi pemain
2. **Tujuan Teknis**: 
   - Mengimplementasikan full-stack web application (Frontend + Backend)
   - Menggunakan teknologi modern web development (React, TypeScript, Vite)
   - Membuat game interaktif dengan animasi dan physics simulation
   - Integrasi RESTful API antara frontend dan backend

### Cara Bermain

1. **Memulai Game**: Klik tombol "Start Game" di halaman utama
2. **Gameplay**: 
   - Balon dengan angka akan muncul dari kanan layar
   - Klik balon untuk menjatuhkan angka tersebut
   - Angka akan jatuh dengan efek gravitasi
   - Tujuannya adalah memasukkan angka yang tepat ke gerbong yang sesuai:
     - Gerbong 1 harus mendapat angka **1**
     - Gerbong 2 harus mendapat angka **2**
     - Gerbong 3 harus mendapat angka **3**
     - Dan seterusnya...
3. **Menyelesaikan Level**: 
   - Semua gerbong harus terisi minimal **1 angka yang benar**
   - Waktu tersedia: **60 detik** per level
   - Jika waktu habis, level akan diulang
4. **Level System**: 
   - Level 1: 1 gerbong
   - Level 2: 2 gerbong
   - Level 3: 3 gerbong
   - Dan seterusnya...

### Fitur

- ✅ **Level Progression**: Semakin tinggi level, semakin banyak gerbong yang harus diisi
- ✅ **Timer**: Batas waktu 60 detik per level
- ✅ **Pause/Resume**: Tombol untuk pause dan resume game
- ✅ **Fisika Realistis**: Efek gravitasi pada angka yang jatuh
- ✅ **Animasi**: Animasi smooth untuk balon, kereta, dan angka jatuh
- ✅ **Responsif**: UI yang responsif untuk berbagai ukuran layar
- ✅ **Backend Integration**: API untuk generate angka balon dan tracking play count

## 🛠️ Tech Stack

### Frontend
- **React.js 19.2.0** - UI Library
- **Vite 7.2.4** - Build Tool & Dev Server
- **Babel** - JavaScript Compiler
- **TypeScript 5.9.3** - Type Safety

### Backend
- **Node.js** - Runtime Environment
- **Express.js** - Web Framework

## 📦 Instalasi

### Prerequisites
- Node.js (versi 18+)
- npm

### Quick Start

```bash
# 1. Clone repository
git clone https://github.com/pocongcyber77/FP-Pemweb-S1-A12.git
cd FP-Pemweb-S1-A12

# 2. Install Vite
npm install -D vite@^7.2.4

# 3. Install TypeScript
npm install -D typescript@~5.9.3

# 4. Install Babel
npm install -D vite-plugin-babel@^1.3.2 babel-plugin-react-compiler@^1.0.0

# 5. Install React.js dan dependencies lainnya
npm install

# 6. Setup backend
cd backend
npm install express cors

# 7. Jalankan backend (Terminal 1)
node server.js

# 8. Jalankan frontend (Terminal 2 - buka terminal baru)
cd ..
npm run dev
```

**Akses aplikasi:**
- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:4000`

**Build untuk production:**
```bash
npm run build
npm run preview
```

## 📁 Struktur Project

```
FP-PEMWEB/
├── backend/
│   └── server.js          # Express.js server
├── src/
│   ├── components/        # React components
│   │   ├── Balloon.tsx   # Komponen balon
│   │   ├── Train.tsx     # Komponen kereta
│   │   ├── Wagon.tsx     # Komponen gerbong
│   │   ├── PauseButton.tsx
│   │   └── ExitButton.tsx
│   ├── pages/            # Halaman aplikasi
│   │   ├── HomePage.tsx  # Halaman utama
│   │   └── GamePage.tsx  # Halaman game
│   ├── services/         # API services
│   │   └── api.ts        # API client
│   ├── types/            # TypeScript types
│   │   └── game.ts       # Game-related types
│   ├── assets/           # Images dan resources
│   ├── App.tsx           # Root component
│   ├── main.tsx          # Entry point
│   └── index.css         # Global styles
├── package.json          # Frontend dependencies
├── tsconfig.json         # TypeScript config
├── vite.config.ts        # Vite config
└── README.md             # Dokumentasi
```

## 🔌 API Endpoints

Backend menyediakan 2 endpoint:

### 1. GET `/api/balloons`
Generate array angka random untuk balon.

**Query Parameters:**
- `count` (number): Jumlah angka yang di-generate (default: 10)
- `max` (number): Angka maksimum (default: 10)

**Response:**
```json
{
  "values": [1, 3, 5, 2, 4, ...]
}
```

### 2. POST `/api/playcount`
Menyimpan data play count (tracking berapa kali game dimainkan).

**Request Body:**
```json
{
  "game": "counting-dots"
}
```

**Response:**
```json
{
  "ok": true,
  "playCount": 1
}
```

## 🎮 Cara Menggunakan

1. Pastikan backend server sudah berjalan di `http://localhost:4000`
2. Buka browser dan akses `http://localhost:5173`
3. Klik tombol "Start Game" untuk memulai
4. Klik balon untuk menjatuhkan angka
5. Pastikan angka jatuh ke gerbong yang sesuai
6. Lengkapi semua gerbong sebelum waktu habis!

## 🐛 Troubleshooting

### Backend tidak bisa diakses
- Pastikan backend server sudah berjalan di terminal terpisah
- Cek apakah port 4000 sudah digunakan oleh aplikasi lain
- Cek firewall settings jika ada

### Frontend tidak bisa connect ke backend
- Pastikan URL API di `src/services/api.ts` sesuai dengan URL backend
- Pastikan CORS sudah di-enable di backend
- Cek browser console untuk error detail

### Build error
- Pastikan semua dependencies sudah terinstall: `npm install`
- Hapus `node_modules` dan `package-lock.json`, lalu install ulang:
  ```bash
  rm -rf node_modules package-lock.json
  npm install
  ```

## 📝 Scripts Available

- `npm run dev` - Menjalankan development server
- `npm run build` - Build untuk production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## 👥 Kontributor

Dibuat untuk Final Project Pemrograman Website 2025.

## 📄 License

Project ini dibuat untuk keperluan akademik.

---

**Selamat Bermain! 🎮🎈🚂**
>>>>>>> 788e3598cd0036a31340241db78e4dda0c09ad29
