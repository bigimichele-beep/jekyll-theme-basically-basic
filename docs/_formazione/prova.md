---
title: "Pillola 1 Capitolo 1 - Presentazione del corso “Cittadini Attivi, Connessi e in Salute”"
excerpt: "Cittadini Attivi, Connessi e in Salute - come usare il digitale per la propria salute, principi di active aging."
date: 2026-09-10
---

## Pillola 1 Capitolo 1

Presentazione del corso “Cittadini Attivi, Connessi e in Salute”.

## Video

[Presentazione del corso “Cittadini Attivi, Connessi e in Salute](https://youtube/9FMmrGPJEIM?autoplay=1)


<a href="#" id="apri-overlay" data-video-id="https://youtube.com/embed/9FMmrGPJEIM">
  Guarda il video in sovraimpressione
</a>

<div id="yt-modal" style="display:none; position:fixed; inset:0; background:rgba(0,0,0,0.86); z-index:99999; align-items:center; justify-content:center; padding:24px;">
  <div style="position:relative; width:min(100%, 1120px); aspect-ratio:16/9; background:#000; box-shadow:0 20px 60px rgba(0,0,0,0.6);">
    <button
      id="chiudi-overlay"
      type="button"
      aria-label="Chiudi video"
      style="position:absolute; top:-44px; right:0; background:#fff; color:#111; border:0; padding:8px 14px; cursor:pointer; font-weight:600;">
      Chiudi ✕
    </button>
    <iframe
      id="yt-modal-iframe"
      src=""
      style="width:100%; height:100%; border:0;"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; fullscreen; web-share"
      referrerpolicy="strict-origin-when-cross-origin"
      allowfullscreen>
    </iframe>
  </div>
</div>

<script>
(function () {
  const trigger = document.getElementById('apri-overlay');
  const modal = document.getElementById('yt-modal');
  const closeBtn = document.getElementById('chiudi-overlay');
  const iframe = document.getElementById('yt-modal-iframe');

  function apriModal(videoId) {
    const origin = (window.location.origin && window.location.origin !== 'null')
      ? '&origin=' + encodeURIComponent(window.location.origin)
      : '';

    iframe.src =
      'https://www.youtube-nocookie.com/embed/' +
      videoId +
      '?autoplay=1&playsinline=1&rel=0' +
      origin;

    modal.style.display = 'flex';
  }

  function chiudiModal() {
    iframe.src = '';
    modal.style.display = 'none';
  }

  trigger.addEventListener('click', function (e) {
    e.preventDefault();
    const id = trigger.getAttribute('data-video-id');
    if (id) apriModal(id);
  });

  closeBtn.addEventListener('click', chiudiModal);

  modal.addEventListener('click', function (e) {
    if (e.target === modal) chiudiModal();
  });

  document.addEventListener('keydown', function (e) {
    if (e.key === 'Escape' && modal.style.display === 'flex') chiudiModal();
  });
})();
</script>