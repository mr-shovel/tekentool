# tekentool
Een handig tooltje om foto's na te tekenen

## Overtrekvel (`tracing-sheet.html`)
Maakt van een foto een PDF om over te trekken: een lijntekening op ware grootte, de foto met lijnen en een toonwaardenkaart.

1. **Foto:** kies een foto. De pagina zoekt meteen de gezichten, want die zijn nodig om erop te kunnen inzoomen.
2. **Uitsnede:** kies het formaat van je schilderij, zoom in op de gezichten en haal eventueel de achtergrond weg. Klopt de achtergrond niet helemaal, dan werk je hem bij met "Bring back" en "Cut away".
3. **Tekening:** pas na "Make drawing" worden lijnen en toonwaarden gemaakt, alleen van wat er op het vel staat. Daarna kun je lijnen weggummen of bijtekenen.
4. **Details:** klik met "Detail square" op een plek om er een vierkant omheen te zetten. Slepen verplaatst het, een hoek maakt het groter of kleiner, en Shift+klik zet een vierkant binnen een ander. Deze stukken komen op 2x het formaat van je schilderij op een eigen pagina.
5. **PDF:** tot en met A3 komt de tekening op een vel, op A4 of A3. Alleen grotere tekeningen worden verdeeld. Print altijd op 100%.

- **Advies:** de pagina meet de gezichten en laat per formaat zien of ze groot genoeg zijn om te schilderen. De grenzen zijn vuistregels, zie `FACE_GOOD` en `FACE_LOOSE` in de code.
- **Lijnen:** elke lijn krijgt een rang.
  - Gezicht: MediaPipe voor ogen, neus, mond en kaak. Een bril wordt gezocht als donkere, gesloten ring rond beide ogen.
  - Handen en andere huid: de huidskleur komt uit het gezicht op dezelfde foto. Daarbinnen zoekt de pagina smalle donkere lijnen, zoals tussen vingers.
  - Kleding: lange, duidelijke randen op grove schaal, zodat de structuur van de stof wegvalt. Plooien zijn dunner en grijs.
  - Ligt een gezicht te schuin, dan tekent hij alleen de lijnen die hij ziet.
- **Privacy:** alles draait in de browser. De foto wordt niet verstuurd.

Bibliotheken via jsDelivr: Bootstrap, pdf-lib en @vladmandic/human (ongeveer 6 MB, alleen voor gezichten en achtergrond). De modellen voor gezichtspunten en achtergrond staan in `models/`.

# TODO
- scherpe hoeken bij verbinden punten
- inzoomen op het gebied waar de markers staan
- logo neerzetten als er nog niks is geupload