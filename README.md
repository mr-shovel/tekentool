# tekentool
Een handig tooltje om foto's na te tekenen

## Overtrekvel (`tracing-sheet.html`)
Maakt van een foto een PDF om over te trekken: een lijntekening op ware grootte, de foto met lijnen en een toonwaardenkaart.

- **Formaat:** kies het formaat van je schilderij en het papier in je printer. Past het niet op een vel, dan wordt de lijntekening over meer vellen verdeeld. Print altijd op 100%.
- **Advies:** de pagina meet de gezichten en laat per formaat zien of ze groot genoeg zijn om te schilderen. De grenzen zijn vuistregels, zie `FACE_GOOD` en `FACE_LOOSE` in de code.
- **Lijnen:** randdetectie voor de hele foto, MediaPipe voor ogen, neus, mond, kaak en schaduwrand. Ligt een gezicht te schuin, dan tekent hij alleen de randen die hij ziet.
- **Privacy:** alles draait in de browser. De foto wordt niet verstuurd.

Bibliotheken via jsDelivr: Bootstrap, pdf-lib en @vladmandic/human (ongeveer 6 MB, alleen voor gezichten).

# TODO
- scherpe hoeken bij verbinden punten
- inzoomen op het gebied waar de markers staan
- logo neerzetten als er nog niks is geupload