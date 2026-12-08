# Cape Verde — OpenStreetMap places and cities

The named places and the cities of **Cape Verde** (CV), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 3,416 places in 1 part(s) of this repository
- 762 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **2 cities**, **27 towns** and 733 smaller settlements, 762 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Mindelo | city | 16.8873 | -24.9864 |
| Praia | city | 14.9163 | -23.5095 |
| Achada Monte | town | 15.2340 | -23.6447 |
| Assomada (Santa Catarina) | town | 15.0976 | -23.6669 |
| Calheta | town | 15.2292 | -23.2112 |
| Calheta de São Miguel | town | 15.1842 | -23.5915 |
| Cidade das Pombas | town | 17.1485 | -25.0142 |
| Cidade do Maio | town | 15.1375 | -23.2113 |
| Coculi | town | 17.1654 | -25.0982 |
| Espargos | town | 16.7578 | -22.9431 |
| Furna | town | 14.8877 | -24.6806 |
| João Teves | town | 15.0671 | -23.5892 |
| Mosteiros | town | 15.0347 | -24.3277 |
| Nova Sintra | town | 14.8711 | -24.6957 |
| Palmeira | town | 16.7585 | -22.9811 |
| Pedra Badejo | town | 15.1372 | -23.5316 |
| Ponta do Sol | town | 17.2013 | -25.0910 |
| Porto Novo | town | 17.0190 | -25.0653 |
| Ribeira Brava | town | 16.6157 | -24.2982 |
| Ribeira das Patas | town | 17.0441 | -25.2125 |
| Ribeira Grande | town | 17.1834 | -25.0644 |
| Ribeira Grande de Santiago (Cidade Velha) | town | 14.9153 | -23.6054 |
| Ribeira Grande de Santiago (Cidade Velha) | town | 14.9159 | -23.6048 |
| Sal Rei | town | 16.1760 | -22.9170 |
| Santa Maria | town | 16.5987 | -22.9050 |
| São Domingos | town | 15.0269 | -23.5614 |
| São Filipe | town | 14.8953 | -24.4969 |
| Tarrafal | town | 15.2784 | -23.7523 |
| Tarrafal | town | 16.5665 | -24.3568 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
