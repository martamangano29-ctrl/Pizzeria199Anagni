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
- peso consigliato sotto i 3 MB per file; i file compressi con Draco o Meshopt sono già supportati;
- l'orientamento non è critico: il sito centra il modello, lo appoggia a terra e lo ridimensiona da solo;
- per `pizza-componibile.glb` basta la base (impasto e cornicione): gli ingredienti scelti nel compositore vengono aggiunti sopra dal sito.

Le dimensioni e l'inclinazione di ogni modello si cambiano nell'elenco `MODELS` all'inizio dello script 3D in `index.html`.

## Come fare la scansione con il telefono

App gratuite: **Polycam**, **Luma AI** o **RealityScan** (iPhone e Android).

1. Piatto appena uscito, su un tavolo in una stanza ben illuminata, con luce diffusa e senza sole diretto né flash.
2. Tavolo neutro e opaco, intorno al piatto almeno mezzo metro libero.
3. Giratevi intorno al piatto lentamente, a passi piccoli, in tre giri: uno basso (quasi a livello del tavolo), uno a 45° e uno dall'alto. In tutto servono circa 80–150 foto.
4. Nell'app ritagliate via il tavolo e lasciate solo piatto e cibo (strumento "Crop" o "Ritaglia").
5. Esportate in **GLB** con qualità media (texture 2048 px): file più pesanti rallentano il sito sui telefoni.
6. Rinominate il file come nella tabella sopra e caricatelo in questa cartella (su GitHub: "Add file" → "Upload files").

Vetro e liquidi trasparenti (bicchieri, bottiglie) non vengono bene in scansione: per la bibita meglio una bottiglia o una lattina opaca, oppure tenere il modello costruito nel codice.

## Senza scansione: piatto ricostruito da una foto

Il calzone è costruito dalla foto `img/calzone-3d.webp` (ritagliata, con sfondo trasparente): il sito la "gonfia" in 3D seguendo la sagoma (funzione `buildFromPhoto` nello script 3D). Lo stesso metodo vale per altri piatti fotografati dall'alto, con luce uniforme e il piatto intero nell'inquadratura.
