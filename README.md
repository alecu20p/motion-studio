# Motion Studio · v0.1.0

Editor HTML per foto, video e motion graphics. Repository privato; nessun upload di media.

## Avvio locale

```sh
git clone https://github.com/alecu20p/motion-studio.git
cd motion-studio
python3 -m http.server 8080 --bind 127.0.0.1
```

Apri http://localhost:8080. Per iPhone usare un hosting HTTPS autenticato o un server di sviluppo sulla propria rete fidata. Non attivare GitHub Pages pubblicamente se l'editor deve rimanere privato.

## Funzioni

- Import locale di una foto o un video (formati decodificabili dal browser).
- Formati 9:16, 16:9, 1:1, 4:5.
- Zoom, pan, particelle, neve, anelli e cubo 3D, testi animati.
- Timeline con play, pausa, seek e durata 1–60 secondi.
- Export PNG e video a 30 fps richiesti tramite Canvas/MediaRecorder. MP4 o WebM secondo il browser; il video esportato non include audio. Rendering in tempo reale, mantenere la scheda visibile.

## Dipendenze e limiti

Three.js 0.170.0 via jsDelivr; serve accesso Internet per il modulo. Fallback Canvas 2D per particelle e neve quando WebGL non è disponibile. I media selezionati restano nel browser (object URL). Nessun backend, account o telemetria applicativa. Per isolamento totale dal CDN, distribuire localmente il modulo Three.js e le relative licenze.

MVP: una sola sorgente media, tre livelli fissi, niente keyframe personalizzati, salvataggio progetti o audio. I codec e le prestazioni dipendono dal dispositivo. Il browser va verificato sul dispositivo prima di considerare l'export stabile.
