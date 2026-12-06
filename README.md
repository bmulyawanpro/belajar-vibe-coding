# agentic-learning

Backend sederhana: **Bun + ElysiaJS + Drizzle ORM + MySQL**.

## Prasyarat
- [Bun](https://bun.sh)
- MySQL yang sedang berjalan, dengan database kosong yang sudah dibuat (mis. `agentic_learning`)

## Setup
```bash
bun install
cp .env.example .env   # lalu isi DATABASE_URL sesuai MySQL kamu
bun run db:migrate     # membuat tabel
```

## Menjalankan
```bash
bun run dev    # development (watch / hot reload)
bun run start  # biasa
```

Server berjalan di `http://localhost:3000` (ubah lewat `PORT`).

## Endpoint
| Method | Path         | Keterangan        |
| ------ | ------------ | ----------------- |
| GET    | `/health`    | Health check      |
| GET    | `/users`     | Daftar user       |
| GET    | `/users/:id` | Detail user       |
| POST   | `/users`     | Buat user         |
| PUT    | `/users/:id` | Update user       |
| DELETE | `/users/:id` | Hapus user        |

Body POST/PUT: `{ "name": "Budi", "email": "budi@example.com" }`

## Migration
Setelah mengubah `src/db/schema.ts`:
```bash
bun run db:generate
bun run db:migrate
```
