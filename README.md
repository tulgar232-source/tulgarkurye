<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>TULGAR KURYE</title>
<meta name="description" content="Kocaeli içi moto, arabalı, acil, VIP ve şehirler arası kurye. Fiyat hesapla, çağır, haritadan takip et." />
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Figtree:wght@400;500;600;700&family=Newsreader:opsz,wght@6..72,500;6..72,600&display=swap" rel="stylesheet" />
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' rx='8' fill='%231f3d32'/%3E%3Cpath d='M7 22c4-8 6-8 9-4s5 2 9-6' fill='none' stroke='%23f3efe6' stroke-width='1.8' stroke-linecap='round'/%3E%3Ccircle cx='22' cy='11' r='2.2' fill='%23FF7A00'/%3E%3Ccircle cx='8' cy='22' r='1.6' fill='%2322C55E'/%3E%3C/svg%3E" />
<style>
  :root {
    --ink:#1c1915; --muted:#6b645b; --line:#e3dcd0; --bg:#f3efe6; --card:#fffcf7;
    --forest:#1f3d32; --forest-2:#163028; --copper:#8c4a2f; --green:#1f6b4a; --red:#9d2c2c;
    --orange:#FF7A00; --lime:#22C55E;
    --shadow: 0 18px 40px rgba(28,25,21,.06);
  }
  * { box-sizing: border-box; }
  [hidden] { display: none !important; }
  html, body { margin: 0; }
  body { font-family: Figtree, "Segoe UI", sans-serif; color: var(--ink); background-color: var(--bg); font-size: 16px; line-height: 1.5;
    background-image:
      radial-gradient(circle, rgba(31,61,50,.16) .7px, transparent .9px),
      linear-gradient(rgba(31,61,50,.045) 1px, transparent 1px),
      linear-gradient(90deg, rgba(31,61,50,.04) 1px, transparent 1px);
    background-size: 18px 18px, 92px 92px, 92px 92px;
    background-attachment: fixed; }
  button, input, select, textarea { font: inherit; color: inherit; }
  button { cursor: pointer; }
  a { color: inherit; }
  :focus-visible { outline: 2px solid var(--forest); outline-offset: 2px; }
  .wrap { width: min(1160px, calc(100% - 40px)); margin: 0 auto; }
  header.top { position: sticky; top: 0; z-index: 20; background: rgba(255,252,247,.92); backdrop-filter: blur(10px); border-bottom: 1px solid var(--line); }
  .bar { display: flex; align-items: center; gap: 18px; min-height: 84px; position: relative; }
  .logo { display: flex; flex-direction: row; align-items: center; gap: 8px; background: none; border: 0; padding: 6px 0; font-family: Figtree, sans-serif; font-weight: 800; letter-spacing: .12em; font-size: 13px; line-height: 1.05; color: var(--forest); white-space: nowrap; text-align: left; }
  .logo small { display: block; letter-spacing: .22em; font-size: 10px; color: var(--orange); margin-top: 3px; }
  .brand-mark { display: block; flex: none; }
  .topnav { display: flex; gap: 2px; flex: 1; min-width: 0; overflow: auto; scrollbar-width: none; }
  .topnav::-webkit-scrollbar { display: none; }
  .topnav button, .ghost { background: none; border: 0; padding: 8px 9px; border-radius: 8px; color: #3d3832; font-weight: 600; font-size: 14px; white-space: nowrap; }
  .topnav button.active { color: var(--forest); background: #e7f0ea; }
  .nav-side { color: var(--muted) !important; }
  .nav-side.active { color: var(--forest) !important; }
  .topnav button:hover, .ghost:hover { background: rgba(31,61,50,.06); }
  .bar-actions { display: flex; gap: 6px; align-items: center; flex: none; }
  .btn { border: 1px solid #cfc6b8; background: var(--card); color: var(--ink); border-radius: 8px; padding: 11px 16px; font-weight: 650; line-height: 1.1; }
  .btn:hover { border-color: #b7ad9e; }
  .btn.black { background: var(--forest); color: #f6f1e7; border-color: var(--forest); }
  .btn.black:hover { background: var(--forest-2); }
  .btn.orange { background: var(--orange); color: #1c1208; border-color: var(--orange); font-weight: 750; }
  .btn.orange:hover { filter: brightness(.96); }
  .btn.green { background: var(--lime); color: #083318; border-color: var(--lime); }
  .btn.small { padding: 8px 12px; font-size: 13px; }
  .burger { display: none; }
  main { padding-bottom: 88px; }
  .hero { display: grid; grid-template-columns: 1.05fr .95fr; gap: 40px; align-items: center; padding: 56px 0 28px; }
  h1, h2, h3, .big { font-family: Newsreader, Georgia, serif; font-weight: 560; }
  h1 { font-size: clamp(42px, 5.4vw, 68px); line-height: .98; letter-spacing: -0.03em; margin: 0 0 14px; color: var(--forest-2); }
  h2 { font-size: clamp(30px, 3.4vw, 42px); letter-spacing: -0.03em; line-height: 1.08; margin: 0 0 12px; color: var(--forest-2); }
  h3 { margin: 0 0 8px; font-size: 22px; letter-spacing: -0.02em; }
  .lede { font-size: 18px; color: #3f3a34; max-width: 42ch; margin: 0; }
  .eyebrow { font-size: 12px; letter-spacing: .16em; text-transform: uppercase; color: var(--copper); font-weight: 700; margin: 0 0 10px; }
  .row, .hero-actions { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 20px; align-items: center; }
  .rider-still { display: none; }
  .etas { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 22px; }
  .etas span { background: var(--card); border: 1px solid var(--line); border-radius: 999px; padding: 6px 11px; font-size: 13px; color: #3f3a34; }
  .map { position: relative; height: 380px; border-radius: 18px; overflow: hidden; border: 1px solid #d9d1c4; background:
    linear-gradient(rgba(31,61,50,.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(31,61,50,.05) 1px, transparent 1px),
    linear-gradient(165deg, #e4efe8, #f7f3ea 46%, #efe4d4); background-size: 28px 28px, 28px 28px, auto; box-shadow: var(--shadow); }
  .map svg.lines { position: absolute; inset: 0; width: 100%; height: 100%; }
  .map svg.lines line { stroke: var(--forest); stroke-width: .55; stroke-dasharray: 1.4 1.2; }
  .pin { position: absolute; transform: translate(-50%, 0); display: flex; flex-direction: column; align-items: center; pointer-events: none; z-index: 2; }
  .pin i { width: 12px; height: 12px; border-radius: 50%; background: var(--ink); border: 2px solid #fff; box-shadow: 0 2px 6px rgba(28,25,21,.25); }
  .pin em { margin-top: 5px; font-style: normal; font-size: 11px; font-weight: 700; letter-spacing: .02em; background: var(--card); border: 1px solid var(--line); padding: 2px 7px; border-radius: 999px; white-space: nowrap; }
  .pin.live { z-index: 3; }
  .pin.live i { background: var(--green); box-shadow: 0 0 0 7px rgba(31,107,74,.18); }
  .pin.to i { background: var(--copper); }
  .map-card { background: var(--card); border: 1px solid var(--line); border-radius: 14px; padding: 12px 14px; position: absolute; left: 14px; right: 14px; bottom: 14px; display: flex; justify-content: space-between; gap: 10px; align-items: center; z-index: 4; box-shadow: 0 8px 24px rgba(28,25,21,.08); }
  .band, .cards, .split, .kpis { display: grid; gap: 14px; }
  .band { grid-template-columns: repeat(4, 1fr); margin: 8px 0 28px; }
  .band a, .band div, .card, .panel, .quote { background: var(--card); border: 1px solid var(--line); border-radius: 16px; padding: 18px; }
  .band a { text-decoration: none; transition: border-color .15s ease; }
  .band a:hover, .card:hover { border-color: #c9bfb0; }
  .band strong { display: block; font-size: 15px; }
  .band span, .hint, .card p, .fine { color: var(--muted); margin: 4px 0 0; line-height: 1.5; }
  .fine { font-size: 13px; }
  .cards { grid-template-columns: repeat(3, 1fr); margin: 18px 0 8px; }
  .card b.price { display: block; margin: 14px 0 12px; font-family: Figtree, sans-serif; font-size: 26px; font-weight: 650; letter-spacing: -.02em; color: var(--forest); }
  .section { padding: 36px 0 8px; }
  .split { grid-template-columns: 1.2fr .8fr; align-items: start; gap: 18px; }
  .fields { display: grid; grid-template-columns: 1fr 1fr; gap: 12px 14px; }
  .field { display: flex; flex-direction: column; gap: 6px; }
  .field.wide { grid-column: 1 / -1; }
  .field span { font-size: 12px; color: #514b44; font-weight: 650; letter-spacing: .02em; }
  input, select, textarea { background: #fff; border: 1px solid #d5cec2; border-radius: 10px; padding: 11px 12px; width: 100%; min-height: 44px; }
  textarea { min-height: 76px; resize: vertical; }
  input:focus, select:focus, textarea:focus { outline: none; border-color: var(--forest); box-shadow: 0 0 0 3px rgba(31,61,50,.12); }
  .check { display: flex; gap: 8px; align-items: center; min-height: 44px; font-weight: 600; }
  .check input { width: 18px; height: 18px; min-height: 0; }
  .panel + .panel { margin-top: 14px; }
  .quote { position: sticky; top: 88px; box-shadow: var(--shadow); }
  .quote .btn, .quote .btn.green { width: 100%; margin-top: 8px; text-align: center; text-decoration: none; display: block; }
  .big { font-family: Figtree, sans-serif; font-weight: 650; font-size: 40px; letter-spacing: -.03em; line-height: 1; margin: 4px 0; color: var(--forest-2); }
  .quote ul { list-style: none; padding: 0; margin: 12px 0 14px; }
  .quote li { display: flex; justify-content: space-between; gap: 12px; padding: 8px 0; border-bottom: 1px solid var(--line); font-size: 14px; }
  .error { color: var(--red); min-height: 1.2em; font-size: 14px; }
  .badge { display: inline-flex; align-items: center; border-radius: 999px; padding: 4px 9px; font-size: 12px; font-weight: 700; white-space: nowrap; }
  .badge.wait { background: #f6ead2; color: #7a5410; }
  .badge.run { background: #e5eee9; color: #1f3d32; }
  .badge.ok { background: #e3f2e8; color: #14613a; }
  .badge.bad { background: #f8e6e2; color: #8d2a22; }
  .badge.mute { background: #eeeae3; color: #5c564e; }
  .job, .order { background: var(--card); border: 1px solid var(--line); border-radius: 16px; padding: 16px; margin: 10px 0; }
  .order .map { height: 280px; margin-top: 12px; box-shadow: none; }
  .who { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin: 12px 0; font-size: 14px; }
  .who div { background: #f7f3eb; border-radius: 12px; padding: 10px 12px; }
  .who b { display: block; color: var(--muted); font-size: 11px; font-weight: 700; letter-spacing: .08em; text-transform: uppercase; margin-bottom: 4px; }
  .steps, .tl { list-style: none; margin: 8px 0 0; padding: 0; }
  .steps li { display: grid; grid-template-columns: 42px 1fr; gap: 12px; padding: 12px 0; border-bottom: 1px solid var(--line); }
  .steps span { font-family: Newsreader, Georgia, serif; font-size: 20px; color: var(--copper); }
  .steps p { margin: 2px 0 0; color: var(--muted); font-size: 14px; }
  .tl li { display: grid; grid-template-columns: 108px 1fr; gap: 10px; font-size: 14px; padding: 7px 0; border-bottom: 1px solid var(--line); }
  .tl span { color: var(--muted); }
  .code { font-family: "Segoe UI", ui-monospace, monospace; letter-spacing: .02em; }
  .kpis { grid-template-columns: repeat(4, 1fr); margin-bottom: 16px; }
  .stat { background: #f7f3eb; border-radius: 14px; padding: 14px; }
  .stat b { display: block; font-family: Figtree, sans-serif; font-size: 24px; font-weight: 650; color: var(--forest); }
  .stat span { color: var(--muted); font-size: 12px; }
  .board { display: grid; grid-template-columns: repeat(4, minmax(200px, 1fr)); gap: 12px; }
  .col { background: #efeae1; border-radius: 14px; padding: 12px; }
  .col h3 { font-family: Figtree, sans-serif; font-size: 14px; letter-spacing: .04em; text-transform: uppercase; }
  .mini { background: var(--card); border-radius: 12px; padding: 10px; margin-bottom: 8px; font-size: 13px; border: 1px solid var(--line); }
  .faq button.q { width: 100%; text-align: left; background: var(--card); border: 1px solid var(--line); border-radius: 12px; padding: 14px 16px; margin-bottom: 8px; font-weight: 650; display: flex; justify-content: space-between; gap: 12px; }
  .faq button.q::after { content: "+"; color: var(--copper); font-family: Newsreader, serif; font-size: 22px; line-height: 1; }
  .faq .a { padding: 0 4px 16px; color: #3f3a34; max-width: 68ch; }
  .refs { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin: 8px 0 16px; }
  .refs div { background: var(--card); border: 1px solid var(--line); border-radius: 12px; padding: 18px 16px; font-weight: 650; }
  .wa { position: fixed; right: 18px; bottom: 18px; z-index: 25; background: var(--lime); color: #083318; border-radius: 999px; padding: 12px 16px; font-weight: 700; text-decoration: none; box-shadow: 0 12px 28px rgba(34,197,94,.28); }
  .stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 14px; margin: 8px 0 28px; }
  .stats article { background: var(--card); border: 1px solid var(--line); border-radius: 16px; padding: 18px 16px; transition: transform .18s ease, box-shadow .18s ease; }
  .stats article:hover { transform: translateY(-4px); box-shadow: var(--shadow); }
  .stats b { display: block; font-family: Figtree, sans-serif; font-size: 28px; font-weight: 750; letter-spacing: -.03em; color: var(--forest); }
  .stats span { color: var(--muted); font-size: 14px; }
  .live { position: relative; height: 390px; border-radius: 18px; overflow: hidden; border: 1px solid #d9d1c4; background:
    linear-gradient(rgba(31,61,50,.06) 1px, transparent 1px),
    linear-gradient(90deg, rgba(31,61,50,.06) 1px, transparent 1px),
    linear-gradient(165deg, #e5f2eb, #f7f3ea 48%, #efe4d2); background-size: 22px 22px, 22px 22px, auto; box-shadow: var(--shadow); }
  .live svg.stage { position: absolute; inset: 0; width: 100%; height: 100%; }
  .live-badge { position: absolute; top: 14px; left: 14px; z-index: 3; background: var(--lime); color: #083318; border-radius: 999px; padding: 5px 10px; font-size: 12px; font-weight: 800; display: inline-flex; align-items: center; gap: 6px; }
  .live-badge i { width: 8px; height: 8px; border-radius: 50%; background: #083318; animation: blink 1.4s ease-in-out infinite; }
  .route-draw { animation: dash 1.1s linear infinite; }
  .live-foot { position: absolute; left: 14px; right: 14px; bottom: 14px; z-index: 3; background: var(--card); border: 1px solid var(--line); border-radius: 14px; padding: 12px 14px; }
  .live-foot b { display: block; }
  .prog { height: 6px; border-radius: 99px; background: #efe8dc; margin-top: 8px; overflow: hidden; }
  .prog span { display: block; height: 100%; width: 18%; background: var(--lime); animation: fill 9s linear infinite; }
  .svc-grid, .why { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; }
  .why article b { display: block; margin-bottom: 4px; }
  .quick .quick-fields { grid-template-columns: 1.15fr 1.15fr 1fr 1fr; }
  .quick-foot { display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap; margin-top: 12px; }
  .pulse { position: fixed; right: 18px; bottom: 76px; z-index: 24; max-width: min(280px, calc(100% - 36px)); background: var(--forest-2); color: #f6f1e7; border-radius: 12px; padding: 10px 12px 10px 28px; font-size: 13px; font-weight: 650; box-shadow: 0 10px 24px rgba(22,48,40,.2); }
  .pulse::before { content: ""; position: absolute; left: 12px; top: 16px; width: 8px; height: 8px; border-radius: 50%; background: var(--lime); }
  .legal p { max-width: 62ch; }
  .fleet-edit { margin-top: 8px; }
  .svc { transition: transform .18s ease, border-color .18s ease; }
  .svc:hover { transform: translateY(-4px); border-color: #c9bfb0; }
  .ico { width: 42px; height: 42px; border-radius: 12px; background: #eef6f1; color: var(--forest); display: grid; place-items: center; margin-bottom: 10px; }
  .ico svg { width: 24px; height: 24px; }
  .eta-line { font-size: 14px; }
  .eta-line b { color: var(--forest); }
  .reviews { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; }
  .reviews blockquote { margin: 0; background: var(--card); border: 1px solid var(--line); border-radius: 16px; padding: 18px; }
  .reviews .gold { color: #a16207; letter-spacing: .08em; font-size: 14px; }
  .trust h2 { max-width: 18ch; }
  .marks { display: grid; grid-template-columns: 1.4fr repeat(3, 1fr); gap: 10px; }
  .mark { background: var(--card); border: 1px solid var(--line); border-radius: 14px; min-height: 72px; display: flex; align-items: center; justify-content: center; gap: 10px; padding: 12px; font-weight: 750; letter-spacing: -.02em; }
  .mark { justify-content: flex-start; text-align: left; gap: 12px; }
  .mono { width: 40px; height: 40px; border-radius: 10px; background: var(--forest); color: #f6f1e7; display: grid; place-items: center; font-size: 12px; font-weight: 800; letter-spacing: .04em; flex: none; }
  .mark b { display: block; font-size: 14px; }
  .mark em { font-style: normal; color: var(--muted); font-size: 12px; font-weight: 550; }
  .reviews cite { display: block; margin-top: 12px; font-style: normal; font-size: 13px; color: #3f3a34; }
  .reviews cite b { color: var(--forest); }
  @keyframes dash { to { stroke-dashoffset: -26; } }
  @keyframes fill { 0% { width: 12%; } 100% { width: 88%; } }
  @keyframes blink { 50% { opacity: .35; } }
  @media (prefers-reduced-motion: reduce) {
    .route-draw, .prog span, .live-badge i, .stats article, .svc { animation: none; transition: none; }
    .rider-move { display: none; }
    .rider-still { display: block; }
  }
  footer.site { background: var(--forest-2); color: #efe8dc; padding: 40px 0 28px; }
  footer.site a, footer.site button { color: #efe8dc; background: none; border: 0; padding: 0; display: block; text-align: left; margin: 6px 0; font-size: 14px; }
  footer.site a:hover, footer.site button:hover { color: #fff; }
  footer.site strong { display: block; margin-bottom: 8px; font-size: 13px; letter-spacing: .12em; text-transform: uppercase; color: #c9b59a; }
  .foot-brand { display: flex; align-items: center; gap: 10px; color: #f6f1e7; font-weight: 800; letter-spacing: .12em; margin-bottom: 10px; }
  .foot-brand small { display: block; color: var(--orange); letter-spacing: .22em; font-size: 10px; margin-top: 3px; }
  footer.site a em { font-style: normal; color: #c9b59a; font-size: 12px; }
  .foot { display: grid; grid-template-columns: 1.5fr 1fr 1fr 1fr; gap: 24px; }
  .foot p { margin: 6px 0; color: #d9d0c3; }
  .overlay { position: fixed; inset: 0; background: rgba(22,20,16,.46); display: grid; place-items: center; padding: 16px; z-index: 40; }
  .sheet { background: var(--card); color: var(--ink); width: min(520px, 100%); border-radius: 16px; padding: 20px; max-height: min(90vh, 760px); overflow: auto; }
  #toasts { position: fixed; left: 16px; bottom: 16px; z-index: 50; display: flex; flex-direction: column; gap: 8px; }
  .toast { background: var(--forest-2); color: #f6f1e7; padding: 12px 14px; border-radius: 10px; max-width: 300px; }
  .inline { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 8px; align-items: center; }
  .inline input, .inline select { flex: 1; min-width: 140px; width: auto; }
  table { width: 100%; border-collapse: collapse; font-size: 14px; }
  td, th { text-align: left; padding: 10px 6px; border-bottom: 1px solid var(--line); vertical-align: middle; }
  th { font-size: 12px; letter-spacing: .06em; text-transform: uppercase; color: var(--muted); font-weight: 700; }
  .stars button { background: none; border: 0; font-size: 18px; color: #c8bfb2; padding: 0 1px; }
  .stars button.on { color: #a16207; }
  @media (max-width: 980px) {
    .wrap { width: min(1160px, calc(100% - 28px)); }
    .burger { display: inline-flex; }
    .topnav { display: none; }
    .topnav.open { display: flex; position: absolute; z-index: 30; top: calc(100% + 1px); left: 50%; transform: translateX(-50%); width: 100vw; background: var(--card); border-bottom: 1px solid var(--line); padding: 8px 12px 14px; flex-direction: column; box-shadow: var(--shadow); }
    .topnav.open button { text-align: left; padding: 12px 10px; font-size: 16px; border-radius: 8px; }
  .topnav.open .nav-side { border-top: 1px solid var(--line); }
    .hero, .band, .cards, .split, .fields, .who, .kpis, .foot, .refs, .stats, .svc-grid, .why, .reviews, .marks { grid-template-columns: 1fr; }
    .hero-actions { flex-direction: column; }
    .hero-actions .btn, .hero-actions a { width: 100%; text-align: center; }
    .hero { padding-top: 12px; gap: 16px; }
    .quick .quick-fields { grid-template-columns: 1fr; }
    h1 { font-size: 34px; margin-bottom: 8px; }
    .logo { font-size: 12px; letter-spacing: .08em; }
    .live { height: 280px; }
    .marks { grid-template-columns: 1fr 1fr; }
    .mark.feature { grid-column: 1 / -1; }
    .board { grid-template-columns: repeat(4, minmax(230px, 78vw)); overflow-x: auto; padding-bottom: 6px; }
    .bar-actions .hide-sm { display: none; }
    .quote { position: static; }
    .map { height: 300px; }
    .big { font-size: 36px; }
    .tl li { grid-template-columns: 84px 1fr; }
  }
  @media print {
    body * { visibility: hidden; }
    .sheet, .sheet * { visibility: visible; }
    .overlay { position: static; background: #fff; }
    .no-print { display: none !important; }
  }
</style>
</head>
<body>
<div id="app"></div>
<div id="toasts" aria-live="polite"></div>
<div id="pulse" class="pulse" aria-live="polite"></div>
<script>
const KEY = "rotakurye-v3";
const COMPANY = {
  legal: "Tulgar Kurye Lojistik A.Ş.",
  phone: "0850 455 00 90",
  phoneHref: "tel:+908504550090",
  wa: "905324550090",
  email: "merhaba@tulgarkurye.com",
  address: "Ömerağa Mah. Ankara Cad. No:42, İzmit / Kocaeli",
  hours: "7/24 çağrı"
};
const MENU = [
  ["anasayfa", "Ana Sayfa"], ["hizmetler", "Hizmetler"], ["fiyat", "Fiyat Hesapla"], ["cagir", "Kurye Çağır"],
  ["takip", "Takip Et"], ["kurumsal", "Kurumsal"], ["hakkimizda", "Hakkımızda"], ["iletisim", "İletişim"]
];
const ROUTES = {
  anasayfa: "Ana Sayfa", hizmetler: "Hizmetler", fiyat: "Fiyat Hesapla", cagir: "Kurye Çağır",
  takip: "Takip Et", kurumsal: "Kurumsal", hakkimizda: "Hakkımızda", sss: "Sık Sorulan Sorular",
  iletisim: "İletişim", musteri: "Müşteri paneli", kurye: "Kurye paneli", yonetim: "Yönetici paneli",
  giris: "Yönetici girişi", kvkk: "KVKK", gizlilik: "Gizlilik Politikası", sartlar: "Kullanım Şartları",
  yok: "Sayfa bulunamadı"
};
const ALIAS = { gonderi: "cagir", gonderiler: "musteri", operasyon: "yonetim" };
const ZONES = [["Gebze",12,52],["Çayırova",8,62],["Darıca",18,70],["Dilovası",28,60],["Körfez",40,54],["Derince",52,50],["İzmit",64,46],["Başiskele",72,60],["Kartepe",86,52],["Gölcük",56,74],["Karamürsel",34,86],["Kandıra",78,10]];
const CITIES = ["Kocaeli","Sakarya","Yalova","Bursa","Bilecik","Ankara","İzmir","Antalya"];
const SERVICES = [
  { id:"moto", title:"Moto Kurye", eta:"30–45 dk", from:69, vehicle:"moto", urgent:false, size:"kucuk", text:"Evrak ve küçük paket. İlçeler arası kısa hat." },
  { id:"araba", title:"Arabalı Kurye", eta:"45–90 dk", from:139, vehicle:"araba", urgent:false, size:"buyuk", text:"Koli ve birden fazla paket. Kapıdan kapıya." },
  { id:"acil", title:"Acil Kurye", eta:"20–35 dk", from:149, vehicle:"moto", urgent:true, size:"kucuk", text:"İlk müsait kurye. Trafik uygunsa daha kısa." },
  { id:"vip", title:"VIP Kurye", eta:"Randevulu", from:289, vehicle:"vip", urgent:false, size:"kucuk", text:"Tek işe ayrılmış araç. Adınız paylaşılmaz." },
  { id:"sehir", title:"Şehirler Arası Kurye", eta:"24–48 saat", from:390, vehicle:"sehir", urgent:false, size:"orta", text:"Kocaeli çıkışlı. Sakarya, Yalova, Bursa, Bilecik, Ankara, İzmir, Antalya." },
  { id:"evrak", title:"Evrak ve Paket Taşıma", eta:"Aynı gün", from:69, vehicle:"moto", urgent:false, size:"zarf", text:"Sözleşme, zarf ve küçük koli. Aynı gün penceresi." }
];
const VEHICLES = [
  { id:"moto", label:"Moto", base:69, per:6 },
  { id:"araba", label:"Araba", base:139, per:9 },
  { id:"vip", label:"VIP", base:289, per:12 },
  { id:"sehir", label:"Şehirler arası", base:390, per:0 }
];
const SIZES = [
  { id:"zarf", label:"Zarf / evrak", add:0, note:"Belge" },
  { id:"kucuk", label:"Küçük paket", add:15, note:"30 cm'e kadar" },
  { id:"orta", label:"Orta paket", add:35, note:"50 cm'e kadar" },
  { id:"buyuk", label:"Büyük paket", add:70, note:"Arabalı kurye uygun" }
];
const STATUS = {
  olusturuldu:["Talep alındı","wait"], atandi:["Kurye atandı","run"], alima:["Alıma gidiyor","run"],
  alindi:["Paket alındı","ok"], teslimatta:["Teslimata gidiyor","run"], teslim:["Teslim edildi","ok"],
  basarisiz:["Teslim edilemedi","bad"], iade:["İade talebi","wait"], "iade-alim":["İade alımında","run"],
  "iade-tamam":["İade tamamlandı","ok"], iptal:["İptal edildi","mute"]
};
const FAIL_PICKUP = ["Gönderici adreste yok","Paket hazır değil","Alım adresi hatalı"];
const FAIL_DROP = ["Alıcı adreste yok","Telefon açılmadı","Adres hatalı","Paket kabul edilmedi","İşyeri kapalı"];
const DRIVING = new Set(["alima","teslimatta","iade-alim"]);
const DONE = new Set(["teslim","iptal","iade-tamam"]);
const CITY_KM = {"Kocaeli|Ankara":340,"Kocaeli|İzmir":380,"Kocaeli|Bursa":130,"Kocaeli|Antalya":600,"Kocaeli|Sakarya":45,"Kocaeli|Yalova":55,"Kocaeli|Bilecik":150,"Ankara|İzmir":580,"Ankara|Bursa":380,"Ankara|Antalya":480,"Ankara|Sakarya":300,"Ankara|Yalova":380,"Ankara|Bilecik":190,"Bursa|İzmir":320,"Bursa|Antalya":480,"Bursa|Sakarya":160,"Bursa|Yalova":70,"Bursa|Bilecik":100,"İzmir|Antalya":420,"İzmir|Sakarya":420,"İzmir|Yalova":380,"İzmir|Bilecik":400,"Antalya|Sakarya":640,"Antalya|Yalova":580,"Antalya|Bilecik":450,"Sakarya|Yalova":90,"Sakarya|Bilecik":120,"Yalova|Bilecik":140};
const ago = (m) => Date.now() - m * 60000;

function defaultDraft() {
  return { senderName:"", senderPhone:"", senderEmail:"", senderDistrict:"Gebze", senderAddress:"", receiverName:"", receiverPhone:"", receiverDistrict:"İzmit", receiverAddress:"", fromCity:"Kocaeli", toCity:"Bursa", vehicle:"moto", urgent:false, size:"kucuk", note:"", payMethod:"online" };
}
function sampleDraft() {
  return { ...defaultDraft(), senderName:"Ayşe Yılmaz", senderPhone:"05321234567", senderEmail:"ayse@ornek.com", senderDistrict:"Gebze", senderAddress:"Hacıhalil Mah. Atatürk Cad. No:18 D:3", receiverName:"Mehmet Demir", receiverPhone:"05429887766", receiverDistrict:"İzmit", receiverAddress:"Ömerağa Mah. Alemdar Cad. No:27 K:4", vehicle:"moto", urgent:true, size:"orta", note:"Kapıcıya bırakılmasın", payMethod:"online" };
}
function person(name, phone, email, district, address) { return { name, phone, email: email || "", district, address }; }
function orderSeed(p) {
  return { vehicle:"moto", urgent:false, size:"kucuk", note:"", pay:{ method:"kapida-nakit", provider:"", last4:"", status:"kapida" }, proof:"", rating:null, failReason:"", failStage:"", finishedAt:null, courierId:null, intercity:false, ...p };
}
function seedCouriers() {
  return [
    { id:"c1", name:"Emre Kaya", phone:"05330001122", vehicle:"Motor", plate:"41 RK 192", zone:"Gebze", status:"yolda", deliveriesToday:5, earnings:280, cash:0, card:0 },
    { id:"c2", name:"Selin Acar", phone:"05331112233", vehicle:"Motor", plate:"41 RT 441", zone:"İzmit", status:"yolda", deliveriesToday:8, earnings:460, cash:320, card:0 },
    { id:"c3", name:"Mert Uslu", phone:"05332223344", vehicle:"Araba", plate:"41 YL 018", zone:"Körfez", status:"musait", deliveriesToday:3, earnings:190, cash:0, card:140 },
    { id:"c4", name:"Deniz Koç", phone:"05334445566", vehicle:"Bisiklet", plate:"Şehir bisikleti", zone:"Gölcük", status:"molada", deliveriesToday:6, earnings:240, cash:0, card:0 },
    { id:"c5", name:"Aylin Şen", phone:"05335556677", vehicle:"Motor", plate:"41 KR 774", zone:"Darıca", status:"vardiya-disi", deliveriesToday:0, earnings:0, cash:0, card:0 }
  ];
}
function ev(status, minutes, note) { return { at: ago(minutes), status, note: note || "" }; }
function seedOrders() {
  return [
    orderSeed({ id:"o4", code:"RK-10441", createdAt:ago(90), status:"teslimatta", vehicle:"moto", urgent:true, size:"kucuk", courierId:"c2", price:164, km:42, eta:"28 dk", payout:57, note:"Resepsiyon teslim alır",
      sender:person("Gebze Kitabevi","02626445566","", "Gebze","Hacıhalil Mah. Atatürk Cad. No:40"),
      receiver:person("Can Öztürk","05324445566","", "İzmit","Yenişehir Mah. Demokrasi Blv. No:22"),
      timeline:[ev("olusturuldu",90,"Online sipariş"), ev("atandi",60,"Selin Acar"), ev("alindi",35,"Paket alındı"), ev("teslimatta",20,"Teslimata çıktı")] }),
    orderSeed({ id:"o1", code:"RK-10420", createdAt:ago(25), status:"olusturuldu", vehicle:"araba", size:"buyuk", price:248, km:48, eta:"64 dk", payout:87,
      sender:person("Darıca Hukuk","02627445566","", "Darıca","Kazım Karabekir Mah. İstasyon Cad. No:12"),
      receiver:person("Kerem Aydın","05443334455","", "Kartepe","Uzunçiftlik Mah. İzmit Cad. No:44"),
      pay:{ method:"online", provider:"paytr", last4:"4242", status:"odendi" },
      timeline:[ev("olusturuldu",25,"PayTR ile ödendi")] }),
    orderSeed({ id:"o3", code:"RK-10433", createdAt:ago(70), status:"alima", vehicle:"moto", size:"kucuk", courierId:"c1", price:151, km:22, eta:"42 dk", payout:53,
      sender:person("İzmit Çiçek","02623210022","", "İzmit","Körfez Mah. Ankara Cad. No:64"),
      receiver:person("Burcu Er","05421231212","", "Gölcük","Merkez Mah. Amiral Sağlam Cad. No:3"),
      timeline:[ev("olusturuldu",70,""), ev("atandi",40,"Emre Kaya"), ev("alima",12,"Alıma çıktı")] }),
    orderSeed({ id:"o7", code:"RK-10450", createdAt:ago(110), status:"basarisiz", vehicle:"moto", courierId:"c3", price:119, km:36, eta:"30 dk", payout:42, failReason:"Alıcı adreste yok", failStage:"teslim",
      sender:person("Körfez Eczanesi","02625223344","", "Körfez","Yeniyalı Mah. Sahil Cad. No:11"),
      receiver:person("Hande Yalçın","05336660011","", "Kandıra","Merkez Mah. Cumhuriyet Cad. No:15"),
      timeline:[ev("teslimatta",40,"Mert Uslu"), ev("basarisiz",15,"Alıcı adreste yok")] }),
    orderSeed({ id:"o5", code:"RK-10402", createdAt:ago(240), status:"teslim", vehicle:"moto", courierId:"c2", price:151, km:9, eta:"25 dk", payout:53, proof:"Selim Ak", finishedAt:ago(180), rating:5,
      sender:person("Çayırova Market","02626487711","", "Çayırova","Özgürlük Mah. E-5 Yanyol No:22"),
      receiver:person("Selim Ak","05415556677","", "Dilovası","Dilovası OSB 1. Cad. No:8"),
      timeline:[ev("teslim",180,"Teslim alan: Selim Ak")] })
  ];
}
function defaultState() {
  return {
    route:"anasayfa", navOpen:false, draft:defaultDraft(), trackQuery:"RK-10441", orderQuery:"", orderFilter:"aktif",
    activeCourier:"c1", orders:seedOrders(), couriers:seedCouriers(),
    notices:[
      { at:ago(20), channel:"sms", to:"05324445566", text:"RK-10441 paketiniz yolda. Kurye: Selin Acar." },
      { at:ago(20), channel:"email", to:"merhaba@gebzekitabevi.com", text:"RK-10441 teslimata çıktı." }
    ],
    activity:[{ at:ago(20), text:"RK-10441 · Selin Acar teslimata çıktı" }],
    ledger:[
      { at:ago(60*24*20), desc:"Nisan dönem faturası", amount:18640 },
      { at:ago(60*24*12), desc:"Havale tahsilatı", amount:-10000 },
      { at:ago(60*24*3), desc:"Mayıs ara taşımalar", amount:4200 }
    ],
    contract:null, bulk:[
      { from:"Gebze", to:"İzmit", size:"zarf", note:"Sözleşme" },
      { from:"Darıca", to:"Gölcük", size:"orta", note:"" },
      { from:"Derince", to:"Başiskele", size:"kucuk", note:"" }
    ],
    faq:null, checkout:null, payProvider:"paytr", sheet:null, confirm:null, contact:{ name:"", phone:"", message:"" }
  };
}
let state = load();
(function applyHash() {
  const raw = location.hash.slice(1);
  const route = ALIAS[raw] || raw;
  if (!raw) state.route = "anasayfa";
  else state.route = ROUTES[route] ? route : "yok";
  if (state.route === "yonetim" && sessionStorage.getItem("tulgar-admin") !== "1") state.route = "giris";
})();
function load() {
  try {
    const raw = localStorage.getItem(KEY);
    if (!raw) return defaultState();
    const parsed = JSON.parse(raw);
    if (!parsed.orders || !parsed.couriers) return defaultState();
    return Object.assign(defaultState(), parsed, { checkout:null, sheet:null, confirm:null, navOpen:false });
  } catch (e) { return defaultState(); }
}
function save() {
  const copy = { ...state };
  delete copy.checkout; delete copy.sheet; delete copy.confirm; delete copy.navOpen;
  try { localStorage.setItem(KEY, JSON.stringify(copy)); } catch (e) {}
}
function esc(s) { return String(s ?? "").replace(/[&<>"']/g, (c) => ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[c])); }
function money(n) { return new Intl.NumberFormat("tr-TR", { maximumFractionDigits:0 }).format(Math.round(n || 0)) + " TL"; }
function fmt(ts) { return new Date(ts).toLocaleString("tr-TR", { day:"2-digit", month:"short", hour:"2-digit", minute:"2-digit" }); }
function phonePretty(p) { const d = String(p).replace(/\D/g,""); return d.length === 11 ? d.replace(/(\d{4})(\d{3})(\d{2})(\d{2})/, "$1 $2 $3 $4") : p; }
function telHref(p) { return "tel:+90" + String(p).replace(/\D/g,"").replace(/^0/, ""); }
function okPhone(p) { const n = String(p).replace(/\D/g,"").length; return n === 10 || n === 11; }
function waLink(text) { return "https://wa.me/" + COMPANY.wa + "?text=" + encodeURIComponent(text || "Merhaba, kurye çağırmak istiyorum."); }
function zoneKm(a, b) {
  if (!a || !b) return 8;
  if (a === b) return 3;
  const A = ZONES.find((z) => z[0] === a), B = ZONES.find((z) => z[0] === b);
  if (!A || !B) return 8;
  return Math.max(4, Math.round(Math.hypot(A[1]-B[1], A[2]-B[2]) / 1.2));
}
function cityKm(a, b) { if (a === b) return 15; return CITY_KM[a+"|"+b] || CITY_KM[b+"|"+a] || 400; }
function vehicleBy(id) { return VEHICLES.find((v) => v.id === id) || VEHICLES[0]; }
function sizeBy(id) { return SIZES.find((s) => s.id === id) || SIZES[1]; }
function serviceTitle(id) { return (SERVICES.find((s) => s.id === id) || {}).title || vehicleBy(id).label; }
function courierById(id) { return state.couriers.find((c) => c.id === id); }
function courierName(id) { return courierById(id)?.name || "Atanmadı"; }
function computeQuote(d) {
  const vehicle = d.vehicle || "moto";
  const size = sizeBy(d.size);
  const lines = [];
  let km, eta;
  if (vehicle === "sehir") {
    km = cityKm(d.fromCity || "Kocaeli", d.toCity || "Bursa");
    const haul = Math.max(390, Math.round(km * 2.4));
    lines.push(["Şehirler arası taban", haul]);
    if (size.add) lines.push([size.label, size.add]);
    if (d.urgent) lines.push(["Öncelikli çıkış", Math.round(haul * 0.25)]);
    eta = d.urgent ? "Ertesi gün" : "24–48 saat";
  } else {
    const v = vehicleBy(vehicle);
    km = zoneKm(d.from || d.senderDistrict, d.to || d.receiverDistrict);
    lines.push([v.label + " açılış", v.base]);
    const dist = Math.max(0, km) * v.per;
    if (dist) lines.push(["Mesafe (" + km + " km)", dist]);
    if (size.add) lines.push([size.label, size.add]);
    if (vehicle === "moto" && d.size === "buyuk") lines.push(["Büyük paket farkı", 40]);
    const sub = lines.reduce((s, l) => s + l[1], 0);
    if (d.urgent) lines.push(["Acil teslimat", Math.round(sub * 0.35)]);
    const mins = vehicle === "araba" ? Math.max(40, km * 4) : Math.max(25, km * 3);
    eta = (d.urgent ? Math.max(20, Math.round(mins * 0.65)) : mins) + " dk";
    if (vehicle === "vip") eta = "Randevulu · yaklaşık " + eta;
  }
  const price = Math.max(vehicle === "sehir" ? 390 : 69, lines.reduce((s, l) => s + l[1], 0));
  const payout = Math.round(price * (vehicle === "sehir" ? 0.22 : 0.35));
  return { lines, price, km, eta, payout };
}
function badge(status) { const s = STATUS[status] || [status, "mute"]; return `<span class="badge ${s[1]}">${esc(s[0])}</span>`; }
function log(text) { state.activity.unshift({ at:Date.now(), text }); state.activity = state.activity.slice(0, 40); }
function notify(channel, to, text) {
  state.notices.unshift({ at:Date.now(), channel, to, text });
  state.notices = state.notices.slice(0, 60);
}
function notifyOrder(order, status) {
  const map = {
    olusturuldu: "gönderiniz alındı. Süre: " + (order.eta || ""),
    atandi: "kuryeniz atandı: " + courierName(order.courierId),
    alima: "kuryeniz alım adresine gidiyor",
    teslimatta: "paketiniz teslimata çıktı",
    teslim: "teslim edildi",
    iptal: "iptal edildi",
    iade: "için iade talebi alındı",
    basarisiz: "teslim edilemedi"
  };
  if (!map[status]) return;
  const text = order.code + " " + map[status] + ".";
  notify("sms", order.sender.phone, text);
  notify("email", order.sender.email || COMPANY.email, text);
}
function driving(id) { return state.orders.some((o) => o.courierId === id && DRIVING.has(o.status)); }
function refreshCourier(id) {
  const c = courierById(id);
  if (!c || c.status === "vardiya-disi" || c.status === "molada") return;
  c.status = driving(id) ? "yolda" : "musait";
}
function setStatus(id, status, note) {
  const order = state.orders.find((o) => o.id === id);
  if (!order) return;
  order.status = status;
  order.timeline.push({ at:Date.now(), status, note: note || "" });
  if (status === "teslim" || status === "iade-tamam") {
    order.finishedAt = Date.now();
    const c = courierById(order.courierId);
    if (c) { c.deliveriesToday += 1; c.earnings += status === "teslim" ? order.payout : 40; }
  }
  if (order.courierId) refreshCourier(order.courierId);
  log(order.code + " · " + (STATUS[status]?.[0] || status) + (note ? " — " + note : ""));
  notifyOrder(order, status);
  save();
}
function toast(msg) {
  const el = document.createElement("div");
  el.className = "toast";
  el.textContent = msg;
  document.getElementById("toasts").appendChild(el);
  setTimeout(() => el.remove(), 3400);
}
function go(route) {
  state.navOpen = false;
  if (!state.skipSnapshot) snapshotDraft();
  state.skipSnapshot = false;
  if (!ROUTES[route]) route = "yok";
  if (route === "yonetim" && sessionStorage.getItem("tulgar-admin") !== "1") route = "giris";
  state.route = route;
  history.pushState(null, "", "#" + route);
  render();
}
function snapshotDraft() {
  const d = readCreateForm();
  if (d) state.draft = d;
}
function readNamed(form) {
  if (!form) return null;
  const g = (n) => String(form.elements[n]?.value ?? "").trim();
  return g;
}
function readCreateForm() {
  const form = document.getElementById("create-form");
  if (!form) return null;
  const g = readNamed(form);
  return {
    senderName:g("senderName"), senderPhone:g("senderPhone"), senderEmail:g("senderEmail"),
    senderDistrict:g("senderDistrict"), senderAddress:g("senderAddress"),
    receiverName:g("receiverName"), receiverPhone:g("receiverPhone"),
    receiverDistrict:g("receiverDistrict"), receiverAddress:g("receiverAddress"),
    fromCity:g("fromCity"), toCity:g("toCity"), vehicle:g("vehicle"),
    urgent:!!form.elements.urgent?.checked, size:g("size"), note:g("note"), payMethod:g("payMethod")
  };
}
function validate(d) {
  if (d.senderName.length < 3) return "Gönderici adını yazın.";
  if (!okPhone(d.senderPhone)) return "Gönderici telefonu eksik.";
  if (d.senderAddress.length < 8) return "Alınacak adresi sokak ve numarayla yazın.";
  if (d.receiverName.length < 3) return "Alıcı adını yazın.";
  if (!okPhone(d.receiverPhone)) return "Alıcı telefonu eksik.";
  if (d.receiverAddress.length < 8) return "Teslim adresini sokak ve numarayla yazın.";
  if (d.vehicle === "sehir" && d.fromCity === d.toCity) return "Şehirler arası için iki farklı şehir seçin.";
  return "";
}
function newCode() {
  let code = "RK-" + (10000 + Math.floor(Math.random() * 89999));
  while (state.orders.some((o) => o.code === code)) code = "RK-" + (10000 + Math.floor(Math.random() * 89999));
  return code;
}
function commitOrder(d, pay) {
  if (d.vehicle === "sehir") { d.senderDistrict = d.fromCity; d.receiverDistrict = d.toCity; }
  const q = computeQuote(d);
  const order = {
    id:"o" + Math.random().toString(36).slice(2, 8), code:newCode(), createdAt:Date.now(), status:"olusturuldu",
    vehicle:d.vehicle, urgent:!!d.urgent, size:d.size, note:d.note, intercity:d.vehicle === "sehir",
    sender:person(d.senderName, d.senderPhone, d.senderEmail, d.senderDistrict, d.senderAddress),
    receiver:person(d.receiverName, d.receiverPhone, "", d.receiverDistrict, d.receiverAddress),
    price:q.price, km:q.km, eta:q.eta, payout:q.payout, pay, courierId:null, proof:"", rating:null,
    failReason:"", failStage:"", finishedAt:null,
    timeline:[{ at:Date.now(), status:"olusturuldu", note: pay.status === "odendi" ? (pay.provider.toUpperCase() + " ile ödendi") : "Sipariş açıldı" }]
  };
  state.orders.unshift(order);
  if (pay.status === "cari") state.ledger.unshift({ at:Date.now(), desc:order.code + " taşıma", amount:order.price });
  log(order.code + " · Yeni talep");
  notifyOrder(order, "olusturuldu");
  state.draft = defaultDraft();
  state.checkout = null;
  state.trackQuery = order.code;
  state.skipSnapshot = true;
  save();
  toast("Gönderi açıldı: " + order.code + " · SMS ve e-posta kaydı düştü");
  go("takip");
}
function startCheckout() {
  const d = readCreateForm();
  const error = validate(d);
  const box = document.getElementById("form-error");
  if (error) { if (box) box.textContent = error; return; }
  state.draft = d;
  if (d.payMethod === "online") { state.checkout = d; render(); return; }
  const status = d.payMethod === "cari" ? "cari" : "kapida";
  commitOrder(d, { method:d.payMethod, provider:"", last4:"", status });
}
function confirmPay() {
  const form = document.getElementById("pay-form");
  if (!form || !state.checkout) return;
  const num = String(form.number.value).replace(/\s/g, "");
  if (num.length < 15 || !/^\d+$/.test(num)) { toast("Kart numarası eksik. Tahsilat yok, bu bir demo."); return; }
  if (!/^\d{2}\/\d{2}$/.test(form.exp.value.trim())) { toast("Son kullanma AA/YY olmalı."); return; }
  if (!/^\d{3,4}$/.test(form.cvc.value.trim())) { toast("CVC eksik."); return; }
  const provider = form.provider.value;
  commitOrder(state.checkout, { method:"online", provider, last4:num.slice(-4), status:"odendi" });
}
function assign(id, courierId) {
  const order = state.orders.find((o) => o.id === id);
  const courier = courierById(courierId);
  if (!order || !courier || DONE.has(order.status)) return;
  if (courier.status === "vardiya-disi") { toast("Kurye vardiyada değil."); return; }
  const prev = order.courierId;
  order.courierId = courierId;
  if (order.status === "olusturuldu") order.status = "atandi";
  order.timeline.push({ at:Date.now(), status:order.status, note:courier.name + " atandı" });
  if (prev && prev !== courierId) refreshCourier(prev);
  refreshCourier(courierId);
  log(order.code + " · " + courier.name);
  notifyOrder(order, "atandi");
  save();
  toast(order.code + " → " + courier.name);
  stickScroll = true; render();
}
function deliver(id, proof) {
  proof = proof.trim();
  if (proof.length < 2) { toast("Teslim alan adını yazın."); return; }
  const order = state.orders.find((o) => o.id === id);
  if (!order) return;
  order.proof = proof;
  setStatus(id, "teslim", "Teslim alan: " + proof);
  toast("Teslim kaydedildi. Bildirim düştü.");
  stickScroll = true; render();
}
function fail(id, reason, note) {
  if (!reason) { toast("Sorun nedenini seçin."); return; }
  const order = state.orders.find((o) => o.id === id);
  if (!order) return;
  order.failStage = order.status === "alima" ? "alim" : "teslim";
  order.failReason = reason + (note.trim() ? " · " + note.trim() : "");
  setStatus(id, "basarisiz", order.failReason);
  stickScroll = true; render();
}
function retry(id) {
  const order = state.orders.find((o) => o.id === id);
  if (!order) return;
  setStatus(id, order.failStage === "alim" ? "alima" : "teslimatta", "Yeniden deneme");
  stickScroll = true; render();
}
function cancelOrder(id, ops) {
  const order = state.orders.find((o) => o.id === id);
  if (!order) return;
  const allowed = ops ? !DONE.has(order.status) : (order.status === "olusturuldu" || order.status === "atandi");
  if (!allowed) { toast("Bu aşamada iptal edilemez."); return; }
  setStatus(id, "iptal", ops ? "Yönetici iptal etti" : "Müşteri iptal etti");
  state.confirm = null; stickScroll = true; render();
}
function requestReturn(id) {
  const order = state.orders.find((o) => o.id === id);
  if (!order || order.status !== "teslim") return;
  setStatus(id, "iade", "Müşteri iade talep etti");
  state.confirm = null; stickScroll = true; render();
}
function statusLabel(s) { return { musait:"Müsait", yolda:"Yolda", molada:"Molada", "vardiya-disi":"Vardiya dışı" }[s] || s; }
function shift(mode) {
  const c = courierById(state.activeCourier);
  if (!c) return;
  if (mode === "baslat") c.status = driving(c.id) ? "yolda" : "musait";
  else if (mode === "mola") { if (driving(c.id)) { toast("Yoldayken mola yok."); return; } c.status = c.status === "molada" ? "musait" : "molada"; }
  else if (mode === "bitir") { if (driving(c.id)) { toast("Açık iş varken vardiya kapanmaz."); return; } c.status = "vardiya-disi"; }
  else if (mode === "nakit") { if (!c.cash) { toast("Teslim edilecek nakit yok."); return; } toast(money(c.cash) + " kasaya bırakıldı."); c.cash = 0; }
  log(c.name + " · " + statusLabel(c.status));
  save(); stickScroll = true; render();
}
function fleetStatus(id, status) {
  const c = courierById(id);
  if (!c) return;
  if ((status === "molada" || status === "vardiya-disi") && driving(id)) { toast(c.name + " yolda."); return; }
  c.status = status;
  if (status === "musait" && driving(id)) c.status = "yolda";
  save(); stickScroll = true; render();
}
function rate(id, n) {
  const order = state.orders.find((o) => o.id === id);
  if (!order || order.status !== "teslim") return;
  order.rating = Number(n); save(); stickScroll = true; render();
}
function zonePos(name) { const z = ZONES.find((x) => x[0] === name); return z ? { x:z[1], y:z[2] } : { x:50, y:46 }; }
function livePoint(order) {
  const a = zonePos(order.sender.district), b = zonePos(order.receiver.district);
  const t = { olusturuldu:.06, atandi:.14, alima:.3, alindi:.5, teslimatta:.76, teslim:1, basarisiz:.72, iade:.45, "iade-alim":.6, "iade-tamam":.08, iptal:.06 }[order.status] ?? .2;
  return { x:a.x + (b.x - a.x) * t, y:a.y + (b.y - a.y) * t };
}
function mapBox(order) {
  if (!order) return `<div class="map"></div>`;
  if (order.intercity || order.vehicle === "sehir") {
    return `<div class="map"><div class="map-card"><div><b>${esc(order.sender.district)} → ${esc(order.receiver.district)}</b><div class="hint">${esc(order.km)} km · şehirler arası</div></div>${badge(order.status)}</div></div>`;
  }
  let a = zonePos(order.sender.district), b = zonePos(order.receiver.district);
  if (Math.hypot(a.x - b.x, a.y - b.y) < 16) {
    const dx = (b.x - a.x) || 8, dy = (b.y - a.y) || 6, len = Math.hypot(dx, dy);
    a = { x: 46 - (dx / len) * 18, y: 42 - (dy / len) * 16 };
    b = { x: 54 + (dx / len) * 18, y: 48 + (dy / len) * 16 };
  }
  const fit = (p) => ({ x: Math.min(84, Math.max(16, p.x)), y: Math.min(58, Math.max(14, p.y)) });
  a = fit(a); b = fit(b);
  const t = { olusturuldu:.06, atandi:.14, alima:.3, alindi:.5, teslimatta:.76, teslim:1, basarisiz:.72, iade:.45, "iade-alim":.6, "iade-tamam":.08, iptal:.06 }[order.status] ?? .5;
  const c = { x: a.x + (b.x - a.x) * t, y: a.y + (b.y - a.y) * t };
  const who = order.courierId ? courierName(order.courierId).split(" ")[0] : "Kurye";
  return `<div class="map" aria-label="Canlı konum">
    <svg class="lines" viewBox="0 0 100 100" preserveAspectRatio="none"><line x1="${a.x}" y1="${a.y}" x2="${b.x}" y2="${b.y}" /></svg>
    <span class="pin" style="left:${a.x}%;top:${a.y}%"><i></i><em>Alım</em></span>
    <span class="pin to" style="left:${b.x}%;top:${b.y}%"><i></i><em>Teslim</em></span>
    <span class="pin live" style="left:${c.x}%;top:${c.y}%"><i></i><em>${esc(who)}</em></span>
    <div class="map-card"><div><b class="code">${esc(order.code)}</b><div class="hint">${esc(order.sender.district)} → ${esc(order.receiver.district)} · ${esc(order.eta || "")}</div></div>${badge(order.status)}</div>
  </div>`;
}
function options(list, selected) { return list.map((item) => `<option value="${esc(item)}" ${item === selected ? "selected" : ""}>${esc(item)}</option>`).join(""); }
function brandMark(size) {
  return `<svg class="brand-mark" width="${size}" height="${size}" viewBox="0 0 32 32" aria-hidden="true"><rect width="32" height="32" rx="8" fill="#1f3d32"/><path d="M7 22c4-8 6-8 9-4s5 2 9-6" fill="none" stroke="#f3efe6" stroke-width="1.8" stroke-linecap="round"/><circle cx="22" cy="11" r="2.2" fill="#FF7A00"/><circle cx="8" cy="22" r="1.6" fill="#22C55E"/></svg>`;
}
function logo() {
  return `<button class="logo" type="button" data-go="anasayfa" aria-label="TULGAR KURYE">${brandMark(32)}<span>TULGAR<small>KURYE</small></span></button>`;
}
let stickScroll = false;
function adminOn() { return sessionStorage.getItem("tulgar-admin") === "1"; }
function render() {
  if (!ROUTES[state.route]) state.route = "yok";
  if (state.route === "yonetim" && !adminOn()) state.route = "giris";
  const y = stickScroll ? (document.scrollingElement?.scrollTop || 0) : 0;
  document.title = ROUTES[state.route] + " · TULGAR KURYE";
  document.getElementById("app").innerHTML = header() + `<main>${views[state.route]()}</main>` + footer() + wa() + (state.sheet ? sheet(state.sheet) : "") + (state.checkout ? payModal() : "");
  if (state.route === "cagir") { syncOrderForm(); paintQuote(document.getElementById("create-form"), "q-price", "q-eta", "q-lines"); }
  if (state.route === "fiyat") { syncPriceForm(document.getElementById("price-form")); paintQuote(document.getElementById("price-form"), "p-price", "p-eta", "p-lines"); }
  if (state.route === "anasayfa") { paintQuote(document.getElementById("quick-order"), "qk-price", "qk-eta", null); countUp(); }
  if (stickScroll) document.scrollingElement.scrollTop = y;
  stickScroll = false;
}
function header() {
  const nav = MENU.map(([id, label]) => `<button type="button" data-go="${id}" class="${state.route === id ? "active" : ""}">${label}</button>`).join("");
  const adminLink = adminOn() ? ["yonetim","Yönetim"] : ["giris","Yönetici Girişi"];
  const panels = [["musteri","Müşteri"],["kurye","Kurye"], adminLink].map(([id, label]) => `<button class="nav-side ${state.route === id ? "active" : ""}" type="button" data-go="${id}">${label}</button>`).join("");
  return `<header class="top"><div class="wrap bar">${logo()}
    <nav class="topnav ${state.navOpen ? "open" : ""}">${nav}${panels}</nav>
    <div class="bar-actions">
      <button class="btn orange small" type="button" data-go="cagir">Çağır</button>
      <button class="btn small burger" type="button" data-action="menu" aria-label="Menü">Menü</button>
    </div></div></header>`;
}
function footer() {
  const goBtn = (id, label) => `<button type="button" data-go="${id}">${label}</button>`;
  const social = (href, label) => `<a href="${href}" target="_blank" rel="noopener">${label} <em>örnek</em></a>`;
  return `<footer class="site"><div class="wrap foot">
    <div><div class="foot-brand">${brandMark(32)}<span>TULGAR<small>KURYE</small></span></div><p>${esc(COMPANY.legal)}</p><p><a href="${COMPANY.phoneHref}">${COMPANY.phone}</a></p><p><a href="mailto:${COMPANY.email}">${COMPANY.email}</a></p><p>${esc(COMPANY.address)}</p><p class="fine">Ödeme ve SMS/e-posta kaydı gösterim içindir.</p></div>
    <div><strong>Sayfalar</strong>${goBtn("hizmetler","Hizmetler")}${goBtn("kurumsal","Kurumsal")}${goBtn("iletisim","İletişim")}${goBtn(adminOn()?"yonetim":"giris", adminOn()?"Yönetim":"Yönetici Girişi")}</div>
    <div><strong>Belgeler</strong>${goBtn("kvkk","KVKK")}${goBtn("gizlilik","Gizlilik Politikası")}${goBtn("sartlar","Kullanım Şartları")}</div>
    <div><strong>İletişim</strong><a href="${COMPANY.phoneHref}">${COMPANY.phone}</a><a href="mailto:${COMPANY.email}">${COMPANY.email}</a><a href="${waLink()}" target="_blank" rel="noopener">WhatsApp</a>
      ${social("https://www.instagram.com/","Instagram")}
      ${social("https://www.facebook.com/","Facebook")}
      ${social("https://www.linkedin.com/","LinkedIn")}
      <p class="fine">Sosyal bağlantılar platform ana sayfasına gider; şirket profili değildir.</p>
      <button type="button" data-action="reset-yes">Demoyu sıfırla</button></div>
  </div></footer>`;
}
function wa() { return `<a class="wa" href="${waLink("Merhaba, kurye çağırmak istiyorum.")}" target="_blank" rel="noopener">WhatsApp'tan Yaz</a>`; }
function liveScreen() {
  return `<div class="live" aria-label="Canlı teslimat">
    <span class="live-badge"><i></i>Canlı Takip Aktif</span>
    <svg class="stage" viewBox="0 0 420 280" role="img">
      <path id="trk" class="route-draw" d="M54 198 C 120 186, 148 72, 198 94 S 300 186, 364 70" fill="none" stroke="#1f3d32" stroke-width="2.4" stroke-linecap="round" stroke-dasharray="7 6"/>
      <circle cx="54" cy="198" r="6" fill="#1c1915"/>
      <text x="42" y="222" font-size="12" font-family="Figtree, sans-serif" font-weight="700" fill="#1c1915">Gebze</text>
      <circle cx="364" cy="70" r="6" fill="#FF7A00"/>
      <text x="338" y="54" font-size="12" font-family="Figtree, sans-serif" font-weight="700" fill="#1c1915">İzmit</text>
      <g class="rider-move">
        <animateMotion dur="9s" repeatCount="indefinite" rotate="auto">
          <mpath href="#trk"/>
        </animateMotion>
        <circle r="13" fill="#1f3d32"/>
        <circle r="7" fill="#22C55E"/>
        <path d="M-8 2 h16" stroke="#f6f1e7" stroke-width="2" stroke-linecap="round"/>
      </g>
      <g class="rider-still">
        <circle cx="210" cy="120" r="13" fill="#1f3d32"/>
        <circle cx="210" cy="120" r="7" fill="#22C55E"/>
      </g>
    </svg>
    <div class="live-foot"><b>Gebze → İzmit</b><span class="hint">Konum güncelleniyor · moto kurye</span><div class="prog" aria-hidden="true"><span></span></div></div>
  </div>`;
}
const ICONS = {
  moto: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><circle cx="6" cy="16" r="3"/><circle cx="17" cy="16" r="3"/><path d="M6 16h5l2-6h4l2 4"/></svg>`,
  araba: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M4 15h16v3H4z"/><path d="M6 15l2-5h8l2 5"/><circle cx="8" cy="18" r="1.2" fill="currentColor"/><circle cx="16" cy="18" r="1.2" fill="currentColor"/></svg>`,
  acil: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M13 3 L5 14h6l-1 7 9-12h-6z"/></svg>`,
  vip: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M12 3l2.2 4.6L19 8.2l-3.5 3.4.8 4.9L12 14.8 7.7 16.5l.8-4.9L5 8.2l4.8-.6z"/></svg>`,
  evrak: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M7 3h7l5 5v13H7z"/><path d="M14 3v5h5M9 13h6M9 17h4"/></svg>`,
  sehir: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"><path d="M3 17h18M6 17V9h4v8M14 17V6h4v11"/></svg>`
};
function highlightCard(s) {
  return `<article class="card svc"><div class="ico">${ICONS[s.id] || ""}</div><h3>${esc(s.title)}</h3><p>${esc(s.text)}</p><p class="eta-line">Ortalama süre <b>${esc(s.eta)}</b></p><button class="btn small" type="button" data-action="pick" data-id="${s.id}">Bu hizmetle çağır</button></article>`;
}
function viewsForHomePrice() {
  const d = state.draft;
  return `<form id="home-price" class="card"><h3>Fiyat hesapla</h3><div class="fields">
    <label class="field"><span>Nereden</span><select name="from">${options(ZONES.map((z)=>z[0]), "Gebze")}</select></label>
    <label class="field"><span>Nereye</span><select name="to">${options(ZONES.map((z)=>z[0]), "İzmit")}</select></label>
    <label class="field"><span>Araç</span><select name="vehicle">${VEHICLES.filter(v=>v.id!=="sehir").map((v)=>`<option value="${v.id}">${esc(v.label)}</option>`).join("")}</select></label>
    <label class="field wide check"><input type="checkbox" name="urgent" /> Acil teslimat</label>
    <input type="hidden" name="size" value="kucuk" />
  </div><p class="big" id="h-price"></p><p class="hint" id="h-eta"></p>
  <div class="row"><button class="btn black" type="submit">Bu hatla kurye çağır</button><button class="btn" type="button" data-go="fiyat">Ayrıntılı hesap</button></div></form>`;
}
function quickOrder() {
  const d = state.draft;
  const zones = ZONES.map((z) => z[0]);
  return `<form id="quick-order" class="card quick"><h3>Hızlı sipariş</h3><div class="fields quick-fields">
    <label class="field"><span>Nereden Alınacak?</span><select name="from">${options(zones, d.senderDistrict || "Gebze")}</select></label>
    <label class="field"><span>Nereye Teslim?</span><select name="to">${options(zones, d.receiverDistrict || "İzmit")}</select></label>
    <label class="field"><span>Paket Türü</span><select name="size">${SIZES.map((s)=>`<option value="${s.id}" ${d.size===s.id?"selected":""}>${esc(s.label)}</option>`).join("")}</select></label>
    <label class="field"><span>Araç Seçimi</span><select name="vehicle">${VEHICLES.map((v)=>`<option value="${v.id}" ${d.vehicle===v.id?"selected":""}>${esc(v.label)}</option>`).join("")}</select></label>
    <label class="field wide check"><input type="checkbox" name="urgent" ${d.urgent?"checked":""}/> Acil Gönderi</label>
  </div>
  <div class="quick-foot"><div><b class="big" id="qk-price" style="font-size:28px"></b><p class="hint" id="qk-eta"></p></div>
    <button class="btn orange" type="submit">Anında Kurye Çağır</button></div></form>`;
}
function viewHome() {
  const orderIds = ["moto","araba","acil","vip","evrak","sehir"];
  const cards = orderIds.map((id) => SERVICES.find((s) => s.id === id)).filter(Boolean);
  const partners = [
    ["HG","HGT","Kurumsal ortak"],
    ["DH","Darıca Hukuk","Hukuk bürosu"],
    ["KE","Körfez Eczane","Eczane"],
    ["GP","Gebze Pres","Üretim"],
    ["İK","İzmit Klinik","Sağlık"],
    ["ÇA","Çayırova Atölye","Atölye"]
  ];
  const why = [
    ["Canlı Kurye Takibi","Gönderi haritada ilerler, durum anlık güncellenir."],
    ["Sigortalı Taşıma","Taşıma kaydı ve teslim bilgisi siparişte durur."],
    ["Kurumsal Çözümler","Aylık sözleşme, toplu gönderi ve cari hesap."],
    ["Hızlı Teslimat","Acil hatta süre kısalır, moto hat şehir içinde kalır."],
    ["Şeffaf Fiyatlandırma","İlçe mesafesi, araç ve aciliyet ücreti oluşturur."],
    ["7/24 Destek","Çağrı ve WhatsApp hattı gün boyu açıktır."]
  ];
  return `<div class="wrap">
    <section class="hero"><div class="hero-copy">
      <p class="eyebrow">Kocaeli içi ve şehirler arası</p>
      <h1>Kurye, dakikalar içinde kapında.</h1>
      <p class="lede">Moto, arabalı, VIP ve acil kurye çözümleri. Ücreti öğren, çağır ve gönderini canlı takip et.</p>
      <div class="hero-actions">
        <button class="btn orange" type="button" data-go="cagir">Kurye Çağır</button>
        <button class="btn" type="button" data-go="fiyat">Fiyat Hesapla</button>
        <a class="btn green" href="${waLink("Merhaba, kurye çağırmak istiyorum.")}" target="_blank" rel="noopener">WhatsApp'tan Yaz</a>
      </div>
    </div>${liveScreen()}</section>
    <section class="stats" aria-label="Rakamlar">
      <article><b data-count="25000" data-suffix="+">0</b><span>Başarılı Teslimat</span></article>
      <article><b data-count="99" data-prefix="%">0</b><span>Zamanında Teslim</span></article>
      <article><b data-count="500" data-suffix="+">0</b><span>Kurumsal Müşteri</span></article>
      <article><b>7/24</b><span>Hizmet</span></article>
    </section>
    <section class="section">${quickOrder()}</section>
    <section class="section"><h2>Hizmetler</h2><div class="svc-grid">${cards.map(highlightCard).join("")}</div></section>
    <section class="section"><h2>Neden Tulgar Kurye?</h2><div class="why">${why.map(([t,p])=>`<article class="card"><b>${t}</b><p>${p}</p></article>`).join("")}</div></section>
    <section class="section"><h2>Müşteriler ne diyor</h2><div class="reviews">
      <blockquote><div class="gold" aria-label="5 yıldız">★★★★★</div><p>İzmit'e evrakımız 20 dakikada ulaştı.</p><cite><b>Ahmet K.</b> · Gebze</cite></blockquote>
      <blockquote><div class="gold" aria-label="5 yıldız">★★★★★</div><p>Kurumsal gönderilerimizde ilk tercihimiz.</p><cite><b>Nilay Korkmaz, Operasyon</b> · İzmit</cite></blockquote>
      <blockquote><div class="gold" aria-label="5 yıldız">★★★★★</div><p>Canlı takip sistemi sayesinde her şeyi anlık görüyoruz.</p><cite><b>Caner Usta</b> · Darıca</cite></blockquote>
    </div></section>
    <section class="section trust"><h2>Yüzlerce işletme gönderilerini Tulgar Kurye'ye emanet ediyor.</h2>
      <div class="marks">${partners.map(([m,n,s])=>`<article class="mark"><span class="mono">${m}</span><div><b>${esc(n)}</b><em>${esc(s)}</em></div></article>`).join("")}</div>
    </section>
  </div>`;
}
let adminError = "";
function viewLogin() {
  return `<div class="wrap section"><p class="eyebrow">Yönetici</p><h2>Yönetici Girişi</h2>
    <form id="admin-login" class="panel" style="max-width:420px"><div class="fields">
      <label class="field wide"><span>Şifre</span><input name="password" type="password" autocomplete="current-password" /></label>
    </div><p class="error">${esc(adminError)}</p><button class="btn orange" type="submit">Giriş</button>
    <p class="hint">Yanlış deneme kayda geçmez. Oturum yalnız bu sekmede durur.</p></form></div>`;
}
function viewLegal(title, paragraphs) {
  return `<div class="wrap section legal"><p class="eyebrow">Bilgi</p><h2>${title}</h2>${paragraphs.map((p)=>`<p>${p}</p>`).join("")}</div>`;
}
function viewKvkk() { return viewLegal("KVKK Aydınlatma Metni", [
  "Veri sorumlusu Tulgar Kurye Lojistik A.Ş.'dir. Adres: " + COMPANY.address + ". Telefon: " + COMPANY.phone + ". E-posta: " + COMPANY.email + ".",
  "Ad, telefon, e-posta, alım ve teslim adresi ile gönderi notu; siparişi almak, kurye atamak, teslimatı takip etmek ve destek vermek için işlenir.",
  "Bu sitede kayıt tarayıcınızda kalır, ayrı bir sunucuya gönderilmez. Kart numarasının tamamı saklanmaz; demo ödemede yalnız son dört hane tutulur.",
  "Kişisel verilere erişme, düzelttirme ve silme hakkınız vardır. Yerel kaydı alttaki Demoyu sıfırla düğmesi temizler. Başvuru için " + COMPANY.email + " adresine yazabilirsiniz."
]); }
function viewPrivacy() { return viewLegal("Gizlilik Politikası", [
  "Sipariş taslağı ve panel kayıtları localStorage içinde durur. Yönetici oturumu yalnızca bu sekmede, sessionStorage bayrağı olarak tutulur. Şifre kaydedilmez.",
  "Reklam veya izleme çerezi kullanılmaz. Zorunlu kayıt, çağırdığınız sayfanın ve siparişin bu cihazda hatırlanması içindir.",
  "WhatsApp bağlantısı wa.me adresine gider. Mesaj, siz göndermedikçe iletilmez. Sosyal hesap bağlantıları örnek yer tutucudur."
]); }
function viewTerms() { return viewLegal("Kullanım Şartları", [
  "Sitedeki ücretler mesafe, araç ve aciliyete göre örnek hesaptır. Taşıma sözleşmesi doğurmaz; süreler tahmindir.",
  "Yanıcı, patlayıcı, silah, uyuşturucu ve yasal olarak taşınamayan eşya kabul edilmez. Ayrıntı Sık sorulan sorular bölümündedir.",
  "Tulgar Kurye, demo kaydındaki eksik veya yanlış beyan ile yasaklı içerikten doğan sonuçtan sorumlu tutulamaz. Lisans numaraları gösterim içindir."
]); }
function viewMissing() {
  return `<div class="wrap section"><p class="eyebrow">404</p><h2>Bu sayfa yok.</h2><p class="lede">Adres tanınmıyor. Menüden bir sayfa seçin ya da ana sayfaya dönün.</p><div class="row"><button class="btn orange" type="button" data-go="anasayfa">Ana sayfa</button><button class="btn" type="button" data-go="iletisim">İletişim</button></div></div>`;
}
function serviceCard(s) {
  return `<article class="card"><p class="eyebrow">${esc(s.eta)}</p><h3>${esc(s.title)}</h3><p>${esc(s.text)}</p><b class="price">${money(s.from)} taban</b><button class="btn black small" type="button" data-action="pick" data-id="${s.id}">Bu hizmetle çağır</button></article>`;
}
function viewServices() { return `<div class="wrap section"><p class="eyebrow">Hizmetlerimiz</p><h2>Altı hat, tek çağrı.</h2><div class="cards">${SERVICES.map(serviceCard).join("")}</div></div>`; }
function priceForm(id, d, cities) {
  d = d || { from:"Gebze", to:"İzmit", vehicle:"moto", urgent:false, size:"kucuk", fromCity:"Kocaeli", toCity:"Bursa" };
  return `<form id="${id}" class="card"><div class="fields">
    <label class="field"><span>Araç tipi</span><select name="vehicle">${VEHICLES.map((v)=>`<option value="${v.id}" ${d.vehicle===v.id?"selected":""}>${esc(v.label)}</option>`).join("")}</select></label>
    <label class="field"><span>Paket boyutu</span><select name="size">${SIZES.map((s)=>`<option value="${s.id}" ${d.size===s.id?"selected":""}>${esc(s.label)} · ${esc(s.note)}</option>`).join("")}</select></label>
    <div class="field wide" data-dist><div class="fields">
      <label class="field"><span>Alınacak ilçe</span><select name="from">${options(ZONES.map(z=>z[0]), d.from || d.senderDistrict || "Gebze")}</select></label>
      <label class="field"><span>Teslim ilçe</span><select name="to">${options(ZONES.map(z=>z[0]), d.to || d.receiverDistrict || "İzmit")}</select></label>
    </div></div>
    <div class="field wide" data-city><div class="fields">
      <label class="field"><span>Çıkış şehri</span><select name="fromCity">${options(CITIES, d.fromCity||"Kocaeli")}</select></label>
      <label class="field"><span>Varış şehri</span><select name="toCity">${options(CITIES, d.toCity||"Ankara")}</select></label>
    </div></div>
    <label class="field wide check"><input type="checkbox" name="urgent" ${d.urgent?"checked":""}/> Acil teslimat</label>
  </div></form>`;
}
function viewPrice() {
  return `<div class="wrap section"><p class="eyebrow">Fiyat hesaplama</p><h2>Mesafe, araç ve aciliyet.</h2>
    <div class="split">${priceForm("price-form", state.draft)}
      <aside class="quote"><p class="eyebrow">Ücret</p><div class="big" id="p-price"></div><p class="hint" id="p-eta"></p><ul id="p-lines"></ul>
      <button class="btn black" type="button" data-action="use-price">Bu fiyatla kurye çağır</button>
      <p class="hint">Şehir içi ücret kilometreyle artar. Acil seçenek süreyi kısar, ücreti yükseltir. Şehirler arası 24–48 saat, öncelikli çıkışta ertesi gün.</p></aside>
    </div></div>`;
}
function viewCall() {
  const d = state.draft;
  const zones = (sel) => options(ZONES.map((z)=>z[0]), sel);
  return `<div class="wrap section"><p class="eyebrow">Online sipariş</p><h2>Kurye çağır</h2>
    <form id="create-form" class="split" novalidate><div>
      <section class="panel"><h3>Alınacak adres</h3><div class="fields">
        <label class="field"><span>Ad</span><input name="senderName" value="${esc(d.senderName)}" /></label>
        <label class="field"><span>Telefon</span><input name="senderPhone" value="${esc(d.senderPhone)}" inputmode="tel" /></label>
        <label class="field wide"><span>E-posta</span><input name="senderEmail" type="email" value="${esc(d.senderEmail)}" placeholder="Bildirim için" /></label>
        <label class="field wide" data-dist><span>İlçe</span><select name="senderDistrict">${zones(d.senderDistrict)}</select></label>
        <label class="field wide"><span>Açık adres</span><textarea name="senderAddress" rows="2">${esc(d.senderAddress)}</textarea></label>
      </div></section>
      <section class="panel"><h3>Teslim adresi</h3><div class="fields">
        <label class="field"><span>Alıcı</span><input name="receiverName" value="${esc(d.receiverName)}" /></label>
        <label class="field"><span>Telefon</span><input name="receiverPhone" value="${esc(d.receiverPhone)}" inputmode="tel" /></label>
        <label class="field wide" data-dist><span>İlçe</span><select name="receiverDistrict">${zones(d.receiverDistrict)}</select></label>
        <label class="field wide"><span>Açık adres</span><textarea name="receiverAddress" rows="2">${esc(d.receiverAddress)}</textarea></label>
        <div class="field wide" data-city><div class="fields">
          <label class="field"><span>Çıkış</span><select name="fromCity">${options(CITIES, d.fromCity)}</select></label>
          <label class="field"><span>Varış</span><select name="toCity">${options(CITIES, d.toCity)}</select></label>
        </div></div>
      </div></section>
      <section class="panel"><h3>Paket ve ödeme</h3><div class="fields">
        <label class="field"><span>Araç tipi</span><select name="vehicle">${VEHICLES.map((v)=>`<option value="${v.id}" ${d.vehicle===v.id?"selected":""}>${esc(v.label)}</option>`).join("")}</select></label>
        <label class="field"><span>Paket boyutu</span><select name="size">${SIZES.map((s)=>`<option value="${s.id}" ${d.size===s.id?"selected":""}>${esc(s.label)}</option>`).join("")}</select></label>
        <label class="field wide check"><input type="checkbox" name="urgent" ${d.urgent?"checked":""}/> Acil teslimat</label>
        <label class="field wide"><span>Notlar</span><textarea name="note" rows="2">${esc(d.note)}</textarea></label>
        <label class="field wide"><span>Ödeme</span><select name="payMethod">
          <option value="online" ${d.payMethod==="online"?"selected":""}>Online — İyzico veya PayTR</option>
          <option value="kapida-nakit" ${d.payMethod==="kapida-nakit"?"selected":""}>Kapıda nakit</option>
          <option value="kapida-kart" ${d.payMethod==="kapida-kart"?"selected":""}>Kapıda kart</option>
          <option value="cari" ${d.payMethod==="cari"?"selected":""}>Kurumsal cari hesap</option>
        </select></label>
      </div><p class="error" id="form-error"></p></section>
    </div>
    <aside class="quote"><p class="eyebrow">Teslimat</p><div class="big" id="q-price"></div><p id="q-eta" class="hint"></p><ul id="q-lines"></ul>
      <button class="btn black" type="submit">Öde ve kurye çağır</button>
      <button class="btn" type="button" data-action="sample" style="width:100%;margin-top:8px">Örnek doldur</button>
      <a class="btn green" style="display:block;text-align:center;margin-top:8px;text-decoration:none" href="${waLink("Merhaba, kurye çağırmak istiyorum.")}" target="_blank" rel="noopener">WhatsApp'tan yaz</a>
    </aside></form></div>`;
}
function party(title, p) { return `<div><b>${title}</b>${esc(p.name)}<br/>${esc(p.district)} · ${esc(p.address)}<br/><a href="${telHref(p.phone)}">${esc(phonePretty(p.phone))}</a></div>`; }
function timeline(o) { return `<ol class="tl">${(o.timeline||[]).map((t)=>`<li><span>${esc(fmt(t.at))}</span><div><b>${esc((STATUS[t.status]||[t.status])[0])}</b><div class="hint">${esc(t.note||"")}</div></div></li>`).join("")}</ol>`; }
function trackCard(o) {
  const pay = o.pay || {};
  const payText = pay.status === "odendi" ? (String(pay.provider||"").toUpperCase()+" · "+pay.last4) : (pay.status || "");
  return `<article class="order"><div style="display:flex;justify-content:space-between;gap:8px"><div><div class="code">${esc(o.code)}</div><strong>${money(o.price)}</strong> · ${esc(o.eta||"")} · ${esc(payText)}</div>${badge(o.status)}</div>
    ${mapBox(o)}
    <div class="who">${party("Alım", o.sender)}${party("Teslim", o.receiver)}</div>
    <p class="hint">${esc(serviceTitle(o.vehicle))} · ${esc(sizeBy(o.size).label)} · ${esc(o.km)} km${o.urgent?" · Acil":""}${o.note?" · "+esc(o.note):""}</p>
    <p class="hint">Kurye: ${esc(courierName(o.courierId))}${o.proof?" · Teslim alan: "+esc(o.proof):""}${o.failReason?" · "+esc(o.failReason):""}</p>
    ${timeline(o)}
    <div class="row"><button class="btn small" type="button" data-action="sheet" data-id="${o.id}">İrsaliye</button><button class="btn small" type="button" data-action="copy" data-code="${esc(o.code)}">Kodu kopyala</button></div>
  </article>`;
}
function matches(o, q) { return [o.code,o.sender.name,o.receiver.name,o.sender.phone,o.receiver.phone,o.sender.district,o.receiver.district].join(" ").toLocaleLowerCase("tr").includes(q); }
function viewTrack() {
  return `<div class="wrap section"><p class="eyebrow">Kurye takip</p><h2>Numara, ad veya telefon.</h2>
    <label class="field"><span>Takip numarası</span><input id="track-q" value="${esc(state.trackQuery)}" placeholder="RK-10441" /></label>
    <div id="track-result">${trackResult()}</div></div>`;
}
function trackResult() {
  const q = state.trackQuery.trim().toLocaleLowerCase("tr");
  if (!q) return `<p class="hint">Takip numarası girin.</p>`;
  const found = state.orders.filter((o) => matches(o, q));
  if (!found.length) return `<p class="hint">Eşleşen gönderi yok.</p>`;
  return found.map(trackCard).join("");
}
function filteredOrders() {
  const q = state.orderQuery.trim().toLocaleLowerCase("tr");
  return state.orders.filter((o) => {
    if (q && !matches(o, q)) return false;
    if (state.orderFilter === "teslim") return o.status === "teslim" || o.status === "iade-tamam";
    if (state.orderFilter === "sorun") return o.status === "basarisiz" || o.status === "iade" || o.status === "iade-alim";
    if (state.orderFilter === "aktif") return !DONE.has(o.status);
    return true;
  });
}
function confirmBar(action, id, label) {
  if (!state.confirm || state.confirm.id !== id || state.confirm.action !== action) return `<button type="button" class="btn small" data-action="ask" data-ask="${action}" data-id="${id}">${label}</button>`;
  return `<button type="button" class="btn small black" data-action="${action}" data-id="${id}">Evet</button><button type="button" class="btn small" data-action="ask-cancel">Vazgeç</button>`;
}
function viewCustomer() {
  const filters = [["aktif","Aktif"],["tumu","Tümü"],["teslim","Teslim"],["sorun","Sorun"]];
  const list = filteredOrders().map((o) => `<article class="order"><div style="display:flex;justify-content:space-between"><b class="code">${esc(o.code)}</b>${badge(o.status)}</div>
    <p class="hint">${esc(o.sender.district)} → ${esc(o.receiver.district)} · ${money(o.price)} · ${esc(o.eta||"")}</p>
    <div class="row"><button class="btn small" type="button" data-go="takip" data-code="${esc(o.code)}">Takip</button>
      ${o.status==="olusturuldu"||o.status==="atandi" ? confirmBar("cancel", o.id, "İptal") : ""}
      ${o.status==="teslim" ? confirmBar("return", o.id, "İade") : ""}
      ${o.status==="teslim" ? `<span class="stars">${[1,2,3,4,5].map((n)=>`<button type="button" data-action="rate" data-id="${o.id}" data-n="${n}" class="${o.rating>=n?"on":""}">★</button>`).join("")}</span>` : ""}
    </div></article>`).join("") || `<p class="hint">Gönderi yok.</p>`;
  const notes = state.notices.slice(0, 8).map((n) => `<li><span>${esc(fmt(n.at))} · ${esc(n.channel)}</span><b>${esc(n.text)}</b></li>`).join("");
  return `<div class="wrap section"><p class="eyebrow">Müşteri paneli</p><h2>Gönderiler ve bildirimler</h2>
    <div class="row">${filters.map((f)=>`<button type="button" class="btn small" data-action="filter" data-filter="${f[0]}" aria-pressed="${state.orderFilter===f[0]}">${f[1]}</button>`).join("")}</div>
    <input id="order-q" value="${esc(state.orderQuery)}" placeholder="Ara" style="margin:8px 0" />
    <div id="order-list">${list}</div>
    <h3>SMS ve e-posta kaydı</h3><ol class="tl">${notes}</ol><p class="hint">Demo kayıttır. Operatör veya posta kutusuna gitmez.</p></div>`;
}
function failForm(id, stage) {
  const reasons = stage === "alim" ? FAIL_PICKUP : FAIL_DROP;
  return `<form class="inline" data-action="fail-form" data-id="${id}"><select name="reason"><option value="">Sorun</option>${reasons.map((r)=>`<option>${esc(r)}</option>`).join("")}</select><input name="note" placeholder="Not" /><button type="submit">Bildir</button></form>`;
}
function jobCard(o) {
  const c = courierById(state.activeCourier);
  let actions = "";
  if (c.status === "vardiya-disi") actions = `<p class="hint">Vardiya kapalı.</p>`;
  else if (c.status === "molada") actions = `<p class="hint">Mola bitmeden iş ilerlemez.</p>`;
  else if (o.status === "atandi" || o.status === "olusturuldu") actions = `<button class="btn black" type="button" data-action="to-alima" data-id="${o.id}">Alıma çık</button>`;
  else if (o.status === "alima") actions = `<button class="btn black" type="button" data-action="to-alindi" data-id="${o.id}">Paketi aldım</button>${failForm(o.id,"alim")}`;
  else if (o.status === "alindi") actions = `<button class="btn black" type="button" data-action="to-teslimatta" data-id="${o.id}">Teslimata çık</button>`;
  else if (o.status === "teslimatta") actions = `<form class="inline" data-action="deliver-form" data-id="${o.id}"><input name="proof" placeholder="Teslim alan" /><button class="btn black" type="submit">Teslim et</button></form>${failForm(o.id,"teslim")}`;
  else if (o.status === "basarisiz") actions = `<button class="btn black" type="button" data-action="retry" data-id="${o.id}">Yeniden dene</button><button class="btn" type="button" data-action="to-iade" data-id="${o.id}">İadeye çevir</button>`;
  else if (o.status === "iade") actions = `<button class="btn black" type="button" data-action="to-iade-alim" data-id="${o.id}">İade alımına çık</button>`;
  else if (o.status === "iade-alim") actions = `<button class="btn black" type="button" data-action="to-iade-tamam" data-id="${o.id}">İade teslim</button>`;
  return `<article class="job"><div style="display:flex;justify-content:space-between"><div><b class="code">${esc(o.code)}</b> · ${money(o.payout)} hakediş</div>${badge(o.status)}</div>
    <div class="who">${party("Alım", o.sender)}${party("Teslim", o.receiver)}</div>
    <p class="hint">${esc(o.eta||"")} · ${esc(sizeBy(o.size).label)}${o.note?" · "+esc(o.note):""}</p>
    <div class="row">${actions}<a class="btn small" href="${telHref(o.receiver.phone)}">Ara</a></div></article>`;
}
function viewCourier() {
  const c = courierById(state.activeCourier) || state.couriers[0];
  const mine = state.orders.filter((o) => o.courierId === c.id);
  const block = (title, list) => `<h3>${title}</h3>${list.length ? list.map(jobCard).join("") : `<p class="hint">Kayıt yok.</p>`}`;
  return `<div class="wrap section"><p class="eyebrow">Kurye paneli</p><h2>${esc(c.name)}</h2>
    <div class="panel"><label class="field"><span>Bu cihaz</span><select id="who">${state.couriers.map((x)=>`<option value="${x.id}" ${x.id===c.id?"selected":""}>${esc(x.name)} · ${esc(x.vehicle)}</option>`).join("")}</select></label>
      <p><span class="badge ${c.status==="yolda"?"run":c.status==="musait"?"ok":c.status==="molada"?"wait":"mute"}">${esc(statusLabel(c.status))}</span> ${esc(c.plate)}</p>
      <div class="kpis"><div class="stat"><b>${c.deliveriesToday}</b><span>Teslim</span></div><div class="stat"><b>${money(c.earnings)}</b><span>Hakediş</span></div><div class="stat"><b>${money(c.cash)}</b><span>Nakit</span></div><div class="stat"><b>${money(c.card)}</b><span>Kart</span></div></div>
      <div class="row">${c.status==="vardiya-disi" ? `<button class="btn black" type="button" data-action="shift" data-mode="baslat">Vardiyayı aç</button>` : `<button class="btn" type="button" data-action="shift" data-mode="mola">${c.status==="molada"?"Moladan dön":"Mola"}</button><button class="btn" type="button" data-action="shift" data-mode="nakit">Nakit teslim</button><button class="btn" type="button" data-action="shift" data-mode="bitir">Günü kapat</button>`}</div>
    </div>
    ${block("Yolda", mine.filter((o)=>DRIVING.has(o.status)))}
    ${block("Sırada", mine.filter((o)=>!DRIVING.has(o.status) && !DONE.has(o.status)))}
    ${block("Bugün kapanan", mine.filter((o)=>(o.status==="teslim"||o.status==="iade-tamam")))}
  </div>`;
}
function viewAdmin() {
  const cols = [
    ["Bekleyen", state.orders.filter((o)=>o.status==="olusturuldu")],
    ["Sahada", state.orders.filter((o)=>["atandi","alima","alindi","teslimatta","iade-alim"].includes(o.status))],
    ["Sorun", state.orders.filter((o)=>["basarisiz","iade"].includes(o.status))],
    ["Kapandı", state.orders.filter((o)=>DONE.has(o.status)).slice(0, 6)]
  ];
  const card = (o) => `<div class="mini"><b class="code">${esc(o.code)}</b> ${badge(o.status)}<div>${esc(o.sender.district)} → ${esc(o.receiver.district)}</div><div class="hint">${money(o.price)} · ${esc(courierName(o.courierId))}</div>
    ${DONE.has(o.status)?"":`<select data-action="assign" data-id="${o.id}"><option value="">Kurye ata</option>${state.couriers.filter(c=>c.status!=="vardiya-disi").map((c)=>`<option value="${c.id}">${esc(c.name)} · ${esc(statusLabel(c.status))}</option>`).join("")}</select>`}
    <div class="row">${DONE.has(o.status)?"":confirmBar("ops-cancel", o.id, "İptal")}</div></div>`;
  const editor = (c) => `<form class="fleet-edit fields" data-id="${c.id}">
      <label class="field"><span>Ad</span><input name="name" value="${esc(c.name)}" /></label>
      <label class="field"><span>Araç</span><select name="vehicle"><option value="Motor" ${c.vehicle==="Motor"?"selected":""}>Motor</option><option value="Araba" ${c.vehicle==="Araba"?"selected":""}>Araba</option></select></label>
      <label class="field"><span>Plaka</span><input name="plate" value="${esc(c.plate)}" /></label>
      <button class="btn small black" type="submit">Kaydet</button></form>`;
  return `<div class="wrap section"><p class="eyebrow">Yönetici paneli</p><div style="display:flex;justify-content:space-between;gap:12px;align-items:center"><h2>Atama ve filo</h2><button class="btn small" type="button" data-action="logout">Çıkış</button></div>
    <div class="board">${cols.map((c)=>`<section class="col"><h3>${c[0]} · ${c[1].length}</h3>${c[1].map(card).join("")||`<p class="hint">Yok</p>`}</section>`).join("")}</div>
    <div class="split" style="margin-top:16px"><div class="panel"><h3>Filo</h3>${state.couriers.map((c)=>`<div style="padding:8px 0;border-bottom:1px solid var(--line)"><b>${esc(c.name)}</b> · ${esc(c.vehicle)} · ${esc(c.plate)} · ${esc(statusLabel(c.status))}
      ${editor(c)}
      <div class="row"><button class="btn small" type="button" data-action="fleet" data-id="${c.id}" data-mode="musait">Müsait</button><button class="btn small" type="button" data-action="fleet" data-id="${c.id}" data-mode="molada">Mola</button><button class="btn small" type="button" data-action="fleet" data-id="${c.id}" data-mode="vardiya-disi">Çıkış</button></div></div>`).join("")}</div>
      <div class="panel"><h3>Bildirimler</h3><ol class="tl">${state.notices.slice(0,10).map((n)=>`<li><span>${esc(n.channel)}</span><b>${esc(n.text)}</b></li>`).join("")}</ol>
      <h3>Akış</h3><ol class="tl">${state.activity.slice(0,6).map((a)=>`<li><span>${esc(fmt(a.at))}</span><b>${esc(a.text)}</b></li>`).join("")}</ol></div></div>
  </div>`;
}
function balance() { return state.ledger.reduce((s, l) => s + l.amount, 0); }
function viewCorporate() {
  const rows = state.bulk.map((r, i) => `<tr><td><select data-bulk="from" data-i="${i}">${options(ZONES.map(z=>z[0]), r.from)}</select></td><td><select data-bulk="to" data-i="${i}">${options(ZONES.map(z=>z[0]), r.to)}</select></td><td><select data-bulk="size" data-i="${i}">${SIZES.map(s=>`<option value="${s.id}" ${r.size===s.id?"selected":""}>${esc(s.label)}</option>`).join("")}</select></td><td><input data-bulk="note" data-i="${i}" value="${esc(r.note)}" /></td></tr>`).join("");
  return `<div class="wrap section"><p class="eyebrow">Kurumsal müşteriler</p><h2>Sözleşme, toplu gönderi, cari.</h2>
    <div class="kpis"><div class="stat"><b>${money(balance())}</b><span>Cari borç</span></div><div class="stat"><b>50.000 TL</b><span>Limit</span></div><div class="stat"><b>Aylık</b><span>${state.contract ? "Talep alındı" : "Sözleşme yok"}</span></div><div class="stat"><b>7 gün</b><span>Vade</span></div></div>
    <div class="split"><form id="contract" class="panel"><h3>Aylık sözleşme</h3><div class="fields">
      <label class="field"><span>Firma</span><input name="company" value="${esc(state.contract?.company || "")}" placeholder="Ünvan" /></label>
      <label class="field"><span>Aylık gönderi</span><input name="volume" value="${esc(state.contract?.volume || "200")}" /></label>
      <label class="field wide"><span>Yetkili telefon</span><input name="phone" value="${esc(state.contract?.phone || "")}" /></label>
    </div><button class="btn black" type="submit">${state.contract ? "Talebi güncelle" : "Sözleşme talep et"}</button>
    ${state.contract ? `<p class="hint">${esc(fmt(state.contract.at))} tarihinde alındı. Demo talep, imza sürecine girmez.</p>` : ""}</form>
    <div class="panel"><h3>Cari hesap</h3><table><thead><tr><th>Tarih</th><th>Açıklama</th><th>Tutar</th></tr></thead><tbody>
      ${state.ledger.map((l)=>`<tr><td>${esc(fmt(l.at))}</td><td>${esc(l.desc)}</td><td>${money(l.amount)}</td></tr>`).join("")}
    </tbody></table><p class="hint">Borç artı, tahsilat eksi yazılır.</p></div></div>
    <div class="panel" style="margin-top:12px"><h3>Toplu gönderi</h3><table><thead><tr><th>Alım</th><th>Teslim</th><th>Boyut</th><th>Not</th></tr></thead><tbody>${rows}</tbody></table>
      <div class="row"><button class="btn" type="button" data-action="bulk-add">Satır ekle</button><button class="btn black" type="button" data-action="bulk-go">Cariye işle</button></div>
      <p class="hint">Toplu satırlar kurumsal cariye yazılır, kurye ataması yönetici panelinden yapılır.</p></div>
  </div>`;
}
function viewAbout() {
  return `<div class="wrap section"><p class="eyebrow">Hakkımızda</p><h2>${esc(COMPANY.legal)}</h2>
    <p class="lede">İzmit merkezli, Kocaeli'nin 12 ilçesinde şehir içi kurye. Çağrı, ödeme, takip ve kurumsal cari tek operasyonda.</p>
    <div class="cards">
      <article class="card"><h3>Firma</h3><p>${esc(COMPANY.address)}<br/>Vergi dairesi: İzmit (örnek kayıt)<br/>MERSİS: 0123 4567 8900 0016 (örnek)</p></article>
      <article class="card"><h3>Lisanslar</h3><p>K1 yetki belgesi örneği · RK-K1-2024-014<br/>K3 yetki belgesi örneği · RK-K3-2024-008<br/>Numaralar gösterim içindir, resmi sicil kaydı değildir.</p></article>
      <article class="card"><h3>Çalışma</h3><p>${COMPANY.hours}<br/>${COMPANY.phone}<br/>${COMPANY.email}</p></article>
    </div>
    <h3>Referanslar</h3>
    <div class="refs"><div>Gebze Kitabevi</div><div>Körfez Market</div><div>Darıca Hukuk</div><div>İzmit Çiçek</div><div>Gölcük Atölye</div><div>Ofis 41</div></div>
    <div class="row"><button class="btn" type="button" data-go="sss">Sık sorulan sorular</button><button class="btn" type="button" data-go="iletisim">İletişim</button></div>
  </div>`;
}
const FAQ = [
  ["sure", "Teslimat süresi ne kadar?", "Moto kurye şehir içinde çoğu hatta 30–45 dakika, acil seçenekte 20–35 dakika hedeflenir. Arabalı kurye 45–90 dakika sürer. VIP randevu saatine bağlanır. Şehirler arası standart 24–48 saat, öncelikli çıkışta ertesi gündür. Süre trafik ve alım hazırlığına göre uzayabilir; takip ekranındaki süre sipariş anındaki tahmindir."],
  ["yasak", "Yasaklı ürünler neler?", "Yanıcı, patlayıcı, silah, uyuşturucu ve yasal olarak taşınması yasak eşya alınmaz. Canlı hayvan, soğuk zincir isteyen bozulabilir gıda ve sigortasız yüksek kıymetli evrak (çek, senet, nakit) kabul edilmez. İçerik beyanı yanlışsa kurye paketi teslim almayabilir."],
  ["odeme", "Ödeme yöntemleri neler?", "Online ödemede İyzico veya PayTR seçilir. Bu sitede kart bilgisi saklanmaz ve tahsilat yapılmaz; demo olarak son dört hane işlenir. Ayrıca kapıda nakit, kapıda kart ve kurumsal cari hesap vardır. Cari, aylık sözleşme talebiyle açılır."],
  ["iade", "İade koşulları nedir?", "Teslim edilmiş gönderide müşteri panelinden iade talep edilir. Ürün kaynaklı iadede dönüş taşıması ayrıca ücretlenir ve cariye veya yeni siparişe yazılır. Alıcı bulunamazsa kurye yeniden dener; iki denemeden sonra gönderi iadeye çevrilebilir. Yanlış beyan veya yasaklı içerikte taşıma başlamadan iptal edilir."]
];
function viewFaq() {
  return `<div class="wrap section faq"><p class="eyebrow">Sık sorulan sorular</p><h2>Süre, yasak, ödeme, iade.</h2>
    ${FAQ.map(([id,q,a]) => `<button class="q" type="button" data-action="faq" data-id="${id}">${esc(q)}</button>${state.faq===id?`<div class="a">${esc(a)}</div>`:""}`).join("")}
  </div>`;
}
function viewContact() {
  const office = zonePos("İzmit");
  const c = state.contact;
  return `<div class="wrap section"><p class="eyebrow">İletişim</p><h2>Ara, yaz, uğra.</h2>
    <div class="split"><div>
      <div class="band" style="grid-template-columns:1fr 1fr">
        <a href="${COMPANY.phoneHref}"><strong>Telefon</strong><span>${COMPANY.phone}</span></a>
        <a href="${waLink()}" target="_blank" rel="noopener"><strong>WhatsApp</strong><span>0532 455 00 90</span></a>
        <a href="mailto:${COMPANY.email}"><strong>E-posta</strong><span>${COMPANY.email}</span></a>
        <div><strong>Adres</strong><span>${esc(COMPANY.address)}</span></div>
      </div>
      <form id="contact-form" class="panel"><h3>Mesaj</h3><div class="fields">
        <label class="field"><span>Ad</span><input name="name" value="${esc(c.name)}" /></label>
        <label class="field"><span>Telefon</span><input name="phone" value="${esc(c.phone)}" /></label>
        <label class="field wide"><span>Mesaj</span><textarea name="message" rows="3">${esc(c.message)}</textarea></label>
      </div><button class="btn black" type="submit">Gönder</button><p class="hint">Mesaj bildirim kaydına düşer, e-posta kutusuna gitmez.</p></form>
    </div><div class="map" aria-label="Ofis haritası"><span class="pin live" style="left:50%;top:42%"><i></i><em>İzmit ofis</em></span><div class="map-card"><div><b>İzmit ofis</b><div class="hint">${esc(COMPANY.address)}</div></div></div></div></div>
  </div>`;
}
function sheet(id) {
  const o = state.orders.find((x) => x.id === id);
  if (!o) return "";
  return `<div class="overlay" data-overlay="1"><article class="sheet" role="dialog" aria-label="İrsaliye"><div style="display:flex;justify-content:space-between"><div>${logo()}<p class="eyebrow">İrsaliye</p></div><div class="no-print"><button class="btn small" type="button" data-action="print">Yazdır</button> <button class="btn small" type="button" data-action="close-sheet">Kapat</button></div></div>
    <div class="code" style="font-size:28px">${esc(o.code)}</div>
    <div class="who">${party("Gönderici", o.sender)}${party("Alıcı", o.receiver)}</div>
    <p>${money(o.price)} · ${esc(o.eta||"")} · ${esc(serviceTitle(o.vehicle))}</p>${timeline(o)}</article></div>`;
}
function payModal() {
  const q = computeQuote(state.checkout);
  return `<div class="overlay" data-overlay="pay"><form class="sheet" id="pay-form"><p class="eyebrow">Online ödeme</p><h3>${money(q.price)}</h3>
    <p class="hint">İyzico ve PayTR demo kasası. Kart çekilmez, numara saklanmaz, yalnız son dört hane kalır.</p>
    <div class="fields"><label class="field"><span>Sağlayıcı</span><select name="provider"><option value="paytr" ${state.payProvider==="paytr"?"selected":""}>PayTR</option><option value="iyzico" ${state.payProvider==="iyzico"?"selected":""}>İyzico</option></select></label>
      <label class="field"><span>Kart üzerindeki ad</span><input name="holder" placeholder="AD SOYAD" /></label>
      <label class="field wide"><span>Kart numarası</span><input name="number" inputmode="numeric" placeholder="4242 4242 4242 4242" /></label>
      <label class="field"><span>AA/YY</span><input name="exp" placeholder="12/28" /></label>
      <label class="field"><span>CVC</span><input name="cvc" inputmode="numeric" placeholder="000" /></label>
    </div><div class="row"><button class="btn black" type="submit">Ödemeyi tamamla</button><button class="btn" type="button" data-action="pay-cancel">Vazgeç</button></div></form></div>`;
}
function quoteFromForm(form) {
  if (!form) return null;
  const g = (n) => form.elements[n] ? String(form.elements[n].value || "").trim() : "";
  return computeQuote({
    vehicle: g("vehicle") || "moto",
    size: g("size") || "kucuk",
    urgent: !!form.elements.urgent?.checked,
    from: g("from") || g("senderDistrict"),
    to: g("to") || g("receiverDistrict"),
    senderDistrict: g("senderDistrict") || g("from"),
    receiverDistrict: g("receiverDistrict") || g("to"),
    fromCity: g("fromCity") || "Kocaeli",
    toCity: g("toCity") || "Ankara"
  });
}
function paintQuote(form, priceId, etaId, linesId) {
  const q = quoteFromForm(form);
  if (!q) return;
  const price = document.getElementById(priceId);
  const eta = document.getElementById(etaId);
  if (price) price.textContent = money(q.price);
  if (eta) eta.textContent = q.km + " km · " + q.eta;
  const lines = linesId && document.getElementById(linesId);
  if (lines) lines.innerHTML = q.lines.map((l) => `<li><span>${esc(l[0])}</span><b>${money(l[1])}</b></li>`).join("");
}
function syncBlocks(form) {
  if (!form || !form.elements.vehicle) return;
  const inter = form.elements.vehicle.value === "sehir";
  form.querySelectorAll("[data-city]").forEach((el) => { el.hidden = !inter; });
  form.querySelectorAll("[data-dist]").forEach((el) => { el.hidden = inter; });
}
function syncOrderForm() { syncBlocks(document.getElementById("create-form")); }
function syncPriceForm(form) { syncBlocks(form || document.getElementById("price-form")); }
function pickService(id) {
  const s = SERVICES.find((x) => x.id === id);
  if (!s) return;
  state.draft = { ...defaultDraft(), ...state.draft, vehicle:s.vehicle, urgent:s.urgent, size:s.size };
  go("cagir");
}
function usePrice() {
  const form = document.getElementById("price-form");
  if (!form) return;
  const g = (n) => form.elements[n].value;
  state.draft = { ...defaultDraft(), ...state.draft, vehicle:g("vehicle"), size:g("size"), urgent:form.elements.urgent.checked, senderDistrict:g("from"), receiverDistrict:g("to"), fromCity:g("fromCity"), toCity:g("toCity") };
  go("cagir");
}
function submitBulk() {
  const ready = state.bulk.filter((r) => r.from && r.to && r.from !== r.to);
  if (!ready.length) { toast("En az bir satırda farklı ilçe seçin."); return; }
  ready.forEach((r) => {
    const d = { ...defaultDraft(), senderName: state.contract?.company || "Kurumsal müşteri", senderPhone:"08504550090", senderEmail:COMPANY.email, senderDistrict:r.from, senderAddress:"Kurumsal alım noktası, " + r.from, receiverName:"Teslim noktası", receiverPhone:"08504550090", receiverDistrict:r.to, receiverAddress:"Kurumsal teslim noktası, " + r.to, vehicle:"moto", size:r.size, note:r.note, payMethod:"cari" };
    const q = computeQuote(d);
    const order = { id:"o"+Math.random().toString(36).slice(2,8), code:newCode(), createdAt:Date.now(), status:"olusturuldu", vehicle:"moto", urgent:false, size:r.size, note:r.note, intercity:false, sender:person(d.senderName,d.senderPhone,d.senderEmail,r.from,d.senderAddress), receiver:person(d.receiverName,d.receiverPhone,"",r.to,d.receiverAddress), price:q.price, km:q.km, eta:q.eta, payout:q.payout, pay:{method:"cari",provider:"",last4:"",status:"cari"}, courierId:null, proof:"", rating:null, failReason:"", failStage:"", finishedAt:null, timeline:[{at:Date.now(),status:"olusturuldu",note:"Toplu gönderi"}] };
    state.orders.unshift(order);
    state.ledger.unshift({ at:Date.now(), desc:order.code+" toplu taşıma", amount:order.price });
    notifyOrder(order, "olusturuldu");
  });
  save();
  toast(ready.length + " gönderi cariye işlendi.");
  go("yonetim");
}
function submitContact(form) {
  const name = form.name.value.trim(), phone = form.phone.value.trim(), message = form.message.value.trim();
  if (name.length < 2 || message.length < 5) { toast("Ad ve mesaj yazın."); return; }
  state.contact = { name, phone, message:"" };
  notify("email", COMPANY.email, name + " iletişim formu: " + message);
  if (phone) notify("sms", phone, "Mesajınız alındı. TULGAR KURYE");
  save();
  toast("Mesaj kaydedildi.");
  render();
}
function submitContract(form) {
  const company = form.company.value.trim();
  if (company.length < 2) { toast("Firma ünvanı yazın."); return; }
  state.contract = { company, volume: form.volume.value.trim(), phone: form.phone.value.trim(), at: Date.now() };
  notify("email", COMPANY.email, company + " aylık sözleşme talebi.");
  save(); toast("Sözleşme talebi alındı."); render();
}
const views = { anasayfa:viewHome, hizmetler:viewServices, fiyat:viewPrice, cagir:viewCall, takip:viewTrack, kurumsal:viewCorporate, hakkimizda:viewAbout, sss:viewFaq, iletisim:viewContact, musteri:viewCustomer, kurye:viewCourier, yonetim:viewAdmin, giris:viewLogin, kvkk:viewKvkk, gizlilik:viewPrivacy, sartlar:viewTerms, yok:viewMissing };

document.getElementById("app").addEventListener("click", (e) => {
  if (e.target.dataset.overlay === "1") { state.sheet = null; stickScroll = true; render(); return; }
  if (e.target.dataset.overlay === "pay") { state.checkout = null; stickScroll = true; render(); return; }
  const goBtn = e.target.closest("[data-go]");
  if (goBtn && goBtn.tagName !== "A") {
    if (goBtn.dataset.code) state.trackQuery = goBtn.dataset.code;
    go(goBtn.dataset.go); return;
  }
  const btn = e.target.closest("[data-action]");
  if (!btn) return;
  const { action, id, mode, code, n, ask, filter } = btn.dataset;
  if (action === "menu") { state.navOpen = !state.navOpen; render(); return; }
  if (action === "social") { e.preventDefault(); toast((btn.dataset.name || "Sosyal") + " örnek profil bağlantısıdır."); return; }
  if (action === "logout") { sessionStorage.removeItem("tulgar-admin"); toast("Oturum kapatıldı."); go("anasayfa"); return; }
  if (action === "sample") { state.draft = sampleDraft(); render(); return; }
  if (action === "pick") { pickService(id); return; }
  if (action === "use-price") { usePrice(); return; }
  if (action === "print") { window.print(); return; }
  if (action === "close-sheet" || action === "pay-cancel") { state.sheet = null; state.checkout = null; stickScroll = true; render(); return; }
  if (action === "sheet") { state.sheet = id; stickScroll = true; render(); return; }
  if (action === "copy") { navigator.clipboard?.writeText(code).then(() => toast("Kopyalandı: " + code)).catch(() => toast(code)); return; }
  if (action === "filter") { state.orderFilter = filter; stickScroll = true; render(); return; }
  if (action === "ask") { state.confirm = { action: ask, id }; stickScroll = true; render(); return; }
  if (action === "ask-cancel") { state.confirm = null; stickScroll = true; render(); return; }
  if (action === "cancel") { cancelOrder(id, false); return; }
  if (action === "ops-cancel") { cancelOrder(id, true); return; }
  if (action === "return") { requestReturn(id); return; }
  if (action === "rate") { rate(id, n); return; }
  if (action === "shift") { shift(mode); return; }
  if (action === "fleet") { fleetStatus(id, mode); return; }
  if (action === "retry") { retry(id); return; }
  if (action === "faq") { state.faq = state.faq === id ? null : id; stickScroll = true; render(); return; }
  if (action === "bulk-add") { state.bulk.push({ from:"Gebze", to:"İzmit", size:"kucuk", note:"" }); render(); return; }
  if (action === "bulk-go") { submitBulk(); return; }
  if (action === "reset-yes") { localStorage.removeItem(KEY); state = defaultState(); toast("Demo yenilendi."); go("anasayfa"); return; }
  const jump = { "to-alima":["alima","Alıma çıktı"], "to-alindi":["alindi","Paket alındı"], "to-teslimatta":["teslimatta","Teslimata çıktı"], "to-iade":["iade","İadeye çevrildi"], "to-iade-alim":["iade-alim","İade alımında"], "to-iade-tamam":["iade-tamam","İade teslim edildi"] }[action];
  if (jump) { setStatus(id, jump[0], jump[1]); stickScroll = true; render(); }
});
document.getElementById("app").addEventListener("input", (e) => {
  const form = e.target.closest("form");
  if (form && (form.id === "create-form" || form.id === "price-form" || form.id === "quick-order")) {
    if (form.id === "create-form") paintQuote(form, "q-price", "q-eta", "q-lines");
    if (form.id === "price-form") paintQuote(form, "p-price", "p-eta", "p-lines");
    if (form.id === "quick-order") paintQuote(form, "qk-price", "qk-eta", null);
  }
  if (e.target.id === "track-q") { state.trackQuery = e.target.value; const box = document.getElementById("track-result"); if (box) box.innerHTML = trackResult(); }
  if (e.target.id === "order-q") { state.orderQuery = e.target.value; stickScroll = true; render(); }
  const bulk = e.target.dataset.bulk;
  if (bulk) state.bulk[Number(e.target.dataset.i)][bulk] = e.target.value;
});
document.getElementById("app").addEventListener("change", (e) => {
  if (e.target.id === "who") { state.activeCourier = e.target.value; save(); stickScroll = true; render(); return; }
  if (e.target.dataset.action === "assign" && e.target.value) { assign(e.target.dataset.id, e.target.value); return; }
  const form = e.target.closest("form");
  if (form && form.id === "create-form") { syncOrderForm(); paintQuote(form, "q-price", "q-eta", "q-lines"); }
  if (form && form.id === "price-form") { syncPriceForm(form); paintQuote(form, "p-price", "p-eta", "p-lines"); }
  if (form && form.id === "quick-order") paintQuote(form, "qk-price", "qk-eta", null);
  if (e.target.dataset.bulk) state.bulk[Number(e.target.dataset.i)][e.target.dataset.bulk] = e.target.value;
});
document.getElementById("app").addEventListener("submit", (e) => {
  const form = e.target;
  if (form.id === "create-form") { e.preventDefault(); startCheckout(); }
  if (form.id === "pay-form") { e.preventDefault(); confirmPay(); }
  if (form.id === "quick-order") { e.preventDefault(); const g=(n)=>form.elements[n].value; state.draft={...defaultDraft(), ...state.draft, vehicle:g("vehicle"), size:g("size"), urgent:!!form.elements.urgent.checked, senderDistrict:g("from"), receiverDistrict:g("to")}; go("cagir"); }
  if (form.id === "admin-login") { e.preventDefault(); if (form.password.value === "147852") { sessionStorage.setItem("tulgar-admin","1"); adminError=""; go("yonetim"); } else { adminError="Şifre hatalı."; render(); } }
  if (form.classList.contains("fleet-edit")) { e.preventDefault(); if (!adminOn()) return; const c = courierById(form.dataset.id); if (!c) return; const name = form.name.value.trim(); if (name.length < 2) { toast("Ad yazın."); return; } c.name = name; c.vehicle = form.vehicle.value === "Araba" ? "Araba" : "Motor"; c.plate = form.plate.value.trim() || c.plate; save(); toast("Kurye kaydedildi."); stickScroll = true; render(); }
  if (form.id === "contact-form") { e.preventDefault(); submitContact(form); }
  if (form.id === "contract") { e.preventDefault(); submitContract(form); }
  if (form.dataset.action === "deliver-form") { e.preventDefault(); deliver(form.dataset.id, form.elements.proof.value); }
  if (form.dataset.action === "fail-form") { e.preventDefault(); fail(form.dataset.id, form.elements.reason.value, form.elements.note.value); }
});
window.addEventListener("hashchange", () => {
  const raw = location.hash.slice(1) || "anasayfa";
  const route = ALIAS[raw] || raw;
  if (route === state.route) return;
  snapshotDraft();
  state.route = !raw ? "anasayfa" : (ROUTES[route] ? route : "yok");
  if (state.route === "yonetim" && !adminOn()) state.route = "giris";
  render();
});
function countUp() {
  const reduce = matchMedia("(prefers-reduced-motion: reduce)").matches;
  document.querySelectorAll("[data-count]").forEach((el) => {
    const target = Number(el.dataset.count) || 0;
    const prefix = el.dataset.prefix || "";
    const suffix = el.dataset.suffix || "";
    const text = (n) => prefix + new Intl.NumberFormat("tr-TR").format(n) + suffix;
    if (reduce) { el.textContent = text(target); return; }
    const start = performance.now();
    const step = (now) => {
      const t = Math.min(1, (now - start) / 900);
      el.textContent = text(Math.round(target * (1 - Math.pow(1 - t, 3))));
      if (t < 1) requestAnimationFrame(step);
    };
    requestAnimationFrame(step);
  });
}
(function startPulse() {
  const box = document.getElementById("pulse");
  if (!box) return;
  const lines = ["Yeni kurye talebi alındı","İzmit teslimatı tamamlandı","Kurye görevlendirildi","Gebze teslimatı tamamlandı","Körfez bölgesinde kurye uygun","Acil kurye görevlendirildi"];
  let i = 0;
  box.textContent = lines[0];
  if (matchMedia("(prefers-reduced-motion: reduce)").matches) return;
  setInterval(() => { i = (i + 1) % lines.length; box.textContent = lines[i]; }, 3800);
})();
if (!location.hash) history.replaceState(null, "", "#anasayfa");
render();
</script>
</body>
</html>
