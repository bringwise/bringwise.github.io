# Lesson catalogs (Bewise)

| File | Read by | Note |
|---|---|---|
| `catalog.json` | old builds | unchanged |
| `catalog_v3.json` | current app | **Max 1.85 MB.** Android keeps this file in ONE AsyncStorage row (2 MB limit). Over the limit the app cannot read its saved data back, including reading progress. |
| `v4/index.json` + `v4/course/<id>.json` | next app build | index = courses + lessons without cards; one content file per course, fetched on demand |

`img/` is shared. Never rename or delete a published image.
