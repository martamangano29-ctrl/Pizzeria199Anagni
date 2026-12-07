# Modelli 3D della pagina iniziale

La giostra in home prova a caricare questi file. Se un file manca, il sito usa il modello costruito nel codice (nessun errore visibile per chi naviga).

| File                     | Cosa rappresenta            | Stile      |
|--------------------------|-----------------------------|------------|
| `pizza.glb`              | Pizza                       | realistico |
| `calzone.glb`            | Calzone                     | realistico |
| `bibita.glb`             | Bibita (es. birra alla spina) | realistico |
| `dolce.glb`              | Dolce (es. tiramisù)        | realistico |
| `pizza-componibile.glb`  | Base della pizza da comporre | cartoon    |

Indicazioni per i file:

- formato glTF binario (`.glb`), con texture incluse;
- peso consigliato sotto i 3 MB per file (meglio se compressi con Draco o Meshopt: in quel caso va aggiunto il relativo decoder nel codice);
- l'orientamento non è critico: il sito centra il modello, lo appoggia a terra e lo ridimensiona da solo;
- per `pizza-componibile.glb` basta la base (impasto e cornicione): gli ingredienti scelti nel compositore vengono aggiunti sopra dal sito.

Le dimensioni e l'inclinazione di ogni modello si cambiano nell'elenco `MODELS` all'inizio dello script 3D in `index.html`.
