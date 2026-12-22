---
title: "Pillola 1 Capitolo 1 - Presentazione del corso “Cittadini Attivi, Connessi e in Salute”"
excerpt: "Cittadini Attivi, Connessi e in Salute - come usare il digitale per la propria salute, principi di active aging."
date: 2026-09-10
---

## Pillola 1 Capitolo 1

Presentazione del corso “Cittadini Attivi, Connessi e in Salute”.

## Video

[Presentazione del corso “Cittadini Attivi, Connessi e in Salute](https://youtu.be/9FMmrGPJEIM)


<button id="apri-video" type="button">Guarda a schermo intero</button>

<div id="yt-box" style="display:none; position:fixed; inset:0; width:100vw; height:100vh; background:#000; z-index:99999;">
  <button id="chiudi-video" type="button" style="position:fixed; top:16px; right:16px; z-index:100000; padding:10px 14px;">Chiudi</button>
  <iframe
    id="yt-iframe"
    src=""
    style="width:100%; height:100%; border:0;"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; fullscreen; web-share"
    referrerpolicy="strict-origin-when-cross-origin"
    allowfullscreen>
  </iframe>
</div>

<script>
(function () {
  const VIDEO_ID = 'https://www.youtube.com/watch?v=BNm-cYC3PVk&list=RDBNm-cYC3PVk&start_radio=1';
  const btnOpen = document.getElementById('apri-video');
  const btnClose = document.getElementById('chiudi-video');
  const box = document.getElementById('yt-box');
  const iframe = document.getElementById('yt-iframe');

  function chiudiVideo() {
    iframe.src = '';
    box.style.display = 'none';
    if (document.fullscreenElement && document.exitFullscreen) {
      document.exitFullscreen().catch(function () {});
    }
  }

  btnOpen.addEventListener('click', function () {
    box.style.display = 'block';
    iframe.src = 'https://www.youtube.com/embed/' + VIDEO_ID + '?autoplay=1&playsinline=1&rel=0';

    const req = box.requestFullscreen || box.webkitRequestFullscreen || box.msRequestFullscreen;
    if (req) {
      try {
        const res = req.call(box);
        if (res && res.catch) res.catch(function () {});
      } catch (e) {}
    }
  });

  btnClose.addEventListener('click', chiudiVideo);
})();
</script>