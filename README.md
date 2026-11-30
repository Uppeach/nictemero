# nictemero

Un giorno e una notte di musica generativa.

La musica non è registrata e non arriva da un server: nasce nel browser di chi ascolta, da nove device Max for Live della **Generative Series** di Uppeach (Turquoise, Cichli, Gyroscope, Telephasic, Basscadet, Chiastic, Vletrmx, Corsair, Amber Bus), tradotti dal codice gen~ a JavaScript. Il colore della pagina è il cielo di Roma in quel momento, calcolato dall'altezza del sole.

## Palinsesto (ora di Roma)

| Fascia | Ore | Tempo | Chi suona |
|---|---|---|---|
| alba | 05–10 | 60→72 BPM | Corsair, Turquoise, Telephasic rarefatto |
| giorno | 10–18 | 72→90 BPM | Turquoise, Basscadet in drone, Telephasic, Corsair |
| sera | 18–23 | 90→115 BPM | Cichli, Turquoise, Basscadet, Telephasic, Gyroscope in dub, Chiastic |
| notte | 23–05 | 115→140 BPM (dalle 4 torna a 60) | Gyroscope, Chiastic, Vletrmx, Cichli, Telephasic, Basscadet, Corsair |

Il tempo sale per tutto il giorno senza salti. Tra una fascia e l'altra c'è una dissolvenza di quattro minuti. Sul master: riverbero (FDN a 8 linee) e delay ping-pong a tempo, Amber Bus, passa-basso a 8 kHz.

## Sincronia

L'orologio decide fascia, tempo, tonalità (per capitoli di 128 battute), sezioni di 16 battute, seed e morph. Il rumore interno dei device è deterministico e legato alla griglia, e a ogni sezione parte un RESET: chi si collega si allinea agli altri entro due sezioni (batteria, basso, motivo). I pad mantengono un respiro proprio per ogni ascoltatore.

## File

| File | A cosa serve |
|---|---|
| `index.html` | la pagina e il cielo |
| `radio-worklet.js` | il motore audio: i nove device tradotti più palinsesto, effetti e mixer |
| `sw.js` | copia locale per l'ascolto offline |
| `manifest.webmanifest`, `icon-*.png` | nome e icona sul telefono |

*Nictemero*, dal greco: ciò che dura un giorno e una notte.

Ispirata a [etere](https://github.com/phonk/etere) di Alessandro Bonino e a [lunazione](https://uppeach.github.io/Lunazione/). La Generative Series è ispirata alla Lucien Dargue Series di Emiliano Pennisi.
