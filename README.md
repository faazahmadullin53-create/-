<!doctype html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>для тебя 🌸</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      background: #0d0609;
      color: #f5e9ee;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      height: 100dvh;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      padding: 24px 14px 18px;
    }
    .title {
      font-size: 20px;
      letter-spacing: 0.04em;
      opacity: 0.92;
      z-index: 2;
    }
    canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
    }
    .code-card {
      position: relative;
      z-index: 2;
      width: 100%;
      max-width: 440px;
      height: 165px;
      background: rgba(18, 17, 22, 0.88);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 14px;
      backdrop-filter: blur(10px);
      overflow: hidden;
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.55);
    }
    .code-bar {
      display: flex;
      align-items: center;
      gap: 6px;
      padding: 9px 12px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.07);
      font-size: 12px;
      color: #a89fa6;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    }
    .dot { width: 9px; height: 9px; border-radius: 50%; }
    .r { background: #ff5f56; } .y { background: #ffbd2e; } .g { background: #27c93f; }
    pre {
      padding: 10px 12px;
      font-size: 11px;
      line-height: 1.45;
      color: #d7c7cf;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      transform: translateY(var(--scroll, 0px));
      white-space: pre;
    }
  </style>
</head>
<body>
  <div class="title">для тебя:</div>
  <canvas id="c"></canvas>
  <div class="code-card">
    <div class="code-bar">
      <span class="dot r"></span><span class="dot y"></span><span class="dot g"></span>
      <span style="margin-left:6px">bloom.py — main()</span>
    </div>
    <pre id="code">def petal(layer, i, u, v, bloom):
    phi = 2 * math.pi * i / k + layer * 0.07
    tilt = mix(0.06, 0.30 + layer * 0.21, ease(bloom))
    a = tilt + curl(layer, bloom) * u * u
    width = length * math.sin(math.pi * u) ** 0.75
    return rotate(phi, along(u * length, a), v * width)

def shade(normal, light=(-0.45, -0.70, 0.55)):
    diffuse = max(0.0, dot(normal, light))
    rim = (1 - abs(normal.y)) ** 2 * 0.35
    return 0.10 + 0.78 * diffuse + rim

def render(screen, t):
    bloom = ease((t - 0.7) / 4.3)
    zbuf = [math.inf] * screen.cols
    for layer, (k, _) in enumerate(LAYERS):
        for i in range(k):
            p, n = petal(layer, i, u, v, bloom)
            screen.glow(radius=5, strength=0.55)

def dissolve(screen, t):
    for p in screen.particles():
        p.vx += 60 * dt
        p.fade(1.7)

screen = Screen(title="для тебя:")
while screen.open:
    t = screen.time % 15
    render(screen, t) if t < 10.6 else dissolve(screen, t)</pre>
  </div>

  <script>
    const canvas = document.getElementById("c");
    const ctx = canvas.getContext("2d");
    const codeEl = document.getElementById("code");
    let w, h, dpr;

    function resize() {
      dpr = Math.min(window.devicePixelRatio || 1, 2);
      w = canvas.width = innerWidth * dpr;
      h = canvas.height = innerHeight * dpr;
    }
    addEventListener("resize", resize);
    resize();

    const glyphs = "✦✧·*+° RoseLove ";
    const particles = Array.from({ length: 1400 }, (_, idx) => {
      const t = idx / 1400;
      const angle = idx * 2.3999632; // золотой угол для лепестков
      const r = Math.sqrt(t);
      return {
        angle,
        r,
        layer: Math.floor(t * 6),
        glyph: glyphs[idx % glyphs.length],
        vx: (Math.random() - 0.5) * 1.8,
        vy: (Math.random() - 0.5) * 1.8 - 0.4,
        phase: Math.random() * Math.PI * 2,
        size: 9 + (1 - r) * 8
      };
    });

    const start = performance.now();
    function frame(now) {
      const t = ((now - start) / 1000) % 15;
      const dissolve = t > 10.6 ? Math.min(1, (t - 10.6) / 2.8) : 0;
      const bloom = Math.min(1, Math.max(0, (t - 0.4) / 4.2));

      ctx.fillStyle = "rgba(13, 6, 9, 0.28)";
      ctx.fillRect(0, 0, w, h);

      const cx = w * 0.5;
      const cy = h * 0.43;
      const baseRadius = Math.min(w, h) * 0.34 * (0.35 + 0.65 * bloom);

      // мягкое свечение центра
      const grad = ctx.createRadialGradient(cx, cy, 10, cx, cy, baseRadius * 1.2);
      grad.addColorStop(0, `rgba(255, 65, 95, ${0.22 * (1 - dissolve)})`);
      grad.addColorStop(1, "rgba(13, 6, 9, 0)");
      ctx.fillStyle = grad;
      ctx.beginPath();
      ctx.arc(cx, cy, baseRadius * 1.2, 0, Math.PI * 2);
      ctx.fill();

      ctx.textAlign = "center";
      ctx.textBaseline = "middle";

      for (const p of particles) {
        const petalWave = 1 + 0.22 * Math.sin(p.angle * 5 + p.layer * 0.7);
        const rad = p.r * baseRadius * petalWave;
        let x = cx + Math.cos(p.angle + t * 0.12) * rad;
        let y = cy + Math.sin(p.angle + t * 0.12) * rad * 0.92;

        if (dissolve > 0) {
          x += p.vx * dissolve * 190 * dpr;
          y += (p.vy * dissolve * 190 + Math.sin(t * 3 + p.phase) * 18 * dissolve) * dpr;
        }

        const alpha = Math.max(0, (0.25 + 0.75 * (1 - p.r * 0.5)) * (1 - dissolve * 0.92));
        const red = Math.round(170 + 85 * (1 - p.r));
        const green = Math.round(18 + 45 * p.r);
        ctx.fillStyle = `rgba(${red}, ${green}, 58, ${alpha})`;
        ctx.font = `${Math.round(p.size * dpr)}px monospace`;
        ctx.fillText(p.glyph, x, y);
      }

      // плавный скролл окна кода
      const scrollPx = -Math.min(240, Math.max(0, (t - 1.5) * 22));
      codeEl.style.setProperty("--scroll", `${scrollPx}px`);

      requestAnimationFrame(frame);
    }
    requestAnimationFrame(frame);
  </script>
</body>
</html>
