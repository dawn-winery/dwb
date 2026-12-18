---
layout: post
title:  "KRypt0n_ is stepping down"
date:   2026-12-15 17:43:00 +0000
categories: Management
---

<div id="rr-wrap" style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; margin-bottom: 1.5rem; background: #000; cursor: pointer;">
  <iframe
    id="rr-player"
    src="https://www.youtube.com/embed/dQw4w9WgXcQ?autoplay=1&amp;mute=1&amp;controls=0&amp;loop=1&amp;playlist=dQw4w9WgXcQ&amp;playsinline=1&amp;rel=0&amp;iv_load_policy=3&amp;disablekb=1&amp;fs=0&amp;enablejsapi=1"
    title="Rick Astley - Never Gonna Give You Up"
    style="position: absolute; top: -12%; left: -6%; width: 112%; height: 124%; border: 0; pointer-events: none;"
    allow="autoplay; encrypted-media; picture-in-picture">
  </iframe>
</div>

<script>
  (function () {
    var wrap = document.getElementById('rr-wrap');
    var frame = document.getElementById('rr-player');

    function command(func) {
      frame.contentWindow.postMessage(JSON.stringify({ event: 'command', func: func, args: [] }), '*');
    }

    // Browsers block sound until the visitor interacts with the page. Taps, clicks
    // and key presses count as interaction; mouse movement alone does not.
    // The video starts muted, and the first interaction anywhere on the page unmutes it.
    var unlocked = false;
    function unlock() {
      if (unlocked) return;
      unlocked = true;
      command('unMute');
      command('playVideo');
      wrap.style.cursor = 'default';
      ['pointerdown', 'touchstart', 'keydown'].forEach(function (type) {
        document.removeEventListener(type, unlock, true);
      });
    }
    ['pointerdown', 'touchstart', 'keydown'].forEach(function (type) {
      document.addEventListener(type, unlock, true);
    });
  })();
</script>
