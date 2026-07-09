*Read this in [Bahasa Indonesia](README.md).*

# Wilayah Regional Indonesia API

A static (JSON) API providing Indonesian administrative region data — provinces, regencies/cities, districts, and villages/sub-districts. The data is generated from raw CSV files (`provinces.csv`, `regencies.csv`, `districts.csv`, `villages.csv`) and built into a set of static JSON files hosted on GitHub Pages, so no backend server is required to consume it.

Base URL: `https://muhammadalief19.github.io/api-wilayah-indo`

## Endpoints

### 1. Provinces

Returns every province in Indonesia.

```
GET /provinces.json
```

Example response:

```json
[
  { "id": 31, "value": "DKI Jakarta" },
  { "id": 32, "value": "Jawa Barat" }
]
```

### 2. Regencies / Cities

Returns the list of regencies/cities for a given `province_id`.

```
GET /<province_id>/regencies.json
```

Example: [`/32/regencies.json`](https://muhammadalief19.github.io/api-wilayah-indo/32/regencies.json)

```json
[
  { "id": 3201, "province_id": 32, "type": "Kabupaten", "value": "Bogor" },
  { "id": 3271, "province_id": 32, "type": "Kota", "value": "Kota Bogor" }
]
```

### 3. Districts

Returns the list of districts for a given `province_id` and `regency_id`.

```
GET /<province_id>/<regency_id>/district.json
```

Example: [`/32/3201/district.json`](https://muhammadalief19.github.io/api-wilayah-indo/32/3201/district.json)

```json
[
  { "id": 320101, "province_id": 32, "regency_id": 3201, "value": "Cibinong" },
  { "id": 320107, "province_id": 32, "regency_id": 3201, "value": "Cileungsi" }
]
```

### 4. Villages / Sub-districts

Returns the list of villages/sub-districts, including postal code, for a given `province_id`, `regency_id`, and `district_id`.

```
GET /<province_id>/<regency_id>/<district_id>/subdistrict.json
```

Example: [`/32/3201/320101/subdistrict.json`](https://muhammadalief19.github.io/api-wilayah-indo/32/3201/320101/subdistrict.json)

```json
[
  { "id": 320101, "province_id": 32, "regency_id": 3201, "district_id": 320101, "value": "Nanggewer", "postal_code": "16912" },
  { "id": 320101, "province_id": 32, "regency_id": 3201, "district_id": 320101, "value": "Pakansari", "postal_code": "16915" }
]
```

## Usage

Just call the endpoints above with a regular HTTP GET (fetch, axios, curl, etc). There's no authentication or rate limiting since everything served is a static file.

Example with `fetch`:

```js
const res = await fetch("https://muhammadalief19.github.io/api-wilayah-indo/provinces.json");
const provinces = await res.json();
```

## Building From Source

The JSON files in `dist/` are generated from the CSV files at the project root via `index.js`, then deployed to GitHub Pages with `gh-pages`.

```bash
node index.js       # generate the dist/ folder from the CSV files
npm run deploy       # publish dist/ to GitHub Pages
```

## Notes

- Replace `<province_id>`, `<regency_id>`, and `<district_id>` with actual region IDs — these can be obtained from the response of the parent-level endpoint.
- Each ID is unique within its administrative level.
- Since every response is a static file, make sure your application handles 404s for IDs that don't exist.

## Contributing & Issues

Found incorrect data or have a feature request? Please open an issue on [this repository](https://github.com/muhammadalief19/api-wilayah-indo/issues).
