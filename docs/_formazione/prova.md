---
title: "Pillola 1 Capitolo 1 - Presentazione del corso “Cittadini Attivi, Connessi e in Salute”"
excerpt: "Cittadini Attivi, Connessi e in Salute - come usare il digitale per la propria salute, principi di active aging."
date: 2026-09-10
---

## Pillola 1 Capitolo 1

Presentazione del corso “Cittadini Attivi, Connessi e in Salute”.

## Video

[Presentazione del corso “Cittadini Attivi, Connessi e in Salute](https://youtu.be/9FMmrGPJEIM)


<button id="play-yt-fullscreen" type="button">Guarda a schermo intero</button>

<div id="yt-stage" style="display:none; position:fixed; inset:0; width:100vw; height:100vh; background:#000; z-index:9999;">
  <iframe
    id="yt-frame"
    style="width:100%; height:100%; border:0;"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; fullscreen; web-share"
    referrerpolicy="strict-origin-when-cross-origin"
    allowfullscreen>
  </iframe>
</div>

<script>
  const btn = document.getElementById('play-yt-fullscreen');
  const stage = document.getElementById('yt-stage');
  const frame = document.getElementById('yt-frame');
  const videoId = 'https://youtu.be/9FMmrGPJEIM'; // Sostituisci con l'ID reale

  btn.addEventListener('click', async () => {
    stage.style.display = 'block';

    try {
      if (stage.requestFullscreen) {
        await stage.requestFullscreen();
      } else if (stage.webkitRequestFullscreen) {
        stage.webkitRequestFullscreen();
      }
    } catch (_) {}

    // Imposta src dopo il cambio di stato e aggiungi mute=1 solo se il browser continua a bloccare l'audio
    frame.src = `https://www.youtube-nocookie.com/embed/${videoId}?autoplay=1&playsinline=1&rel=0`;
  });

  document.addEventListener('fullscreenchange', () => {
    if (!document.fullscreenElement) {
      stage.style.display = 'none';
      frame.src = '';
    }
  });
</script>