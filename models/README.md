# Modellen

Beide modellen zijn van Google MediaPipe (Apache 2.0), omgezet naar TensorFlow.js en overgenomen uit [vladmandic/human-models](https://github.com/vladmandic/human-models).

- `selfie`: Selfie Segmentation, haalt de achtergrond weg.
- `facemesh-attention`: Face Mesh met aparte aandacht voor ogen en lippen. Het standaardmodel van `@vladmandic/human` (3.3.6) in combinatie met het irismodel gaf het rechteroog van de persoon gespiegeld terug.
