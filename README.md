# tekentool
Een handig tooltje om foto's na te tekenen

## Overtrekvel (`tracing-sheet.html`)
Maakt van een foto een PDF om over te trekken: een lijntekening op ware grootte, de foto met lijnen en een toonwaardenkaart.

1. **Foto:** kies een foto. De pagina zoekt meteen de gezichten, want die zijn nodig om erop te kunnen inzoomen.
2. **Uitsnede:** kies het formaat van je schilderij, zoom in op de gezichten en haal eventueel de achtergrond weg. Klopt de achtergrond niet helemaal, dan werk je hem bij met "Bring back" en "Cut away".
3. **Tekening:** pas na "Make drawing" worden lijnen en toonwaarden gemaakt, alleen van wat er op het vel staat. Daarna kun je lijnen weggummen of bijtekenen.
4. **PDF:** kies het papier in je printer. Past de tekening niet op een vel, dan wordt hij over meer vellen verdeeld. Print altijd op 100%.

- **Advies:** de pagina meet de gezichten en laat per formaat zien of ze groot genoeg zijn om te schilderen. De grenzen zijn vuistregels, zie `FACE_GOOD` en `FACE_LOOSE` in de code.
- **Lijnen:** randdetectie voor de hele uitsnede, MediaPipe voor ogen, neus, mond, kaak en schaduwrand. Ligt een gezicht te schuin, dan tekent hij alleen de randen die hij ziet.
- **Privacy:** alles draait in de browser. De foto wordt niet verstuurd.

Bibliotheken via jsDelivr: Bootstrap, pdf-lib en @vladmandic/human (ongeveer 6 MB, alleen voor gezichten en achtergrond). Het achtergrondmodel staat in `models/`.

# TODO
- scherpe hoeken bij verbinden punten
- inzoomen op het gebied waar de markers staan
- logo neerzetten als er nog niks is geupload