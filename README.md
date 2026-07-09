*Read this in [English](README.en.md).*

# Wilayah Regional Indonesia API

API statis (JSON) berisi data wilayah administratif Indonesia, mulai dari provinsi, kabupaten/kota, kecamatan, hingga desa/kelurahan. Data dihasilkan dari file CSV mentah (`provinces.csv`, `regencies.csv`, `districts.csv`, `villages.csv`) lalu di-build menjadi kumpulan file JSON statis yang di-hosting lewat GitHub Pages — jadi tidak perlu server backend untuk mengaksesnya.

Base URL: `https://muhammadalief19.github.io/api-wilayah-indo`

## Daftar Endpoint

### 1. Provinsi

Mengembalikan seluruh provinsi yang ada di Indonesia.

```
GET /provinces.json
```

Contoh respons:

```json
[
  { "id": 31, "value": "DKI Jakarta" },
  { "id": 32, "value": "Jawa Barat" }
]
```

### 2. Kabupaten/Kota

Mengembalikan daftar kabupaten/kota berdasarkan `province_id`.

```
GET /<province_id>/regencies.json
```

Contoh: [`/32/regencies.json`](https://muhammadalief19.github.io/api-wilayah-indo/32/regencies.json)

```json
[
  { "id": 3201, "province_id": 32, "type": "Kabupaten", "value": "Bogor" },
  { "id": 3271, "province_id": 32, "type": "Kota", "value": "Kota Bogor" }
]
```

### 3. Kecamatan

Mengembalikan daftar kecamatan berdasarkan `province_id` dan `regency_id`.

```
GET /<province_id>/<regency_id>/district.json
```

Contoh: [`/32/3201/district.json`](https://muhammadalief19.github.io/api-wilayah-indo/32/3201/district.json)

```json
[
  { "id": 320101, "province_id": 32, "regency_id": 3201, "value": "Cibinong" },
  { "id": 320107, "province_id": 32, "regency_id": 3201, "value": "Cileungsi" }
]
```

### 4. Desa/Kelurahan

Mengembalikan daftar desa/kelurahan beserta kode pos, berdasarkan `province_id`, `regency_id`, dan `district_id`.

```
GET /<province_id>/<regency_id>/<district_id>/subdistrict.json
```

Contoh: [`/32/3201/320101/subdistrict.json`](https://muhammadalief19.github.io/api-wilayah-indo/32/3201/320101/subdistrict.json)

```json
[
  { "id": 320101, "province_id": 32, "regency_id": 3201, "district_id": 320101, "value": "Nanggewer", "postal_code": "16912" },
  { "id": 320101, "province_id": 32, "regency_id": 3201, "district_id": 320101, "value": "Pakansari", "postal_code": "16915" }
]
```

## Cara Pakai

Cukup panggil endpoint di atas dengan HTTP GET biasa (fetch, axios, curl, dsb). Tidak ada autentikasi atau rate limit karena file yang diakses murni statis.

Contoh dengan `fetch`:

```js
const res = await fetch("https://muhammadalief19.github.io/api-wilayah-indo/provinces.json");
const provinces = await res.json();
```

## Build dari Sumber

Data JSON di folder `dist/` dihasilkan otomatis dari file CSV di root project lewat `index.js`, lalu di-deploy ke GitHub Pages menggunakan `gh-pages`.

```bash
node index.js       # generate folder dist/ dari CSV
npm run deploy       # publish dist/ ke GitHub Pages
```

## Catatan

- Ganti `<province_id>`, `<regency_id>`, dan `<district_id>` dengan ID wilayah yang sesuai — ID ini bisa didapat dari respons endpoint level di atasnya.
- Setiap ID bersifat unik per level wilayah.
- Karena semua respons berupa file statis, pastikan aplikasi kamu menangani kasus 404 saat ID yang diminta tidak ditemukan.

## Kontribusi & Masalah

Menemukan data yang salah atau ingin request fitur? Silakan buka issue di [repository ini](https://github.com/muhammadalief19/api-wilayah-indo/issues).
