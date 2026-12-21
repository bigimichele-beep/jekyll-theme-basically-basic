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
  <div id="yt-player" style="width:100%; height:100%;"></div>
</div>

<script>
  const VIDEO_ID = 'ID_VIDEO'; // Sostituisci con l'ID reale
  const btn = document.getElementById('play-yt-fullscreen');
  const stage = document.getElementById('yt-stage');

  let ytPlayer = null;
  let apiReady = false;
  let pendingPlay = false;

  const tag = document.createElement('script');
  tag.src = 'https://www.youtube.com/iframe_api';
  document.head.appendChild(tag);

  window.onYouTubeIframeAPIReady = function () {
    apiReady = true;
    ytPlayer = new YT.Player('yt-player', {
      videoId: 'https://youtu.be/9FMmrGPJEIM',
      playerVars: {
        autoplay: 0,
        playsinline: 1,
        rel: 0
      },
      events: {
        onReady: () => {
          if (pendingPlay) {
            pendingPlay = false;
            startPlayback();
          }
        }
      }
    });
  };

  function startPlayback() {
    if (!ytPlayer) return;
    ytPlayer.playVideo();
    // Se il browser blocca l'autoplay con audio, riprova mutato
    setTimeout(() => {
      if (ytPlayer.getPlayerState && ytPlayer.getPlayerState() !== YT.PlayerState.PLAYING) {
        ytPlayer.mute();
        ytPlayer.playVideo();
      }
    }, 400);
  }

  btn.addEventListener('click', async () => {
    stage.style.display = 'block';

    try {
      if (stage.requestFullscreen) {
        await stage.requestFullscreen();
      } else if (stage.webkitRequestFullscreen) {
        stage.webkitRequestFullscreen();
      }
    } catch (_) {}

    if (apiReady && ytPlayer && ytPlayer.playVideo) {
      startPlayback();
    } else {
      pendingPlay = true;
    }
  });

  document.addEventListener('fullscreenchange', () => {
    if (!document.fullscreenElement) {
      if (ytPlayer && ytPlayer.stopVideo) ytPlayer.stopVideo();
      stage.style.display = 'none';
    }
  });
</script>