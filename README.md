<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>ANHDEPZAI</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@600;700&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html, body {
    height: 100%;
  }

  body {
    font-family: 'Inter', sans-serif;
    background: #0a0a1a;
    overflow: hidden;
  }

  .bg-scene {
    position: fixed;
    inset: 0;
    z-index: 0;
    background: linear-gradient(135deg, #0d0d2b 0%, #0a1628 35%, #0d1f1a 65%, #160a2b 100%);
  }

  .orb {
    position: absolute;
    border-radius: 50%;
    filter: blur(80px);
    opacity: 0.55;
    animation: drift linear infinite;
  }
  .orb-1 { width: 520px; height: 520px; background: radial-gradient(circle, #7c3aed, transparent 70%); top: -120px; left: -80px; animation-duration: 20s; }
  .orb-2 { width: 400px; height: 400px; background: radial-gradient(circle, #1d4ed8, transparent 70%); top: 10%; right: -60px; animation-duration: 25s; animation-delay: -8s; }
  .orb-3 { width: 340px; height: 340px; background: radial-gradient(circle, #065f46, transparent 70%); bottom: 5%; left: 20%; animation-duration: 18s; animation-delay: -5s; }
  .orb-4 { width: 260px; height: 260px; background: radial-gradient(circle, #9d174d, transparent 70%); bottom: 15%; right: 10%; animation-duration: 22s; animation-delay: -12s; }

  @keyframes drift {
    0%   { transform: translate(0, 0) scale(1); }
    33%  { transform: translate(40px, -30px) scale(1.08); }
    66%  { transform: translate(-25px, 40px) scale(0.95); }
    100% { transform: translate(0, 0) scale(1); }
  }

  main {
    position: relative;
    z-index: 1;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 0 24px;
  }

  h1 {
    font-size: clamp(40px, 11vw, 132px);
    font-weight: 700;
    letter-spacing: -0.02em;
    line-height: 1.1;
    white-space: nowrap;
  }

  .slide-in {
    display: inline-block;
    background: linear-gradient(135deg, #c4b5fd 0%, #60a5fa 50%, #34d399 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    animation: slideRight 3.5s ease-out infinite;
  }

  @keyframes slideRight {
    0%   { transform: translateX(-80px); opacity: 0; }
    35%  { transform: translateX(0); opacity: 1; }
    80%  { transform: translateX(0); opacity: 1; }
    100% { transform: translateX(80px); opacity: 0; }
  }

  @media (prefers-reduced-motion: reduce) {
    .orb, .slide-in { animation: none; }
  }
</style>
</head>
<body>

<div class="bg-scene">
  <div class="orb orb-1"></div>
  <div class="orb orb-2"></div>
  <div class="orb orb-3"></div>
  <div class="orb orb-4"></div>
</div>

<main>
  <h1><span class="slide-in">ANHDEPZAI</span></h1>
</main>

</body>
</html>
