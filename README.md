<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512">
  <defs>
    <linearGradient id="bgGrad" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#071329"/>
      <stop offset="55%" stop-color="#0d264f"/>
      <stop offset="100%" stop-color="#050e1f"/>
    </linearGradient>
    <linearGradient id="metalGrad" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#ffffff"/>
      <stop offset="35%" stop-color="#cbd5e1"/>
      <stop offset="68%" stop-color="#64748b"/>
      <stop offset="100%" stop-color="#f1f5f9"/>
    </linearGradient>
  </defs>
  <rect width="512" height="512" rx="112" fill="url(#bgGrad)"/>
  <rect x="22" y="22" width="468" height="468" rx="92" fill="none" stroke="#93c5fd" stroke-opacity="0.45" stroke-width="6"/>
  <text x="256" y="215" text-anchor="middle" font-family="Arial Black, Impact, sans-serif" font-size="148" font-weight="900" letter-spacing="6" fill="url(#metalGrad)" stroke="#1e3a8a" stroke-width="5">826</text>
  <circle cx="256" cy="336" r="58" fill="#172554" stroke="#93c5fd" stroke-width="6"/>
  <path d="M244 362 V312 L278 304 V352" fill="none" stroke="#ffffff" stroke-width="9" stroke-linecap="round" stroke-linejoin="round"/>
  <circle cx="232" cy="362" r="13" fill="#e2e8f0"/>
  <circle cx="266" cy="354" r="13" fill="#e2e8f0"/>
</svg>
```[span_1](start_span)[span_1](end_span)

---

### 2. `manifest.json`
```json
{
  "name": "Música 826",
  "short_name": "Música 826",
  "description": "Reproductor 826 con 30 pistas UFF y poemas DE CHRIS",
  "start_url": "./index.html",
  "scope": "./",
  "display": "standalone",
  "orientation": "portrait",
  "background_color": "#061124",
  "theme_color": "#091936",
  "icons": [
    {
      "src": "icon-826.svg",
      "sizes": "any",
      "type": "image/svg+xml",
      "purpose": "any maskable"
    }
  ]
}
```[span_2](start_span)[span_2](end_span)

---

### 3. `sw.js`
```javascript
const CACHE_NAME = 'musica-826-v3';
const CORE_ASSETS = [
  './',
  './index.html',
  './manifest.json',
  './sw.js',
  './icon-826.svg'
];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => cache.addAll(CORE_ASSETS))
  );
  self.skipWaiting();
});

self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((keys) =>
      Promise.all(keys.filter((k) => k !== CACHE_NAME).map((k) => caches.delete(k)))
    )
  );
  self.clients.claim();
});

self.addEventListener('fetch', (event) => {
  if (event.request.method !== 'GET') return;
  const url = new URL(event.request.url);
  if (url.origin !== self.location.origin) return;

  event.respondWith(
    caches.match(event.request).then((cached) => {
      if (cached) return cached;
      return fetch(event.request).then((response) => {
        if (response && response.status === 200) {
          const copy = response.clone();
          caches.open(CACHE_NAME).then((cache) => cache.put(event.request, copy));
        }
        return response;
      }).catch(() => caches.match('./index.html'));
    })
  );
});
```[span_3](start_span)[span_3](end_span)

---

### 4. `index.html`
```html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="theme-color" content="#091936">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<title>Música 826</title>
<link rel="manifest" href="manifest.json">
<link rel="icon" type="image/svg+xml" href="icon-826.svg">
<link rel="apple-touch-icon" href="icon-826.svg">
<style>
  * {
    box-sizing: border-box;
    -webkit-tap-highlight-color: transparent;
  }

  html, body {
    margin: 0;
    padding: 0;
    width: 100%;
    height: 100dvh;
    overflow: hidden;
    background: #050d1c;
    color: #f8fafc;
    font-family: Arial, Helvetica, sans-serif;
  }

  .split-app {
    display: flex;
    flex-direction: column;
    width: 100%;
    height: 100dvh;
    background: linear-gradient(180deg, #061227 0%, #091b38 50%, #050f20 100%);
  }

  /* MITAD SUPERIOR: PUROS 826 METALICOS PRENDIENDO Y APAGANDO */
  .top-half {
    position: relative;
    flex: 1 1 50%;
    min-height: 0;
    overflow: hidden;
    background: radial-gradient(circle at 50% 45%, #102a54 0%, #07152c 70%, #040b18 100%);
    border-bottom: 2px solid rgba(148, 163, 184, 0.28);
  }

  .flicker-grid {
    position: absolute;
    inset: 0;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: repeat(4, 1fr);
    align-items: center;
    justify-items: center;
    padding: 8px;
    pointer-events: none;
    user-select: none;
  }

  .num-826 {
    font-weight: 900;
    font-size: clamp(1.45rem, 5.2vw, 2.5rem);
    letter-spacing: 3px;
    background: linear-gradient(180deg, #ffffff 0%, #cbd5e1 35%, #64748b 65%, #e2e8f0 100%);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    filter: drop-shadow(0 0 10px rgba(226, 232, 240, 0.45));
    animation: metalFlicker 2.8s infinite ease-in-out;
  }

  .num-826:nth-child(2n) {
    animation-delay: -0.6s;
    animation-duration: 2.2s;
  }

  .num-826:nth-child(3n) {
    animation-delay: -1.3s;
    animation-duration: 3.1s;
  }

  .num-826:nth-child(5n) {
    animation-delay: -1.9s;
    animation-duration: 2.5s;
  }

  @keyframes metalFlicker {
    0%, 100% {
      opacity: 0.96;
      filter: drop-shadow(0 0 12px rgba(248, 250, 252, 0.65));
    }
    18% {
      opacity: 0.16;
      filter: drop-shadow(0 0 0px rgba(248, 250, 252, 0));
    }
    24% {
      opacity: 0.88;
      filter: drop-shadow(0 0 10px rgba(203, 213, 225, 0.55));
    }
    52% {
      opacity: 0.12;
      filter: drop-shadow(0 0 0px rgba(248, 250, 252, 0));
    }
    60% {
      opacity: 0.92;
      filter: drop-shadow(0 0 11px rgba(226, 232, 240, 0.6));
    }
    82% {
      opacity: 0.22;
      filter: drop-shadow(0 0 2px rgba(148, 163, 184, 0.2));
    }
  }

  /* POEMA AL ELEGIR PISTA SIN TAPAR EL TEXTO Y DEJANDO VER LOS 826 */
  .poem-overlay {
    display: none;
    position: relative;
    z-index: 3;
    width: 100%;
    height: 100%;
    overflow-y: auto;
    padding: 14px 18px;
    background: rgba(5, 13, 28, 0.42);
    backdrop-filter: blur(1px);
  }

  .poem-overlay.active {
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  .poem-track-label {
    font-size: 0.78rem;
    letter-spacing: 1px;
    color: #cbd5e1;
    margin-bottom: 6px;
    text-transform: uppercase;
    text-shadow: 0 1px 4px rgba(0, 0, 0, 0.95);
  }

  .poem-text {
    margin: 0;
    white-space: pre-line;
    font-size: clamp(0.92rem, 3.3vw, 1.12rem);
    line-height: 1.42;
    color: #ffffff;
    font-weight: 500;
    text-shadow: 0 2px 8px rgba(0, 0, 0, 0.95), 0 0 14px rgba(2, 6, 23, 0.9);
  }

  /* LISTA DE 30 CANCIONES SIN POEMA ENCIMA */
  .list-drawer {
    display: none;
    position: fixed;
    inset: 0;
    z-index: 20;
    background: #061227;
    flex-direction: column;
  }

  .list-drawer.open {
    display: flex;
  }

  .list-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 16px;
    background: #0a1f40;
    border-bottom: 1px solid #1e3a66;
  }

  .list-title {
    font-size: 1rem;
    font-weight: bold;
    color: #f8fafc;
  }

  .list-actions-top {
    display: flex;
    gap: 8px;
  }

  .mini-btn {
    background: #132d59;
    color: #e2e8f0;
    border: 1px solid #2b4f88;
    border-radius: 8px;
    padding: 6px 11px;
    font-size: 0.82rem;
    font-weight: bold;
    cursor: pointer;
  }

  .track-list {
    flex: 1;
    overflow-y: auto;
    padding: 10px 12px 20px;
  }

  .track-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    padding: 11px 12px;
    margin-bottom: 8px;
    border-radius: 10px;
    background: #0c1f3d;
    border: 1px solid #1c3863;
  }

  .track-item.current {
    border-color: #93c5fd;
    background: #122b52;
  }

  .track-select-btn {
    flex: 1;
    text-align: left;
    background: transparent;
    border: none;
    color: #f8fafc;
    font-size: 0.95rem;
    font-weight: 600;
    padding: 0;
    cursor: pointer;
  }

  .track-fav-btn {
    background: transparent;
    border: none;
    color: #cbd5e1;
    font-size: 1.2rem;
    cursor: pointer;
    padding: 2px 6px;
  }

  .track-fav-btn.active {
    color: #f87171;
  }

  /* MITAD INFERIOR: CONTROLES, LISTA, FAVORITO Y WHATSAPP / MESSENGER */
  .bottom-half {
    flex: 1 1 50%;
    min-height: 0;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    padding: 10px 14px 12px;
    background: #061022;
  }

  .now-playing-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    font-size: 0.88rem;
    color: #e2e8f0;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .now-playing-name {
    overflow: hidden;
    text-overflow: ellipsis;
    font-weight: bold;
    color: #f8fafc;
  }

  .time-label {
    font-size: 0.76rem;
    color: #94a3b8;
    flex-shrink: 0;
  }

  .seek-slider {
    width: 100%;
    margin: 2px 0;
    accent-color: #94a3b8;
    cursor: pointer;
  }

  .transport-row {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 6px;
  }

  .ctrl-btn {
    background: linear-gradient(180deg, #1b3661 0%, #102342 100%);
    color: #f8fafc;
    border: 1px solid #335891;
    border-radius: 10px;
    padding: 9px 4px;
    font-size: 0.95rem;
    font-weight: bold;
    cursor: pointer;
  }

  .ctrl-btn.active-mode {
    border-color: #e2e8f0;
    box-shadow: 0 0 8px rgba(226, 232, 240, 0.35);
  }

  .utility-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
  }

  .util-btn {
    background: #0e2242;
    color: #f8fafc;
    border: 1px solid #2b4e84;
    border-radius: 10px;
    padding: 9px 10px;
    font-size: 0.9rem;
    font-weight: bold;
    cursor: pointer;
  }

  .util-btn.fav-on {
    background: #3b1322;
    border-color: #f87171;
    color: #fecaca;
  }

  .social-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
  }

  .social-link {
    display: block;
    text-align: center;
    text-decoration: none;
    background: #0b1c36;
    color: #e2e8f0;
    border: 1px solid #254373;
    border-radius: 10px;
    padding: 8px 10px;
    font-size: 0.86rem;
    font-weight: bold;
  }

  .status-line {
    text-align: center;
    font-size: 0.72rem;
    color: #94a3b8;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }
</style>
</head>
<body>
<div class="split-app">
  <section class="top-half" aria-label="Fondo 826 y poema">
    <div class="flicker-grid" aria-hidden="true">
      <span class="num-826">826</span>
      <span class="num-826">826</span>
      <span class="num-826">826</span>
      <span class="num-826">826</span>
      <span class="num-826">826</span>
      <span class="num-826">826</span>
      <span class="num-826">826</span>
      <span class="num-826">826</span>
      <span class="num-826">826</span>
      <span class="num-826">826</span>
      <span class="num-826">826</span>
      <span class="num-826">826</span>
    </div>

    <div class="poem-overlay" id="poemOverlay">
      <div class="poem-track-label" id="poemTrackLabel"></div>
      <p class="poem-text" id="poemText"></p>
    </div>
  </section>

  <section class="bottom-half" aria-label="Controles de reproducción">
    <div class="now-playing-bar">
      <span class="now-playing-name" id="nowPlayingName">01. Brujería (Uff Ya Lo Ves)</span>
      <span class="time-label" id="timeLabel">0:00 / 0:00</span>
    </div>

    <input type="range" class="seek-slider" id="seekSlider" min="0" max="100" value="0" step="0.1" aria-label="Progreso">

    <div class="transport-row">
      <button type="button" class="ctrl-btn" id="prevBtn" title="Anterior">⏮</button>
      <button type="button" class="ctrl-btn" id="playBtn" title="Reproducir o pausar">▶</button>
      <button type="button" class="ctrl-btn" id="stopBtn" title="Detener">⏹</button>
      <button type="button" class="ctrl-btn" id="nextBtn" title="Siguiente">⏭</button>
      <button type="button" class="ctrl-btn" id="shuffleBtn" title="Aleatorio">🔀</button>
    </div>

    <div class="utility-row">
      <button type="button" class="util-btn" id="listBtn">Lista</button>
      <button type="button" class="util-btn" id="favBtn">♡ Favorito</button>
    </div>

    <div class="social-row">
      <a class="social-link" href="https://wa.me/" target="_blank" rel="noopener noreferrer">WhatsApp</a>
      <a class="social-link" href="https://www.messenger.com/" target="_blank" rel="noopener noreferrer">Messenger</a>
    </div>

    <div class="status-line" id="statusLine">Listo sin datos al cargar en el teléfono</div>
  </section>
</div>

<div class="list-drawer" id="listDrawer" aria-label="Lista de canciones">
  <div class="list-header">
    <span class="list-title">Lista (01 - 30)</span>
    <div class="list-actions-top">
      <button type="button" class="mini-btn" id="pickAudioBtn">Cargar MP3</button>
      <button type="button" class="mini-btn" id="closeListBtn">Cerrar</button>
    </div>
  </div>
  <input type="file" id="audioFileInput" accept="audio/*,.mp3" multiple hidden>
  <div class="track-list" id="trackList"></div>
</div>

<script>
const TRACKS = [{"num": "01", "title": "Brujería (Uff Ya Lo Ves)", "file": "01-01-brujeria-uff-ya-lo-ves.mp3", "poem": "Entre tu risa y la noche se me enreda el pensamiento, como un hechizo suave que me cambia el paso lento. Si el mundo gira de prisa y se pierde en el camino, tu nombre es la chispa que me enciende el destino.\n\nDE CHRIS"}, {"num": "02", "title": "Creo en ti (Uff Ya Lo Ves)", "file": "02-02-creo-en-ti-uff-ya-lo-ves.mp3", "poem": "No hace falta que el cielo prometa mañanas claras si tu mirada sostiene mis horas más raras. Creo en tu voz cuando calla, en tu calma cuando llueve, y en cada latido firme que mi pecho te devuelve.\n\nDE CHRIS"}, {"num": "03", "title": "Ya lo ves (Uff Ya Lo Ves)", "file": "03-03-ya-lo-ves-uff-ya-lo-ves.mp3", "poem": "Ya lo ves, el tiempo pasa y no borra lo que siento, cada vuelta del camino me regresa a tu momento. Aunque cambien las distancias o se nuble el horizonte, tu recuerdo sigue vivo como luz sobre el monte.\n\nDE CHRIS"}, {"num": "04", "title": "Con él (Uff Ya Lo Ves)", "file": "04-04-con-el-uff-ya-lo-ves.mp3", "poem": "A veces las palabras se quedan cortas y callan, cuando las dudas pesan y las ganas nos batallan. Pero mi cariño guarda su lugar sin hacer ruido, esperando el instante en que volvamos a estar unidos.\n\nDE CHRIS"}, {"num": "05", "title": "Una piedra en el zapato (Uff Ya Lo Ves)", "file": "05-05-una-piedra-en-el-zapato-uff-ya-lo-ves.mp3", "poem": "Hasta lo que incomoda se vuelve parte del viaje cuando se trata de ti y de este amor que no se baja. Ni el cansancio ni los tropiezos me quitan la sonrisa, porque pensarte bonito me da fuerza y me da prisa.\n\nDE CHRIS"}, {"num": "06", "title": "Viviendo sin ti (Uff Ya Lo Ves)", "file": "06-06-viviendo-sin-ti-uff-ya-lo-ves.mp3", "poem": "Caminar las horas largas sin tenerte cerca pesa, como una melodía que a mitad de rumbo cesa. Aun así sigo de pie, cuidando lo que hemos sido, con la fe de que lo nuestro nunca se da por perdido.\n\nDE CHRIS"}, {"num": "07", "title": "Mira no (Uff Ya Lo Ves)", "file": "07-07-mira-no-uff-ya-lo-ves.mp3", "poem": "Mira, no hace falta mucho para entender lo que importa: basta un gesto sincero cuando la tarde se acorta. Yo sigo aquí firme, con el pecho bien abierto, guardando para ti lo más limpio y lo más cierto.\n\nDE CHRIS"}, {"num": "08", "title": "Creo que te amo (Uff Ya Lo Ves)", "file": "08-08-creo-que-te-amo-uff-ya-lo-ves.mp3", "poem": "No es un simple suspiro ni una ráfaga de un día, es la certeza tranquila que me guía todavía. Te quiero en lo sencillo, en lo serio y en lo que late, con un cariño entero que el tiempo no combate.\n\nDE CHRIS"}, {"num": "09", "title": "Tarde o temprano (Uff Ya Lo Ves)", "file": "09-09-tarde-o-temprano-uff-ya-lo-ves.mp3", "poem": "Tarde o temprano la calma vuelve a acomodar las piezas y lo que nace de verdad nunca se marchita o empieza a medias. Yo confío en el camino, en la paciencia y en la suerte, de volver a encontrarnos y de nunca perderte.\n\nDE CHRIS"}, {"num": "10", "title": "Si te vas (Uff Ya Lo Ves)", "file": "10-10-si-te-vas-uff-ya-lo-ves.mp3", "poem": "Si algún día el viento sopla y nos toca separarnos, ni la distancia entera logrará de mí borrarte. Porque llevas mi apellido de afecto en cada latido, y en cada rincón del alma tu lugar sigue encendido.\n\nDE CHRIS"}, {"num": "11", "title": "Inolvidable (Uff Ya Lo Ves)", "file": "11-11-inolvidable-uff-ya-lo-ves.mp3", "poem": "Hay huellas que no se apagan con lluvia ni con olvido, quedan grabadas a fuego en el centro del sentido. Así eres tú en mi historia, capítulo imborrable, una presencia única, tierna y muy inolvidable.\n\nDE CHRIS"}, {"num": "12", "title": "You Are The One (Uff Ya Lo Ves)", "file": "12-12-you-are-the-one-uff-ya-lo-ves.mp3", "poem": "Entre tantas voces y tantos rostros que pasan, es tu nombre el que resuena cuando las horas descansan. No hay otro compás igual que mueva así mi camino, porque tú sigues siendo el centro de todo mi destino.\n\nDE CHRIS"}, {"num": "13", "title": "Cada recuerdo", "file": "13-cada-recuerdo.mp3", "poem": "Cada recuerdo contigo es un tesoro guardado que ilumina los días cuando el cielo está nublado. Vuelven las risas, las charlas y el calor de tu mirada, haciendo que valga todo lo que el alma ha esperado.\n\nDE CHRIS"}, {"num": "14", "title": "Chicas", "file": "14-chicas.mp3", "poem": "La música sube el ánimo y alegra la jornada, pero mi pensamiento siempre aterriza en tu mirada. Entre ritmos y recuerdos de nuestra propia historia, eres la melodía que más brilla en mi memoria.\n\nDE CHRIS"}, {"num": "15", "title": "Twist", "file": "15-twist.mp3", "poem": "Con un giro repentino la alegría se despierta y nos saca de la rutina como brisa por la puerta. Que nunca falte el ritmo ni las ganas de bailar, ni el amor que nos sostiene cuando toca caminar.\n\nDE CHRIS"}, {"num": "16", "title": "Arrivederci", "file": "16-arrivederci.mp3", "poem": "No es un adiós definitivo sino un hasta luego sincero, el pacto silencioso de un cariño verdadero. Nos decimos hasta pronto con la frente bien en alto, sabiendo que lo nuestro vale más que cualquier salto.\n\nDE CHRIS"}, {"num": "17", "title": "Como a nadie", "file": "17-como-a-nadie.mp3", "poem": "Te quiero como a nadie, sin medidas ni rodeos, con la fuerza de mis manos y la paz de mis deseos. Es un amor que respeta, que construye y que resiste, iluminando cada sombra donde tú existes.\n\nDE CHRIS"}, {"num": "18", "title": "Ángel del mal", "file": "18-angel-del-mal.mp3", "poem": "Tienes esa mezcla dulce que desarma y que provoca, un encanto travieso que el alma nunca se equivoca. Me robas la calma a ratos y me devuelves la vida, siendo mi tentación favorita y mi mejor salida.\n\nDE CHRIS"}, {"num": "19", "title": "Dame", "file": "19-dame.mp3", "poem": "Dame solo un instante de tu paz y de tu abrigo, para sentir de nuevo que caminas junto a mí conmigo. No pido grandes grandezas sino tu mano sincera, acompañando mis pasos en esta misma carretera.\n\nDE CHRIS"}, {"num": "20", "title": "Canción de amor", "file": "20-cancion-de-amor.mp3", "poem": "Esta canción se escribe con tinta de madrugada, pensando en tu sonrisa y en tu forma tan callada. Es un verso sencillo dedicado a tu existencia, donde habita mi cariño con total transparencia.\n\nDE CHRIS"}, {"num": "21", "title": "Más que un sentimiento", "file": "21-mas-que-un-sentimiento.mp3", "poem": "Es más que un sentimiento, es raíz y es abrigo, es la certeza honda de que sigo aquí contigo. Crece con los inviernos y florece en la memoria, dándole sentido pleno a toda nuestra historia.\n\nDE CHRIS"}, {"num": "22", "title": "Tal vez", "file": "22-tal-vez.mp3", "poem": "Tal vez hoy no se digan todas las cosas a tiempo, pero el corazón entiende lo que guarda el pensamiento. Sigo apostando despacio a lo que nos hace bien, con la calma del que espera y sabe amar también.\n\nDE CHRIS"}, {"num": "23", "title": "Déjame entrar", "file": "23-dejame-entrar.mp3", "poem": "Déjame entrar de nuevo donde habita tu confianza, con pasos firmes y limpios, cargados de esperanza. Vengo a sumar, a cuidar y a demostrar con hechos que mi amor por ti no cambia ni en los peores trechos.\n\nDE CHRIS"}, {"num": "24", "title": "Agua salada", "file": "24-agua-salada.mp3", "poem": "Como el mar que va y viene dejando huella en la arena, así limpia el cariño cualquier lágrima o pena. Tras la marea alta siempre vuelve la calma serena, y el amor verdadero sana y nunca encadena.\n\nDE CHRIS"}, {"num": "25", "title": "De norte a sur", "file": "25-de-norte-a-sur.mp3", "poem": "De norte a sur recorriendo rutas, kilómetros y horas, tu nombre es la brújula que guía mis auroras. No importa qué tan lejos me lleve cada viaje, tu cariño es mi motor y mi mejor equipaje.\n\nDE CHRIS"}, {"num": "26", "title": "Me enamoro de ti", "file": "26-me-enamoro-de-ti.mp3", "poem": "Vuelvo a enamorarme de ti en cada detalle pequeño, en tu forma de mirar y en la paz de cada sueño. No es costumbre ni rutina, es elegirte cada día con la misma entrega limpia y la misma alegría.\n\nDE CHRIS"}, {"num": "27", "title": "Llueve", "file": "27-llueve.mp3", "poem": "Llueve afuera suavemente mientras adentro se acomoda el recuerdo de tu voz y de tu forma tan cómoda. Que la lluvia lave todo lo que estorba y que canse, y que deje en nuestro pecho un amor que siempre avance.\n\nDE CHRIS"}, {"num": "28", "title": "Duende", "file": "28-duende.mp3", "poem": "Hay un duende travieso que se esconde en tu mirada y convierte cualquier tarde en una historia encantada. Me atrapa con su magia sin pedir ningún permiso, haciendo de quererte mi más dulce compromiso.\n\nDE CHRIS"}, {"num": "29", "title": "Aún", "file": "29-aun.mp3", "poem": "Aún resuena en mi pecho lo que juntos construimos, aún guardo el respeto por todo lo que vivimos. Mientras haya un latido que te nombre en silencio, mi cariño por ti seguirá siendo el mismo.\n\nDE CHRIS"}, {"num": "30", "title": "Bajo la piel", "file": "30-bajo-la-piel.mp3", "poem": "Te llevo bajo la piel como un pulso constante, como un fuego sereno que acompaña en cada instante. Más allá de las palabras y del paso de los años, este amor que te tengo sigue firme y sin engaños.\n\nDE CHRIS"}];
const DB_NAME = 'Musica826DB';
const DB_STORE = 'audios';
const FAV_KEY = 'musica826_favs_v1';

let currentIndex = 0;
let shuffleOn = false;
let poemVisible = false;
let favorites = new Set(JSON.parse(localStorage.getItem(FAV_KEY) || '[]'));
const audio = new Audio();
audio.preload = 'auto';

const poemOverlay = document.getElementById('poemOverlay');
const poemTrackLabel = document.getElementById('poemTrackLabel');
const poemText = document.getElementById('poemText');
const listDrawer = document.getElementById('listDrawer');
const trackListEl = document.getElementById('trackList');
const nowPlayingName = document.getElementById('nowPlayingName');
const timeLabel = document.getElementById('timeLabel');
const seekSlider = document.getElementById('seekSlider');
const playBtn = document.getElementById('playBtn');
const shuffleBtn = document.getElementById('shuffleBtn');
const favBtn = document.getElementById('favBtn');
const statusLine = document.getElementById('statusLine');
const audioFileInput = document.getElementById('audioFileInput');

function openAudioDB() {
  return new Promise((resolve, reject) => {
    const req = indexedDB.open(DB_NAME, 1);
    req.onupgradeneeded = () => {
      const db = req.result;
      if (!db.objectStoreNames.contains(DB_STORE)) {
        db.createObjectStore(DB_STORE);
      }
    };
    req.onsuccess = () => resolve(req.result);
    req.onerror = () => reject(req.error);
  });
}

async function saveBlobToDB(filename, blob) {
  const db = await openAudioDB();
  return new Promise((resolve, reject) => {
    const tx = db.transaction(DB_STORE, 'readwrite');
    tx.objectStore(DB_STORE).put(blob, filename);
    tx.oncomplete = () => resolve();
    tx.onerror = () => reject(tx.error);
  });
}

async function getBlobFromDB(filename) {
  const db = await openAudioDB();
  return new Promise((resolve) => {
    const tx = db.transaction(DB_STORE, 'readonly');
    const req = tx.objectStore(DB_STORE).get(filename);
    req.onsuccess = () => resolve(req.result || null);
    req.onerror = () => resolve(null);
  });
}

function formatTime(sec) {
  if (!isFinite(sec) || sec < 0) return '0:00';
  const m = Math.floor(sec / 60);
  const s = Math.floor(sec % 60);
  return m + ':' + (s < 10 ? '0' : '') + s;
}

function saveFavs() {
  localStorage.setItem(FAV_KEY, JSON.stringify([...favorites]));
}

function updateFavButton() {
  const track = TRACKS[currentIndex];
  const isFav = favorites.has(track.num);
  favBtn.textContent = isFav ? '♥ Favorito' : '♡ Favorito';
  favBtn.classList.toggle('fav-on', isFav);
}

function renderPoemIfActive() {
  const track = TRACKS[currentIndex];
  if (poemVisible && !listDrawer.classList.contains('open')) {
    poemTrackLabel.textContent = track.num + '. ' + track.title;
    poemText.textContent = track.poem;
    poemOverlay.classList.add('active');
  } else {
    poemOverlay.classList.remove('active');
  }
}

function renderTrackList() {
  trackListEl.innerHTML = '';
  TRACKS.forEach((t, idx) => {
    const row = document.createElement('div');
    row.className = 'track-item' + (idx === currentIndex ? ' current' : '');

    const selBtn = document.createElement('button');
    selBtn.type = 'button';
    selBtn.className = 'track-select-btn';
    selBtn.textContent = t.num + '. ' + t.title;
    selBtn.addEventListener('click', () => {
      listDrawer.classList.remove('open');
      poemVisible = true;
      selectAndPlay(idx);
    });

    const fBtn = document.createElement('button');
    fBtn.type = 'button';
    fBtn.className = 'track-fav-btn' + (favorites.has(t.num) ? ' active' : '');
    fBtn.textContent = favorites.has(t.num) ? '♥' : '♡';
    fBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      if (favorites.has(t.num)) favorites.delete(t.num);
      else favorites.add(t.num);
      saveFavs();
      updateFavButton();
      renderTrackList();
    });

    row.appendChild(selBtn);
    row.appendChild(fBtn);
    trackListEl.appendChild(row);
  });
}

async function selectAndPlay(idx) {
  currentIndex = (idx + TRACKS.length) % TRACKS.length;
  const track = TRACKS[currentIndex];
  nowPlayingName.textContent = track.num + '. ' + track.title;
  updateFavButton();
  renderPoemIfActive();
  renderTrackList();

  let srcUrl = track.file;
  try {
    const storedBlob = await getBlobFromDB(track.file);
    if (storedBlob) {
      srcUrl = URL.createObjectURL(storedBlob);
      statusLine.textContent = 'Reproduciendo sin datos: ' + track.file;
    } else {
      statusLine.textContent = track.file;
    }
  } catch (_) {
    statusLine.textContent = track.file;
  }

  audio.src = srcUrl;
  try {
    await audio.play();
    playBtn.textContent = '⏸';
  } catch (_) {
    playBtn.textContent = '▶';
  }
}

document.getElementById('playBtn').addEventListener('click', async () => {
  if (!audio.src) {
    await selectAndPlay(currentIndex);
    return;
  }
  if (audio.paused) {
    try {
      await audio.play();
      playBtn.textContent = '⏸';
    } catch (_) {}
  } else {
    audio.pause();
    playBtn.textContent = '▶';
  }
});

document.getElementById('stopBtn').addEventListener('click', () => {
  audio.pause();
  audio.currentTime = 0;
  playBtn.textContent = '▶';
  seekSlider.value = 0;
  timeLabel.textContent = '0:00 / ' + formatTime(audio.duration);
});

document.getElementById('prevBtn').addEventListener('click', () => {
  poemVisible = true;
  selectAndPlay(currentIndex - 1);
});

document.getElementById('nextBtn').addEventListener('click', () => {
  poemVisible = true;
  if (shuffleOn && TRACKS.length > 1) {
    let nextIdx = Math.floor(Math.random() * TRACKS.length);
    if (nextIdx === currentIndex) nextIdx = (currentIndex + 1) % TRACKS.length;
    selectAndPlay(nextIdx);
  } else {
    selectAndPlay(currentIndex + 1);
  }
});

shuffleBtn.addEventListener('click', () => {
  shuffleOn = !shuffleOn;
  shuffleBtn.classList.toggle('active-mode', shuffleOn);
});

favBtn.addEventListener('click', () => {
  const num = TRACKS[currentIndex].num;
  if (favorites.has(num)) favorites.delete(num);
  else favorites.add(num);
  saveFavs();
  updateFavButton();
  renderTrackList();
});

document.getElementById('listBtn').addEventListener('click', () => {
  poemVisible = false;
  renderPoemIfActive();
  renderTrackList();
  listDrawer.classList.add('open');
});

document.getElementById('closeListBtn').addEventListener('click', () => {
  listDrawer.classList.remove('open');
  renderPoemIfActive();
});

document.getElementById('pickAudioBtn').addEventListener('click', () => {
  audioFileInput.click();
});

audioFileInput.addEventListener('change', async (e) => {
  const files = [...(e.target.files || [])];
  if (!files.length) return;
  let savedCount = 0;

  for (const file of files) {
    const cleanName = file.name.toLowerCase();
    const matched = TRACKS.find(t =>
      t.file.toLowerCase() === cleanName ||
      cleanName.startsWith(t.num + '-') ||
      cleanName.startsWith(t.num + '_') ||
      cleanName.startsWith(t.num + ' ')
    );
    const targetKey = matched ? matched.file : file.name;
    try {
      await saveBlobToDB(targetKey, file);
      savedCount++;
    } catch (_) {}
  }

  statusLine.textContent = 'Guardados ' + savedCount + ' audio(s) sin datos';
  audioFileInput.value = '';
});

audio.addEventListener('timeupdate', () => {
  if (isFinite(audio.duration) && audio.duration > 0) {
    seekSlider.value = (audio.currentTime / audio.duration) * 100;
    timeLabel.textContent = formatTime(audio.currentTime) + ' / ' + formatTime(audio.duration);
  }
});

seekSlider.addEventListener('input', () => {
  if (isFinite(audio.duration) && audio.duration > 0) {
    audio.currentTime = (Number(seekSlider.value) / 100) * audio.duration;
  }
});

audio.addEventListener('ended', () => {
  playBtn.textContent = '▶';
  poemVisible = true;
  selectAndPlay(currentIndex + 1);
});

if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('./sw.js').catch(() => {});
  });
}

updateFavButton();
renderPoemIfActive();
</script>
</body>
</html>
```[span_4](start_span)[span_4](end_span)

---

### Cómo crearlos rápido en tu repositorio de GitHub
1. Entra a tu repositorio en GitHub[span_5](start_span)[span_5](end_span) y toca **Add file** -> **Create new file**.
2. Pon el nombre exacto del archivo (`icon-826.svg`, `manifest.json`, `sw.js` o `index.html`), pega el texto correspondiente y guarda los cambios[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span).
3. Repite hasta que queden los 4 archivos creados en el repositorio[span_10](start_span)[span_10](end_span).
4. Después ve a **Settings** -> **Pages**, elige la rama **main** y guarda para que te dé tu enlace `https://...` y mandárselo a Yazmin[span_11](start_span)[span_11](end_span).

¿Ya creaste el primero o te cuesta trabajo copiar el texto desde el celular?
