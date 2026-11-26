# ski_terrain_maps

Pacchetti mappa offline dei comprensori sciistici per l'app SkiMask: terreno 3D (terrain-RGB
PMTiles), piste, impianti, ristori e rete per i percorsi.

Questo repo contiene solo le **release**; i file si generano con `publish_catalog.py` dal
progetto ski_terrain_db.

Catalogo (indirizzo fisso):
<https://github.com/simonelagger/ski_terrain_maps/releases/download/catalog-v1/catalog.json>

Ogni comprensorio è uno zip `<id>-<versione>-<sha8>.zip`, elencato nel catalogo con dimensione
e sha256.

## Licenze

Ogni zip contiene un `ATTRIBUTION.md` con le fonti di quel comprensorio.
- Dati derivati da OpenStreetMap (piste, impianti, ristori, copertura del suolo):
  © OpenStreetMap contributors, ODbL 1.0.
- Modelli del terreno:
  - DTM Regione Lombardia, Regione Piemonte, Regione Autonoma Valle d'Aosta, TINITALY (INGV): CC BY 4.0 / CC BY;
  - swissALTI3D: © swisstopo (OGD);
  - RGE ALTI: © IGN, Licence Ouverte 2.0;
  - Copernicus DEM GLO-30: © DLR/Airbus, programma Copernicus.
