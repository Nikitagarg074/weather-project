<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>WeatherSync — Parallel City Forecast</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Mono:wght@300;400;500&display=swap" rel="stylesheet"/>
<style>
  :root {
    --bg: #04070f;
    --surface: #0b1120;
    --border: rgba(99,179,255,0.12);
    --accent-blue: #4fa3ff;
    --accent-cyan: #00e5cc;
    --accent-amber: #ffb347;
    --text-primary: #e8f2ff;
    --text-muted: #6b84a8;
    --card-1: linear-gradient(135deg, #0d1f3c 0%, #091529 100%);
    --card-2: linear-gradient(135deg, #0a1e1e 0%, #071518 100%);
    --card-3: linear-gradient(135deg, #1c1206 0%, #120c04 100%);
    --glow-1: rgba(79,163,255,0.15);
    --glow-2: rgba(0,229,204,0.15);
    --glow-3: rgba(255,179,71,0.15);
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: var(--bg);
    font-family: 'Syne', sans-serif;
    color: var(--text-primary);
    min-height: 100vh;
    overflow-x: hidden;
    position: relative;
  }

  /* Animated background grid */
  body::before {
    content: '';
    position: fixed; inset: 0;
    background-image:
      linear-gradient(rgba(79,163,255,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(79,163,255,0.04) 1px, transparent 1px);
    background-size: 48px 48px;
    animation: gridDrift 40s linear infinite;
    pointer-events: none;
    z-index: 0;
  }

  @keyframes gridDrift {
    0%   { transform: translate(0,0); }
    100% { transform: translate(48px, 48px); }
  }

  /* Orb blobs */
  .orb {
    position: fixed;
    border-radius: 50%;
    filter: blur(100px);
    pointer-events: none;
    z-index: 0;
    animation: orbFloat 12s ease-in-out infinite alternate;
  }
  .orb-1 { width: 500px; height: 500px; background: rgba(79,163,255,0.07); top: -150px; left: -150px; }
  .orb-2 { width: 400px; height: 400px; background: rgba(0,229,204,0.06); bottom: -100px; right: -100px; animation-delay: -6s; }
  .orb-3 { width: 300px; height: 300px; background: rgba(255,179,71,0.05); top: 50%; left: 50%; transform: translate(-50%,-50%); animation-delay: -3s; }

  @keyframes orbFloat {
    0%   { transform: translate(0,0) scale(1); }
    100% { transform: translate(30px, 20px) scale(1.05); }
  }

  .container {
    position: relative;
    z-index: 1;
    max-width: 1100px;
    margin: 0 auto;
    padding: 60px 24px 80px;
  }

  /* Header */
  header {
    text-align: center;
    margin-bottom: 64px;
  }

  .badge {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: rgba(79,163,255,0.08);
    border: 1px solid rgba(79,163,255,0.2);
    border-radius: 100px;
    padding: 6px 16px;
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--accent-blue);
    margin-bottom: 24px;
  }

  .badge-dot {
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--accent-cyan);
    animation: pulse 2s ease-in-out infinite;
  }

  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50%       { opacity: 0.4; transform: scale(0.7); }
  }

  h1 {
    font-size: clamp(2.4rem, 6vw, 4.2rem);
    font-weight: 800;
    letter-spacing: -0.03em;
    line-height: 1.08;
    background: linear-gradient(135deg, #e8f2ff 0%, #4fa3ff 50%, #00e5cc 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin-bottom: 16px;
  }

  .subtitle {
    font-family: 'DM Mono', monospace;
    font-size: 13px;
    color: var(--text-muted);
    letter-spacing: 0.05em;
  }

  /* Code highlight in subtitle */
  .code-tag {
    color: var(--accent-cyan);
    background: rgba(0,229,204,0.08);
    padding: 2px 8px;
    border-radius: 4px;
    font-size: 12px;
  }

  /* City selector */
  .city-controls {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
    justify-content: center;
    margin-bottom: 48px;
  }

  .city-input-group {
    display: flex;
    align-items: center;
    gap: 0;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    overflow: hidden;
    transition: border-color 0.2s;
  }

  .city-input-group:focus-within {
    border-color: rgba(79,163,255,0.4);
    box-shadow: 0 0 0 3px rgba(79,163,255,0.06);
  }

  .city-label {
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--text-muted);
    padding: 0 12px;
    border-right: 1px solid var(--border);
    height: 100%;
    display: flex;
    align-items: center;
    white-space: nowrap;
    min-height: 44px;
  }

  .city-input {
    background: transparent;
    border: none;
    outline: none;
    color: var(--text-primary);
    font-family: 'Syne', sans-serif;
    font-size: 14px;
    font-weight: 600;
    padding: 12px 16px;
    width: 160px;
  }

  .city-input::placeholder { color: rgba(107,132,168,0.5); font-weight: 400; }

  /* Fetch button */
  .fetch-btn {
    display: flex;
    align-items: center;
    gap: 10px;
    background: linear-gradient(135deg, #1a4a8a 0%, #0a2d5e 100%);
    border: 1px solid rgba(79,163,255,0.3);
    border-radius: 14px;
    color: var(--accent-blue);
    font-family: 'Syne', sans-serif;
    font-size: 14px;
    font-weight: 700;
    letter-spacing: 0.02em;
    padding: 14px 32px;
    cursor: pointer;
    transition: all 0.25s;
    position: relative;
    overflow: hidden;
  }

  .fetch-btn::after {
    content: '';
    position: absolute; inset: 0;
    background: linear-gradient(135deg, rgba(79,163,255,0.15), transparent);
    opacity: 0;
    transition: opacity 0.25s;
  }

  .fetch-btn:hover { transform: translateY(-2px); box-shadow: 0 8px 32px rgba(79,163,255,0.2); }
  .fetch-btn:hover::after { opacity: 1; }
  .fetch-btn:active { transform: translateY(0); }
  .fetch-btn:disabled { opacity: 0.5; cursor: not-allowed; transform: none; }

  .btn-icon { font-size: 18px; }

  /* Loading */
  #loading {
    display: none;
    text-align: center;
    padding: 80px 0;
  }

  .spinner-ring {
    width: 64px; height: 64px;
    border-radius: 50%;
    border: 2px solid rgba(79,163,255,0.1);
    border-top-color: var(--accent-blue);
    border-right-color: var(--accent-cyan);
    animation: spin 0.9s linear infinite;
    margin: 0 auto 24px;
  }

  @keyframes spin { to { transform: rotate(360deg); } }

  .loading-text {
    font-family: 'DM Mono', monospace;
    font-size: 12px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--text-muted);
    animation: blink 1.4s ease-in-out infinite;
  }

  .promise-viz {
    display: flex;
    justify-content: center;
    gap: 24px;
    margin-top: 24px;
  }

  .promise-dot {
    width: 10px; height: 10px;
    border-radius: 50%;
    background: var(--accent-blue);
    animation: promiseBounce 1.2s ease-in-out infinite;
  }

  .promise-dot:nth-child(2) { background: var(--accent-cyan); animation-delay: 0.2s; }
  .promise-dot:nth-child(3) { background: var(--accent-amber); animation-delay: 0.4s; }

  @keyframes promiseBounce {
    0%, 100% { transform: translateY(0); opacity: 0.4; }
    50%       { transform: translateY(-12px); opacity: 1; }
  }

  @keyframes blink {
    0%, 100% { opacity: 1; }
    50%       { opacity: 0.4; }
  }

  /* Error */
  #error-box {
    display: none;
    background: rgba(255,80,80,0.06);
    border: 1px solid rgba(255,80,80,0.2);
    border-radius: 16px;
    padding: 24px 32px;
    text-align: center;
    margin-bottom: 32px;
  }

  .error-icon { font-size: 32px; margin-bottom: 12px; }
  .error-msg { font-size: 14px; color: #ff8080; font-family: 'DM Mono', monospace; }

  /* Cards grid */
  #cards-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 24px;
    opacity: 0;
    transform: translateY(24px);
    transition: opacity 0.6s ease, transform 0.6s ease;
  }

  #cards-grid.visible {
    opacity: 1;
    transform: translateY(0);
  }

  /* Weather Card */
  .weather-card {
    position: relative;
    border-radius: 24px;
    overflow: hidden;
    border: 1px solid var(--border);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
    animation: cardIn 0.5s ease both;
  }

  @keyframes cardIn {
    from { opacity: 0; transform: translateY(32px) scale(0.96); }
    to   { opacity: 1; transform: translateY(0) scale(1); }
  }

  .weather-card:nth-child(1) { animation-delay: 0.05s; }
  .weather-card:nth-child(2) { animation-delay: 0.15s; }
  .weather-card:nth-child(3) { animation-delay: 0.25s; }

  .weather-card:hover {
    transform: translateY(-6px);
    box-shadow: 0 24px 60px rgba(0,0,0,0.4);
  }

  .card-bg {
    position: absolute; inset: 0;
    z-index: 0;
  }

  .weather-card:nth-child(1) .card-bg { background: var(--card-1); }
  .weather-card:nth-child(2) .card-bg { background: var(--card-2); }
  .weather-card:nth-child(3) .card-bg { background: var(--card-3); }

  .card-glow {
    position: absolute; inset: 0;
    z-index: 0;
    opacity: 0;
    transition: opacity 0.4s;
  }

  .weather-card:nth-child(1) .card-glow { background: radial-gradient(circle at 30% 30%, var(--glow-1), transparent 60%); }
  .weather-card:nth-child(2) .card-glow { background: radial-gradient(circle at 30% 30%, var(--glow-2), transparent 60%); }
  .weather-card:nth-child(3) .card-glow { background: radial-gradient(circle at 30% 30%, var(--glow-3), transparent 60%); }

  .weather-card:hover .card-glow { opacity: 1; }

  .card-inner {
    position: relative;
    z-index: 1;
    padding: 32px;
  }

  .card-header {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    margin-bottom: 32px;
  }

  .city-info {}

  .city-name {
    font-size: 22px;
    font-weight: 800;
    letter-spacing: -0.02em;
    line-height: 1;
    margin-bottom: 6px;
  }

  .country-tag {
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--text-muted);
  }

  .weather-emoji {
    font-size: 48px;
    line-height: 1;
    filter: drop-shadow(0 4px 12px rgba(0,0,0,0.3));
    animation: emojiFloat 4s ease-in-out infinite;
  }

  @keyframes emojiFloat {
    0%, 100% { transform: translateY(0) rotate(-3deg); }
    50%       { transform: translateY(-6px) rotate(3deg); }
  }

  .temp-display {
    margin-bottom: 24px;
  }

  .temp-value {
    font-size: 72px;
    font-weight: 800;
    letter-spacing: -0.04em;
    line-height: 1;
    display: inline-block;
  }

  .weather-card:nth-child(1) .temp-value { color: var(--accent-blue); }
  .weather-card:nth-child(2) .temp-value { color: var(--accent-cyan); }
  .weather-card:nth-child(3) .temp-value { color: var(--accent-amber); }

  .temp-unit {
    font-size: 28px;
    font-weight: 600;
    vertical-align: super;
    opacity: 0.5;
    margin-left: 2px;
  }

  .condition-text {
    font-family: 'DM Mono', monospace;
    font-size: 12px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--text-muted);
    margin-top: 4px;
  }

  /* Stats row */
  .stats-row {
    display: flex;
    gap: 0;
    border-top: 1px solid var(--border);
    padding-top: 20px;
    margin-top: 8px;
  }

  .stat-item {
    flex: 1;
    text-align: center;
    padding: 0 12px;
    position: relative;
  }

  .stat-item + .stat-item::before {
    content: '';
    position: absolute; left: 0; top: 10%; bottom: 10%;
    width: 1px;
    background: var(--border);
  }

  .stat-icon { font-size: 18px; margin-bottom: 4px; }

  .stat-value {
    font-size: 15px;
    font-weight: 700;
    display: block;
  }

  .stat-label {
    font-family: 'DM Mono', monospace;
    font-size: 9px;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--text-muted);
    margin-top: 2px;
  }

  /* Timestamp */
  .card-footer {
    margin-top: 20px;
    display: flex;
    align-items: center;
    gap: 8px;
    font-family: 'DM Mono', monospace;
    font-size: 10px;
    color: rgba(107,132,168,0.5);
    letter-spacing: 0.08em;
  }

  .live-dot {
    width: 5px; height: 5px;
    border-radius: 50%;
    background: var(--accent-cyan);
    animation: pulse 2s infinite;
  }

  /* Error card */
  .card-error {
    background: rgba(255,80,80,0.06);
    border: 1px dashed rgba(255,80,80,0.2);
    border-radius: 24px;
    padding: 48px 32px;
    text-align: center;
  }

  .card-error .error-icon { font-size: 40px; margin-bottom: 12px; }
  .card-error .error-city { font-size: 16px; font-weight: 700; margin-bottom: 8px; }
  .card-error .error-detail { font-size: 12px; color: #ff8080; font-family: 'DM Mono', monospace; }

  /* Code section */
  .code-section {
    margin-top: 72px;
    background: rgba(11,17,32,0.8);
    border: 1px solid var(--border);
    border-radius: 20px;
    overflow: hidden;
  }

  .code-topbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 14px 20px;
    border-bottom: 1px solid var(--border);
    background: rgba(255,255,255,0.02);
  }

  .code-dots { display: flex; gap: 6px; }
  .code-dot { width: 10px; height: 10px; border-radius: 50%; }
  .code-dot:nth-child(1) { background: #ff5f57; }
  .code-dot:nth-child(2) { background: #febc2e; }
  .code-dot:nth-child(3) { background: #28c840; }

  .code-filename {
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    color: var(--text-muted);
    letter-spacing: 0.05em;
  }

  .code-body {
    padding: 24px 28px;
    font-family: 'DM Mono', monospace;
    font-size: 12.5px;
    line-height: 1.9;
    overflow-x: auto;
    color: #8899bb;
  }

  .c-comment { color: #445566; }
  .c-keyword { color: #7dd3fc; }
  .c-fn { color: #86efac; }
  .c-string { color: #fcd34d; }
  .c-const { color: #c084fc; }
  .c-num { color: var(--accent-amber); }

  /* Footer */
  .page-footer {
    margin-top: 80px;
    text-align: center;
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    color: rgba(107,132,168,0.35);
    letter-spacing: 0.1em;
    line-height: 2;
  }

  /* Responsive */
  @media (max-width: 640px) {
    .city-controls { flex-direction: column; align-items: center; }
    .city-input { width: 140px; }
    .temp-value { font-size: 56px; }
  }
</style>
</head>
<body>
<div class="orb orb-1"></div>
<div class="orb orb-2"></div>
<div class="orb orb-3"></div>

<div class="container">

  <!-- Header -->
  <header>
    <div class="badge">
      <span class="badge-dot"></span>
      Promise.all · Open-Meteo API · Real-time
    </div>
    <h1>WeatherSync</h1>
    <p class="subtitle">
      Fetching <span class="code-tag">3 cities</span> simultaneously via
      <span class="code-tag">Promise.all()</span>
    </p>
  </header>

  <!-- City Controls -->
  <div class="city-controls">
    <div class="city-input-group">
      <span class="city-label">City 1</span>
      <input class="city-input" id="city1" type="text" placeholder="Tokyo" value="Tokyo"/>
    </div>
    <div class="city-input-group">
      <span class="city-label">City 2</span>
      <input class="city-input" id="city2" type="text" placeholder="New York" value="New York"/>
    </div>
    <div class="city-input-group">
      <span class="city-label">City 3</span>
      <input class="city-input" id="city3" type="text" placeholder="Paris" value="Paris"/>
    </div>
    <button class="fetch-btn" id="fetch-btn" onclick="fetchAllCities()">
      <span class="btn-icon">⚡</span> Fetch Weather
    </button>
  </div>

  <!-- Loading -->
  <div id="loading">
    <div class="spinner-ring"></div>
    <div class="loading-text">Resolving promises...</div>
    <div class="promise-viz">
      <div class="promise-dot"></div>
      <div class="promise-dot"></div>
      <div class="promise-dot"></div>
    </div>
  </div>

  <!-- Error Box -->
  <div id="error-box">
    <div class="error-icon">⚠️</div>
    <div class="error-msg" id="error-msg">Something went wrong.</div>
  </div>

  <!-- Cards -->
  <div id="cards-grid"></div>

  <!-- Code Snippet -->
  <div class="code-section">
    <div class="code-topbar">
      <div class="code-dots">
        <div class="code-dot"></div>
        <div class="code-dot"></div>
        <div class="code-dot"></div>
      </div>
      <span class="code-filename">weather.js — Promise.all in action</span>
      <span></span>
    </div>
    <div class="code-body"><pre><span class="c-comment">// Geocoding: city name → coordinates</span>
<span class="c-keyword">async function</span> <span class="c-fn">getCoords</span>(city) {
  <span class="c-keyword">const</span> url = <span class="c-string">`https://geocoding-api.open-meteo.com/v1/search?name=${city}&count=1`</span>;
  <span class="c-keyword">const</span> data = <span class="c-keyword">await</span> (<span class="c-keyword">await</span> <span class="c-fn">fetch</span>(url)).<span class="c-fn">json</span>();
  <span class="c-keyword">return</span> { lat: data.results[<span class="c-num">0</span>].latitude, lon: data.results[<span class="c-num">0</span>].longitude };
}

<span class="c-comment">// Single city weather fetch</span>
<span class="c-keyword">async function</span> <span class="c-fn">fetchWeather</span>(city) {
  <span class="c-keyword">const</span> { lat, lon } = <span class="c-keyword">await</span> <span class="c-fn">getCoords</span>(city);
  <span class="c-keyword">const</span> url = <span class="c-string">`https://api.open-meteo.com/v1/forecast?latitude=${lat}
    &amp;longitude=${lon}&amp;current_weather=true&amp;hourly=relativehumidity_2m,windspeed_10m`</span>;
  <span class="c-keyword">return</span> (<span class="c-keyword">await</span> <span class="c-fn">fetch</span>(url)).<span class="c-fn">json</span>();
}

<span class="c-comment">// ✨ The magic — 3 cities fetched SIMULTANEOUSLY</span>
<span class="c-keyword">const</span> [tokyo, newYork, paris] = <span class="c-keyword">await</span> Promise.<span class="c-fn">all</span>([
  <span class="c-fn">fetchWeather</span>(<span class="c-string">"Tokyo"</span>),
  <span class="c-fn">fetchWeather</span>(<span class="c-string">"New York"</span>),
  <span class="c-fn">fetchWeather</span>(<span class="c-string">"Paris"</span>)
]);</pre></div>
  </div>

  <!-- Footer -->
  <div class="page-footer">
    <div>Live data · Open-Meteo API · Zero API Key Required</div>
    <div>Built with vanilla JS · Promise.all() · fetch()</div>
  </div>
</div>

<script>
const WMO_CODES = {
  0:  { label: "Clear Sky",        emoji: "☀️"  },
  1:  { label: "Mainly Clear",     emoji: "🌤️"  },
  2:  { label: "Partly Cloudy",    emoji: "⛅"   },
  3:  { label: "Overcast",         emoji: "☁️"  },
  45: { label: "Foggy",            emoji: "🌫️"  },
  48: { label: "Icy Fog",          emoji: "🌫️"  },
  51: { label: "Light Drizzle",    emoji: "🌦️"  },
  53: { label: "Moderate Drizzle", emoji: "🌧️"  },
  55: { label: "Dense Drizzle",    emoji: "🌧️"  },
  61: { label: "Slight Rain",      emoji: "🌧️"  },
  63: { label: "Moderate Rain",    emoji: "🌧️"  },
  65: { label: "Heavy Rain",       emoji: "⛈️"  },
  71: { label: "Slight Snow",      emoji: "🌨️"  },
  73: { label: "Moderate Snow",    emoji: "❄️"  },
  75: { label: "Heavy Snow",       emoji: "🌨️"  },
  80: { label: "Slight Showers",   emoji: "🌦️"  },
  81: { label: "Moderate Showers", emoji: "🌧️"  },
  82: { label: "Violent Showers",  emoji: "⛈️"  },
  95: { label: "Thunderstorm",     emoji: "⛈️"  },
  99: { label: "Thunderstorm+Hail",emoji: "🌩️"  }
};

const CARD_ACCENTS = ["#4fa3ff", "#00e5cc", "#ffb347"];

function getCondition(code) {
  return WMO_CODES[code] || { label: "Unknown", emoji: "🌡️" };
}

function windDesc(speed) {
  if (speed < 5) return "Calm";
  if (speed < 20) return "Gentle";
  if (speed < 40) return "Moderate";
  if (speed < 60) return "Strong";
  return "Storm";
}

async function geocode(cityName) {
  const res = await fetch(
    `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(cityName)}&count=1&language=en&format=json`
  );
  const data = await res.json();
  if (!data.results || data.results.length === 0) throw new Error(`City not found: ${cityName}`);
  const r = data.results[0];
  return { lat: r.latitude, lon: r.longitude, name: r.name, country: r.country || "" };
}

async function fetchWeather(cityName) {
  const geo = await geocode(cityName);
  const url = `https://api.open-meteo.com/v1/forecast?latitude=${geo.lat}&longitude=${geo.lon}`
    + `&current_weather=true&hourly=relativehumidity_2m,windspeed_10m&timezone=auto&forecast_days=1`;
  const res = await fetch(url);
  const data = await res.json();
  return {
    cityInput: cityName,
    name: geo.name,
    country: geo.country,
    temp: Math.round(data.current_weather.temperature),
    windspeed: Math.round(data.current_weather.windspeed),
    weathercode: data.current_weather.weathercode,
    humidity: data.hourly?.relativehumidity_2m?.[0] ?? "–",
    time: data.current_weather.time
  };
}

function buildCard(data, idx) {
  const cond = getCondition(data.weathercode);
  const accent = CARD_ACCENTS[idx] || "#4fa3ff";
  const now = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
  return `
  <div class="weather-card" style="animation-delay:${0.05 + idx * 0.1}s">
    <div class="card-bg"></div>
    <div class="card-glow"></div>
    <div class="card-inner">
      <div class="card-header">
        <div class="city-info">
          <div class="city-name">${data.name}</div>
          <div class="country-tag">📍 ${data.country}</div>
        </div>
        <div class="weather-emoji">${cond.emoji}</div>
      </div>
      <div class="temp-display">
        <span class="temp-value" style="color:${accent}">${data.temp}</span><span class="temp-unit">°C</span>
        <div class="condition-text">${cond.label}</div>
      </div>
      <div class="stats-row">
        <div class="stat-item">
          <div class="stat-icon">💧</div>
          <span class="stat-value">${data.humidity}%</span>
          <div class="stat-label">Humidity</div>
        </div>
        <div class="stat-item">
          <div class="stat-icon">🌬️</div>
          <span class="stat-value">${data.windspeed} km/h</span>
          <div class="stat-label">Wind</div>
        </div>
        <div class="stat-item">
          <div class="stat-icon">🧭</div>
          <span class="stat-value">${windDesc(data.windspeed)}</span>
          <div class="stat-label">Condition</div>
        </div>
      </div>
      <div class="card-footer">
        <div class="live-dot"></div>
        LIVE · Updated ${now}
      </div>
    </div>
  </div>`;
}

function buildErrorCard(cityName, msg) {
  return `
  <div class="card-error">
    <div class="error-icon">❌</div>
    <div class="error-city">${cityName}</div>
    <div class="error-detail">${msg}</div>
  </div>`;
}

async function fetchAllCities() {
  const cities = [
    document.getElementById('city1').value.trim(),
    document.getElementById('city2').value.trim(),
    document.getElementById('city3').value.trim()
  ].filter(Boolean);

  if (cities.length < 1) return;

  const btn = document.getElementById('fetch-btn');
  const loading = document.getElementById('loading');
  const errorBox = document.getElementById('error-box');
  const grid = document.getElementById('cards-grid');

  btn.disabled = true;
  btn.innerHTML = `<span class="btn-icon">⏳</span> Fetching...`;
  loading.style.display = 'block';
  errorBox.style.display = 'none';
  grid.classList.remove('visible');
  grid.innerHTML = '';

  try {
    // ✨ Promise.all — all 3 fetched simultaneously
    const results = await Promise.allSettled(
      cities.map(city => fetchWeather(city))
    );

    loading.style.display = 'none';

    let html = '';
    results.forEach((result, i) => {
      if (result.status === 'fulfilled') {
        html += buildCard(result.value, i);
      } else {
        html += buildErrorCard(cities[i], result.reason?.message || 'Failed to fetch');
      }
    });

    grid.innerHTML = html;
    // Trigger animation
    requestAnimationFrame(() => {
      requestAnimationFrame(() => grid.classList.add('visible'));
    });

  } catch (err) {
    loading.style.display = 'none';
    errorBox.style.display = 'block';
    document.getElementById('error-msg').textContent = err.message;
  }

  btn.disabled = false;
  btn.innerHTML = `<span class="btn-icon">⚡</span> Fetch Weather`;
}

// Auto-fetch on load
window.addEventListener('DOMContentLoaded', () => {
  setTimeout(fetchAllCities, 600);
});
</script>
</body>
</html># weather-project
