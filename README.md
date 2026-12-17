# Motion Studio · v0.2.0

Editor HTML/Three.js per composizioni animate, accessibile su [GitHub Pages](https://alecu20p.github.io/motion-studio/).

## Come iniziare

1. Apri la pagina: il template promozionale StrimiX contiene cinque scene.
2. Seleziona "03 · Reveal" e importa uno screenshot o video reale.
3. Premi "Applica media alle scene con telefono" per riutilizzarlo nelle scene 3 e 4.
4. Personalizza le scene e premi Inizio, poi Play.
5. Esporta PNG o video.

## Funzioni

- Scene aggiungibili, duplicabili, riordinabili, con durata e dissolvenze.
- Titolo, testo in evidenza e sottotitolo animati indipendentemente dal movimento del media.
- Smartphone tridimensionale con texture foto/video (Three.js 0.170.0), fallback Canvas 2D.
- Keyframe iniziale/finale per posizione, scala e rotazione del media.
- Onde sonore decorative, particelle, neve, orbite neon.
- Formati 9:16, 16:9, 1:1, 4:5; export video a 30 o 60 fps richiesti.
- Salvataggio/caricamento JSON del progetto. I media non sono inclusi e vanno ricollegati per nome.
- [Editor singolo originale](single.html) mantenuto separatamente.

## Privacy e limiti

Il sito e il repository sono pubblici; i file selezionati restano nel browser tramite object URL. Non c'è un backend né un upload dei media. Il modulo Three.js è caricato da jsDelivr.
Video MP4 o WebM secondo il browser, senza audio, con rendering in tempo reale; i fotogrammi effettivi dipendono dal dispositivo. Tenere la scheda visibile. Non è un renderer frame-perfect: la sincronizzazione durante dissolvenze tra scene che condividono lo stesso video non è indipendente. I livelli sono fissi (media, effetti, testi); non è ancora una timeline arbitraria a tracce multiple. La verifica su Safari/iPhone è necessaria.
