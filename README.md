```html
<!DOCTYPE html>
<html lang="es" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FC Barcelona Match Center</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Fuente Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'BlinkMacSystemFont', 'sans-serif'],
          },
          colors: {
            fcb: {
              blue: '#004D98',
              garnet: '#A50044',
              gold: '#EDBB00',
              bg: '#080C14',
              card: '#101726',
              hero: '#151F33',
              row: '#141D2E',
            }
          }
        }
      }
    };
  </script>
  <style>
    body {
      background-color: #080C14;
      background-image:
        radial-gradient(circle at 20% 8%, rgba(0, 77, 152, 0.14), transparent 40%),
        radial-gradient(circle at 80% 10%, rgba(165, 0, 68, 0.12), transparent 38%);
      background-attachment: fixed;
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    @keyframes pulse-live {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.4; transform: scale(0.82); }
    }
    .animate-live-dot {
      animation: pulse-live 1.25s ease-in-out infinite;
    }
    .hero-surface {
      background-color: #151F33;
      background-image:
        radial-gradient(circle at 0% 0%, rgba(0, 77, 152, 0.22), transparent 55%),
        radial-gradient(circle at 100% 100%, rgba(165, 0, 68, 0.18), transparent 55%);
    }
  </style>
</head>
<body class="text-slate-100 font-sans antialiased min-h-screen flex items-start justify-center px-3 py-4 sm:py-7 selection:bg-[#A50044] selection:text-white">

  <!-- Contenedor principal: 460px compacto por defecto / 860px en vista ancha -->
  <div id="widget-shell" class="w-full max-w-[460px] transition-all duration-300 ease-out">

    <!-- Tarjeta principal del Widget -->
    <div class="rounded-[20px] bg-[#101726] border border-white/[0.08] shadow-[0_24px_60px_rgba(0,0,0,0.6)] overflow-hidden">

      <!-- Barra superior decorativa Blaugrana (3px) -->
      <div class="h-[3px] w-full bg-gradient-to-r from-[#004D98] via-[#A50044] to-[#EDBB00]"></div>

      <!-- HEADER LIMPIO (una sola fila) -->
      <header class="px-4 py-3.5 border-b border-white/[0.06] flex items-center justify-between gap-2">
        <!-- Izquierda: Escudo 32px + Título -->
        <div class="flex items-center gap-2.5 min-w-0">
          <div id="header-fcb-crest" class="w-8 h-8 shrink-0 flex items-center justify-center"></div>
          <div class="min-w-0">
            <h1 class="text-[16px] font-bold tracking-tight text-white leading-tight truncate">
              FC Barcelona
            </h1>
            <p class="text-[11px] text-slate-400 leading-tight mt-0.5 truncate">
              Match Center • Perú
            </p>
          </div>
        </div>

        <!-- Derecha: Reloj 12h compacto + Expandir + Configuración -->
        <div class="flex items-center gap-1 shrink-0">
          <span id="header-clock" class="text-[12px] font-medium text-slate-300 tabular-nums mr-1.5 select-none">
            --:-- --
          </span>
          <button
            id="btn-expand"
            type="button"
            title="Alternar vista compacta / ancha"
            aria-label="Alternar vista compacta o ancha"
            class="w-8 h-8 rounded-lg flex items-center justify-center text-slate-400 hover:text-white hover:bg-white/[0.07] transition active:scale-95"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 8V4m0 0h4M4 4l5 5m11-1V4m0 0h-4m4 0l-5 5M4 16v4m0 0h4m-4 0l5-5m11 5v-4m0 4h-4m4 0l-5-5" />
            </svg>
          </button>
          <button
            id="btn-settings"
            type="button"
            title="Configuración"
            aria-label="Abrir configuración"
            class="w-8 h-8 rounded-lg flex items-center justify-center text-slate-400 hover:text-white hover:bg-white/[0.07] transition active:scale-95"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
          </button>
        </div>
      </header>

      <!-- CUERPO ADAPTATIVO (1 columna en 460px / 2 columnas en 860px) -->
      <div id="widget-body" class="p-4 space-y-4">

        <!-- COLUMNA 1: TARJETA HERO -->
        <section id="hero-column" class="min-w-0">
          <div class="hero-surface rounded-2xl border border-white/[0.08] p-4 shadow-lg">
            <!-- Micro-fila superior -->
            <div class="flex items-center justify-between gap-2 mb-4">
              <span id="hero-comp-pill" class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-[11px] font-semibold bg-white/[0.06] text-slate-200 border border-white/[0.08]">
                <span class="w-1.5 h-1.5 rounded-full bg-[#EDBB00]"></span>
                <span>Copa del Rey</span>
              </span>
              <span id="hero-status-pill" class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-[11px] font-bold tracking-wide bg-[#EDBB00]/15 text-[#EDBB00] border border-[#EDBB00]/25 tabular-nums">
                HOY • 3:00 PM
              </span>
            </div>

            <!-- Grid de enfrentamiento (3 columnas equilibradas) -->
            <div class="grid grid-cols-3 items-center gap-2 my-1">
              <!-- Equipo Local -->
              <div class="flex flex-col items-center text-center min-w-0">
                <div id="hero-home-logo" class="w-[64px] h-[64px] rounded-full bg-white/[0.05] border border-white/[0.07] flex items-center justify-center p-1.5"></div>
                <p id="hero-home-name" class="mt-2 text-[12px] sm:text-[13px] font-bold text-white leading-tight truncate w-full">
                  Real Zaragoza
                </p>
                <span class="text-[10px] text-slate-400 mt-0.5">Local</span>
              </div>

              <!-- Centro: VS + Cuenta regresiva / Marcador en vivo -->
              <div class="flex flex-col items-center justify-center text-center min-w-0">
                <div id="hero-center-main" class="text-[26px] font-black tracking-tight text-white tabular-nums leading-none">
                  VS
                </div>
                <div id="hero-center-sub" class="mt-2 px-2 py-0.5 rounded-md bg-black/30 border border-white/[0.06] text-[11px] font-bold text-[#EDBB00] tabular-nums whitespace-nowrap">
                  --h --m --s
                </div>
              </div>

              <!-- Equipo Visita -->
              <div class="flex flex-col items-center text-center min-w-0">
                <div id="hero-away-logo" class="w-[64px] h-[64px] rounded-full bg-white/[0.05] border border-white/[0.07] flex items-center justify-center p-1.5"></div>
                <p id="hero-away-name" class="mt-2 text-[12px] sm:text-[13px] font-bold text-white leading-tight truncate w-full">
                  FC Barcelona
                </p>
                <span class="text-[10px] text-slate-400 mt-0.5">Visita</span>
              </div>
            </div>

            <!-- Estadio y hora -->
            <p id="hero-venue" class="mt-3.5 text-center text-[11px] text-slate-400 truncate">
              Estadio La Romareda • Hoy, 3:00 PM PET
            </p>

            <!-- Ticker de eventos en vivo (solo visible cuando está En Vivo o en Demo Vivo) -->
            <div id="hero-events-ticker" class="hidden mt-3 pt-2.5 border-t border-white/[0.07] max-h-[92px] overflow-y-auto no-scrollbar space-y-1.5"></div>

            <!-- Fila minimalista de acciones (sin selects nativos) -->
            <div class="mt-3.5 pt-3 border-t border-white/[0.07] flex items-center justify-between gap-2">
              <!-- Izquierda: Píldora Auto 1s + timestamp 12h -->
              <div class="flex items-center gap-2 min-w-0">
                <button
                  id="btn-auto-cycle"
                  type="button"
                  title="Haz clic para cambiar el intervalo (1s → 3s → 5s → 15s → 30s → 60s → Off)"
                  class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-white/[0.06] hover:bg-white/[0.11] border border-white/[0.08] text-[11px] font-semibold text-slate-200 transition active:scale-95 shrink-0"
                >
                  <span id="auto-dot" class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-live-dot"></span>
                  <span id="auto-label" class="tabular-nums">Auto 1s</span>
                </button>
                <span id="last-sync-time" class="text-[10px] text-slate-500 tabular-nums truncate">
                  --:--:-- --
                </span>
              </div>

              <!-- Derecha: Botón refrescar + Demo Vivo -->
              <div class="flex items-center gap-1.5 shrink-0">
                <button
                  id="btn-refresh"
                  type="button"
                  title="Actualizar ahora"
                  aria-label="Actualizar ahora"
                  class="w-7 h-7 rounded-full bg-white/[0.06] hover:bg-white/[0.12] border border-white/[0.08] flex items-center justify-center text-slate-300 hover:text-white transition active:scale-95"
                >
                  <svg id="refresh-icon" class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.1" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
                  </svg>
                </button>
                <button
                  id="btn-demo"
                  type="button"
                  class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-[#A50044]/25 hover:bg-[#A50044]/40 border border-[#A50044]/45 text-[11px] font-semibold text-rose-200 transition active:scale-95"
                >
                  <span id="demo-dot" class="w-1.5 h-1.5 rounded-full bg-rose-400"></span>
                  <span id="demo-label">Demo Vivo</span>
                </button>
              </div>
            </div>
          </div>
        </section>

        <!-- COLUMNA 2: PESTAÑAS, FILTROS Y LISTAS -->
        <section id="lists-column" class="min-w-0 space-y-3">
          <!-- Barra segmentada de pestañas -->
          <div class="grid grid-cols-3 gap-1 p-1 rounded-xl bg-black/30 border border-white/[0.06]" role="tablist">
            <button data-tab="upcoming" role="tab" aria-selected="true" class="tab-btn py-1.5 px-2 rounded-lg text-[12px] font-semibold transition text-white bg-[#004D98] shadow-sm">
              Próximos
            </button>
            <button data-tab="results" role="tab" aria-selected="false" class="tab-btn py-1.5 px-2 rounded-lg text-[12px] font-semibold transition text-slate-400 hover:text-white">
              Resultados
            </button>
            <button data-tab="stats" role="tab" aria-selected="false" class="tab-btn py-1.5 px-2 rounded-lg text-[12px] font-semibold transition text-slate-400 hover:text-white">
              Racha y Stats
            </button>
          </div>

          <!-- Fila delgada de filtros por competición -->
          <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-0.5" aria-label="Filtrar por competición">
            <button data-comp="Todas" class="comp-pill shrink-0 px-3 py-1 rounded-full text-[11px] font-semibold transition bg-[#EDBB00] text-slate-950">
              Todas
            </button>
            <button data-comp="LaLiga" class="comp-pill shrink-0 px-3 py-1 rounded-full text-[11px] font-semibold transition bg-white/[0.05] text-slate-300 hover:bg-white/[0.1] border border-white/[0.06]">
              LaLiga
            </button>
            <button data-comp="Champions" class="comp-pill shrink-0 px-3 py-1 rounded-full text-[11px] font-semibold transition bg-white/[0.05] text-slate-300 hover:bg-white/[0.1] border border-white/[0.06]">
              Champions
            </button>
            <button data-comp="Copa del Rey" class="comp-pill shrink-0 px-3 py-1 rounded-full text-[11px] font-semibold transition bg-white/[0.05] text-slate-300 hover:bg-white/[0.1] border border-white/[0.06]">
              Copa del Rey
            </button>
          </div>

          <!-- Contenido dinámico -->
          <main id="tab-content" class="min-h-[240px]"></main>
        </section>

      </div>
    </div>
  </div>

  <!-- MODAL DE CONFIGURACIÓN (solo al pulsar el engranaje) -->
  <div id="settings-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/70 backdrop-blur-sm">
    <div class="w-full max-w-sm rounded-2xl bg-[#101726] border border-white/[0.1] shadow-2xl overflow-hidden">
      <div class="px-4 py-3.5 border-b border-white/[0.07] flex items-center justify-between">
        <h2 class="text-[14px] font-bold text-white">Configuración</h2>
        <button id="btn-close-settings" type="button" aria-label="Cerrar" class="w-7 h-7 rounded-lg flex items-center justify-center text-slate-400 hover:text-white hover:bg-white/10 transition">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <div class="p-4 space-y-4 text-[12px] text-slate-300">
        <!-- Estado de conexión -->
        <div class="flex items-center justify-between px-3 py-2.5 rounded-xl bg-white/[0.04] border border-white/[0.06]">
          <span class="text-slate-400">Datos en vivo</span>
          <span id="modal-status-badge" class="inline-flex items-center gap-1.5 font-semibold text-amber-300">
            <span id="modal-status-dot" class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>
            <span id="modal-status-text">Verificando ESPN...</span>
          </span>
        </div>

        <!-- Selector de velocidad de actualización -->
        <div class="space-y-2">
          <p class="font-semibold text-slate-200">Velocidad de actualización</p>
          <div id="modal-speed-grid" class="grid grid-cols-4 gap-1.5">
            <!-- Generado por JS -->
          </div>
        </div>

        <!-- API Key opcional -->
        <div class="space-y-1.5">
          <label for="input-api-key" class="block font-semibold text-slate-200">
            API Key (Opcional)
          </label>
          <div class="flex gap-1.5">
            <input
              id="input-api-key"
              type="password"
              placeholder="football-data.org token..."
              class="flex-1 min-w-0 px-3 py-2 rounded-xl bg-black/40 border border-white/10 text-white placeholder-slate-500 text-[12px] focus:outline-none focus:border-[#004D98]"
            />
            <button id="btn-save-key" type="button" class="px-3 py-2 rounded-xl bg-[#004D98] hover:bg-[#005bb5] text-white font-semibold transition">
              Guardar
            </button>
          </div>
        </div>

        <!-- Enlaces rápidos externos -->
        <div class="pt-3 border-t border-white/[0.07] space-y-2">
          <p class="font-semibold text-slate-200">Marcadores externos en directo</p>
          <div class="grid grid-cols-2 gap-2">
            <a href="https://www.google.com/search?q=FC+Barcelona+partidos" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2 px-3 rounded-xl bg-white/[0.05] hover:bg-white/[0.1] border border-white/[0.07] text-white font-semibold transition">
              <span>Google Live</span>
              <span class="text-slate-400">↗</span>
            </a>
            <a href="https://www.365scores.com/es/football/team/barcelona-132" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2 px-3 rounded-xl bg-white/[0.05] hover:bg-white/[0.1] border border-white/[0.07] text-white font-semibold transition">
              <span>365Scores</span>
              <span class="text-slate-400">↗</span>
            </a>
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    /**
     * =========================================================================
     * FC BARCELONA MATCH CENTER — MOTOR PRINCIPAL
     * Formato 12h estricto (America/Lima) • Escudos ESPN + SVG Heráldico • 1s Polling
     * =========================================================================
     */

    // -------------------------------------------------------------------------
    // 1. UTILIDAD ESTRICTA DE HORA EN FORMATO 12 HORAS (AMERICA/LIMA)
    // -------------------------------------------------------------------------
    function formatTime12h(dateObj, includeSeconds = false) {
      try {
        const d = dateObj instanceof Date ? dateObj : new Date(dateObj);
        if (Number.isNaN(d.getTime())) return '3:00 PM';
        return new Intl.DateTimeFormat('en-US', {
          timeZone: 'America/Lima',
          hour: 'numeric',
          minute: '2-digit',
          ...(includeSeconds ? { second: '2-digit' } : {}),
          hour12: true
        }).format(d);
      } catch {
        return '3:00 PM';
      }
    }

    function formatShortDateES(dateObj) {
      try {
        const d = dateObj instanceof Date ? dateObj : new Date(dateObj);
        if (Number.isNaN(d.getTime())) return '';
        const formatted = new Intl.DateTimeFormat('es-PE', {
          timeZone: 'America/Lima',
          weekday: 'short',
          day: 'numeric',
          month: 'short'
        }).format(d);
        return formatted
          .replace(/\./g, '')
          .replace(/(^|\s)\S/g, l => l.toUpperCase());
      } catch {
        return '';
      }
    }

    // -------------------------------------------------------------------------
    // 2. CATÁLOGO DE CLUBES (ESPN IDs + ESCUDO HERÁLDICO SVG DATA URI)
    // -------------------------------------------------------------------------
    const CLUBS = {
      'FC Barcelona':       { espnId: 83,   abbr: 'FCB', c1: '#004D98', c2: '#A50044', accent: '#EDBB00', style: 'barca' },
      'Real Zaragoza':      { espnId: 91,   abbr: 'RZG', c1: '#FFFFFF', c2: '#0055A4', accent: '#EDBB00', style: 'split' },
      'Villarreal':         { espnId: 102,  abbr: 'VIL', c1: '#FDE047', c2: '#005187', accent: '#EAB308', style: 'solid' },
      'Espanyol':           { espnId: 88,   abbr: 'ESP', c1: '#007FC8', c2: '#FFFFFF', accent: '#FACC15', style: 'stripes' },
      'Real Madrid':        { espnId: 86,   abbr: 'RMA', c1: '#FFFFFF', c2: '#1D4ED8', accent: '#F59E0B', style: 'sash' },
      'Atlético de Madrid': { espnId: 1068, abbr: 'ATM', c1: '#CB3524', c2: '#FFFFFF', accent: '#1D3C85', style: 'stripes' },
      'Athletic Club':      { espnId: 93,   abbr: 'ATH', c1: '#EE2523', c2: '#FFFFFF', accent: '#111827', style: 'stripes' },
      'Real Betis':         { espnId: 244,  abbr: 'BET', c1: '#0BB363', c2: '#FFFFFF', accent: '#FACC15', style: 'stripes' },
      'Sevilla':            { espnId: 243,  abbr: 'SEV', c1: '#FFFFFF', c2: '#D4001F', accent: '#F59E0B', style: 'split' },
      'Girona':             { espnId: 9812, abbr: 'GIR', c1: '#CD2534', c2: '#FFFFFF', accent: '#FACC15', style: 'stripes' },
      'Valencia':           { espnId: 94,   abbr: 'VAL', c1: '#FFFFFF', c2: '#111827', accent: '#F97316', style: 'split' },
      'Real Sociedad':      { espnId: 89,   abbr: 'RSO', c1: '#0067B1', c2: '#FFFFFF', accent: '#FACC15', style: 'stripes' },
      'Osasuna':            { espnId: 97,   abbr: 'OSA', c1: '#D91A21', c2: '#0A346F', accent: '#FACC15', style: 'split' },
      'Benfica':            { espnId: 1929, abbr: 'SLB', c1: '#E83030', c2: '#FFFFFF', accent: '#FACC15', style: 'sash' },
      'Atalanta':           { espnId: 105,  abbr: 'ATA', c1: '#1E71B8', c2: '#111827', accent: '#93C5FD', style: 'stripes' },
      'Borussia Dortmund':  { espnId: 124,  abbr: 'BVB', c1: '#FDE100', c2: '#111111', accent: '#111111', style: 'solid' },
      'Bayern Munich':      { espnId: 132,  abbr: 'BAY', c1: '#DC052D', c2: '#0066B2', accent: '#FFFFFF', style: 'sash' },
      'PSG':                { espnId: 160,  abbr: 'PSG', c1: '#004170', c2: '#DA291C', accent: '#FFFFFF', style: 'center' },
      'Inter':              { espnId: 110,  abbr: 'INT', c1: '#010E80', c2: '#111827', accent: '#D4AF37', style: 'stripes' },
      'Arsenal':            { espnId: 359,  abbr: 'ARS', c1: '#EF0107', c2: '#063672', accent: '#D4AF37', style: 'solid' }
    };

    const fallbackCache = new Map();

    function getClubInfo(name) {
      if (CLUBS[name]) return CLUBS[name];
      const low = (name || '').toLowerCase();
      for (const [key, val] of Object.entries(CLUBS)) {
        if (low.includes(key.toLowerCase()) || key.toLowerCase().includes(low)) return val;
      }
      const abbr = (name || 'CLB').replace(/[^A-Za-z]/g, '').slice(0, 3).toUpperCase() || 'CLB';
      return { espnId: null, abbr, c1: '#1E3A8A', c2: '#334155', accent: '#94A3B8', style: 'solid' };
    }

    function createHeraldicDataUri(teamName) {
      if (fallbackCache.has(teamName)) return fallbackCache.get(teamName);
      const m = getClubInfo(teamName);
      let svg = '';

      if (m.style === 'barca') {
        svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 68">
          <defs><clipPath id="c"><path d="M7 9C7 9 19 4 32 4C45 4 57 9 57 9L57 25C57 44 45 58 32 64C19 58 7 44 7 25Z"/></clipPath></defs>
          <g clip-path="url(#c)">
            <rect x="7" y="4" width="25" height="24" fill="#FFF"/>
            <rect x="16.5" y="4" width="6" height="24" fill="#DC2626"/>
            <rect x="7" y="13" width="25" height="6" fill="#DC2626"/>
            <rect x="32" y="4" width="25" height="24" fill="#EDBB00"/>
            <rect x="36" y="4" width="3.5" height="24" fill="#DC2626"/>
            <rect x="43" y="4" width="3.5" height="24" fill="#DC2626"/>
            <rect x="50" y="4" width="3.5" height="24" fill="#DC2626"/>
            <rect x="7" y="28" width="50" height="9" fill="#EDBB00"/>
            <rect x="7" y="37" width="50" height="28" fill="#004D98"/>
            <rect x="14" y="37" width="7" height="28" fill="#A50044"/>
            <rect x="28.5" y="37" width="7" height="28" fill="#A50044"/>
            <rect x="43" y="37" width="7" height="28" fill="#A50044"/>
            <circle cx="32" cy="50" r="6" fill="#FDE68A" stroke="#1E293B" stroke-width="1.2"/>
          </g>
          <path d="M7 9C7 9 19 4 32 4C45 4 57 9 57 9L57 25C57 44 45 58 32 64C19 58 7 44 7 25Z" fill="none" stroke="#EDBB00" stroke-width="2.6"/>
          <text x="32" y="34.8" text-anchor="middle" font-family="Inter,sans-serif" font-weight="900" font-size="7.5" fill="#0F172A">FCB</text>
        </svg>`;
      } else {
        let bg = `<rect x="6" y="4" width="52" height="60" fill="${m.c1}"/>`;
        if (m.style === 'stripes') {
          bg = `<rect x="6" y="4" width="52" height="60" fill="${m.c2}"/>
                <rect x="11" y="4" width="8.5" height="60" fill="${m.c1}"/>
                <rect x="27.5" y="4" width="9" height="60" fill="${m.c1}"/>
                <rect x="44.5" y="4" width="8.5" height="60" fill="${m.c1}"/>`;
        } else if (m.style === 'split') {
          bg = `<rect x="6" y="4" width="26" height="60" fill="${m.c1}"/>
                <rect x="32" y="4" width="26" height="60" fill="${m.c2}"/>`;
        } else if (m.style === 'sash') {
          bg = `<rect x="6" y="4" width="52" height="60" fill="${m.c1}"/>
                <polygon points="6,48 50,4 58,4 58,14 14,64 6,64" fill="${m.c2}"/>`;
        } else if (m.style === 'center') {
          bg = `<rect x="6" y="4" width="52" height="60" fill="${m.c1}"/>
                <rect x="24" y="4" width="16" height="60" fill="${m.c2}"/>`;
        }

        svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 68">
          <defs><clipPath id="c"><path d="M8 10C8 10 20 5 32 5C44 5 56 10 56 10L56 26C56 44 44 58 32 63C20 58 8 44 8 26Z"/></clipPath></defs>
          <g clip-path="url(#c)">
            ${bg}
            <rect x="8" y="25" width="48" height="16" fill="rgba(15,23,42,0.78)"/>
          </g>
          <path d="M8 10C8 10 20 5 32 5C44 5 56 10 56 10L56 26C56 44 44 58 32 63C20 58 8 44 8 26Z" fill="none" stroke="${m.accent}" stroke-width="2.6"/>
          <text x="32" y="36.5" text-anchor="middle" font-family="Inter,sans-serif" font-weight="800" font-size="11.5" fill="#FFF">${m.abbr}</text>
        </svg>`;
      }

      const uri = 'data:image/svg+xml;charset=UTF-8,' + encodeURIComponent(svg);
      fallbackCache.set(teamName, uri);
      return uri;
    }

    window.__onLogoError = function(img) {
      if (img.dataset.fallbackApplied) return;
      img.dataset.fallbackApplied = '1';
      img.src = createHeraldicDataUri(img.dataset.team || 'Club');
    };

    function renderCrestImg(teamName, px = 24, customUrl = null) {
      const info = getClubInfo(teamName);
      const src = customUrl || (info.espnId
        ? `https://a.espncdn.com/i/teamlogos/soccer/500/${info.espnId}.png`
        : createHeraldicDataUri(teamName));
      const safe = (teamName || 'Club').replace(/"/g, '&quot;');
      return `<img src="${src}" alt="${safe}" width="${px}" height="${px}" style="width:${px}px;height:${px}px;" data-team="${safe}" onerror="window.__onLogoError(this)" referrerpolicy="no-referrer" loading="lazy" class="object-contain shrink-0 select-none" />`;
    }

    function getCompDotColor(comp) {
      if (comp === 'Champions') return 'bg-indigo-400';
      if (comp === 'Copa del Rey') return 'bg-[#EDBB00]';
      return 'bg-sky-400';
    }

    // -------------------------------------------------------------------------
    // 3. DATOS VERIFICADOS (15 DIC 2026 • HORARIO PERÚ 12 HORAS)
    // -------------------------------------------------------------------------
    const VERIFIED_UPCOMING = [
      { id: 'u1', isoDate: '2026-12-15T15:00:00-05:00', competition: 'Copa del Rey', home: 'Real Zaragoza', away: 'FC Barcelona', venue: 'Estadio La Romareda', isToday: true },
      { id: 'u2', isoDate: '2026-12-21T10:15:00-05:00', competition: 'LaLiga',       home: 'FC Barcelona',  away: 'Atlético de Madrid', venue: 'Spotify Camp Nou' },
      { id: 'u3', isoDate: '2027-01-04T14:00:00-05:00', competition: 'LaLiga',       home: 'Villarreal',    away: 'FC Barcelona', venue: 'Estadio de la Cerámica' },
      { id: 'u4', isoDate: '2027-01-21T15:00:00-05:00', competition: 'Champions',    home: 'Benfica',       away: 'FC Barcelona', venue: 'Estádio da Luz' },
      { id: 'u5', isoDate: '2027-01-25T15:00:00-05:00', competition: 'LaLiga',       home: 'FC Barcelona',  away: 'Valencia', venue: 'Spotify Camp Nou' },
      { id: 'u6', isoDate: '2027-01-29T15:00:00-05:00', competition: 'Champions',    home: 'FC Barcelona',  away: 'Atalanta', venue: 'Spotify Camp Nou' }
    ];

    const VERIFIED_RESULTS = [
      { id: 'r1', isoDate: '2026-12-12T15:00:00-05:00', competition: 'LaLiga',    home: 'FC Barcelona',      away: 'Espanyol',      homeScore: 2, awayScore: 0, outcome: 'V' },
      { id: 'r2', isoDate: '2026-12-09T15:00:00-05:00', competition: 'Champions', home: 'Borussia Dortmund', away: 'FC Barcelona',  homeScore: 2, awayScore: 3, outcome: 'V' },
      { id: 'r3', isoDate: '2026-12-06T10:15:00-05:00', competition: 'LaLiga',    home: 'Real Betis',        away: 'FC Barcelona',  homeScore: 2, awayScore: 2, outcome: 'E' },
      { id: 'r4', isoDate: '2026-11-29T15:00:00-05:00', competition: 'LaLiga',    home: 'FC Barcelona',      away: 'Real Sociedad', homeScore: 3, awayScore: 1, outcome: 'V' },
      { id: 'r5', isoDate: '2026-11-22T12:30:00-05:00', competition: 'LaLiga',    home: 'Athletic Club',     away: 'FC Barcelona',  homeScore: 1, awayScore: 2, outcome: 'V' },
      { id: 'r6', isoDate: '2026-11-11T15:00:00-05:00', competition: 'Champions', home: 'FC Barcelona',      away: 'Bayern Munich', homeScore: 4, awayScore: 1, outcome: 'V' }
    ];

    // -------------------------------------------------------------------------
    // 4. ESTADO GLOBAL
    // -------------------------------------------------------------------------
    const INTERVAL_OPTIONS = [
      { ms: 1000,  label: '1s' },
      { ms: 3000,  label: '3s' },
      { ms: 5000,  label: '5s' },
      { ms: 15000, label: '15s' },
      { ms: 30000, label: '30s' },
      { ms: 60000, label: '60s' },
      { ms: 0,     label: 'Off' }
    ];

    const state = {
      activeTab: 'upcoming',
      activeComp: 'Todas',
      isExpanded: false,
      upcoming: [...VERIFIED_UPCOMING],
      results: [...VERIFIED_RESULTS],
      liveMatch: null,
      // Motor de actualización 1s
      intervalMs: 1000,
      pollTimer: null,
      isFetching: false,
      rateLimited: false,
      connectionMode: 'checking', // 'live' | 'fallback' | 'checking'
      // Demo Vivo
      demoActive: false,
      demoTimer: null,
      demoMinute: 14,
      demoHomeScore: 0,
      demoAwayScore: 0,
      demoEvents: []
    };

    const DEMO_EVENTS_SCRIPT = [
      { min: 19, team: 'FC Barcelona',  icon: '⚽', text: 'Lamine Yamal' },
      { min: 33, team: 'Real Zaragoza', icon: '🟨', text: 'Francho Serrano' },
      { min: 42, team: 'Real Zaragoza', icon: '⚽', text: 'Mario Soberón' },
      { min: 58, team: 'FC Barcelona',  icon: '⚽', text: 'Raphinha' },
      { min: 67, team: 'FC Barcelona',  icon: '⚽', text: 'R. Lewandowski' },
      { min: 78, team: 'FC Barcelona',  icon: '🟨', text: 'Pedri' }
    ];

    // -------------------------------------------------------------------------
    // 5. RENDERIZADO DEL HERO Y CUENTA REGRESIVA
    // -------------------------------------------------------------------------
    function updateClockAndCountdown() {
      const now = new Date();
      document.getElementById('header-clock').textContent = formatTime12h(now, false);

      if (state.demoActive || state.liveMatch) return;

      const heroMatch = state.upcoming[0] || VERIFIED_UPCOMING[0];
      const kickoff = new Date(heroMatch.isoDate);
      const diff = kickoff.getTime() - now.getTime();
      const subEl = document.getElementById('hero-center-sub');

      if (diff <= 0) {
        subEl.textContent = 'Por iniciar';
        return;
      }

      const h = Math.floor(diff / 3600000);
      const m = Math.floor((diff % 3600000) / 60000);
      const s = Math.floor((diff % 60000) / 1000);
      subEl.textContent = `${String(h).padStart(2, '0')}h ${String(m).padStart(2, '0')}m ${String(s).padStart(2, '0')}s`;
    }

    function renderHero() {
      const match = state.upcoming[0] || VERIFIED_UPCOMING[0];
      const kickoff12h = formatTime12h(match.isoDate, false);

      document.getElementById('hero-home-logo').innerHTML = renderCrestImg(match.home, 48);
      document.getElementById('hero-away-logo').innerHTML = renderCrestImg(match.away, 48);
      document.getElementById('hero-home-name').textContent = match.home;
      document.getElementById('hero-away-name').textContent = match.away;
      document.getElementById('hero-venue').textContent = `${match.venue} • Hoy, ${kickoff12h} PET`;

      document.getElementById('hero-comp-pill').innerHTML = `
        <span class="w-1.5 h-1.5 rounded-full ${getCompDotColor(match.competition)}"></span>
        <span>${match.competition}</span>
      `;

      const statusPill = document.getElementById('hero-status-pill');
      const centerMain = document.getElementById('hero-center-main');
      const centerSub = document.getElementById('hero-center-sub');
      const ticker = document.getElementById('hero-events-ticker');

      if (state.demoActive) {
        statusPill.className = 'inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-[11px] font-bold tracking-wide bg-rose-500/20 text-rose-300 border border-rose-500/35 tabular-nums';
        statusPill.innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-rose-400 animate-live-dot"></span><span>EN VIVO • ${state.demoMinute}'</span>`;
        centerMain.textContent = `${state.demoHomeScore} - ${state.demoAwayScore}`;
        centerSub.className = 'mt-2 px-2 py-0.5 rounded-md bg-rose-500/15 border border-rose-500/30 text-[11px] font-bold text-rose-300 tabular-nums';
        centerSub.textContent = `${state.demoMinute}'`;

        ticker.classList.remove('hidden');
        if (state.demoEvents.length === 0) {
          ticker.innerHTML = `<p class="text-[11px] text-slate-400 text-center py-1">Partido en juego • Sin incidencias aún</p>`;
        } else {
          ticker.innerHTML = state.demoEvents.slice().reverse().map(ev => `
            <div class="flex items-center justify-between gap-2 px-2.5 py-1 rounded-lg bg-black/25 text-[11px]">
              <div class="flex items-center gap-1.5 min-w-0">
                ${renderCrestImg(ev.team, 14)}
                <span>${ev.icon}</span>
                <span class="text-slate-200 font-medium truncate">${ev.text}</span>
              </div>
              <span class="text-[#EDBB00] font-bold tabular-nums shrink-0">${ev.min}'</span>
            </div>
          `).join('');
        }
      } else if (state.liveMatch) {
        statusPill.className = 'inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-[11px] font-bold tracking-wide bg-rose-500/20 text-rose-300 border border-rose-500/35 tabular-nums';
        statusPill.innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-rose-400 animate-live-dot"></span><span>EN VIVO • ${state.liveMatch.clock}</span>`;
        centerMain.textContent = `${state.liveMatch.homeScore} - ${state.liveMatch.awayScore}`;
        centerSub.className = 'mt-2 px-2 py-0.5 rounded-md bg-rose-500/15 border border-rose-500/30 text-[11px] font-bold text-rose-300 tabular-nums';
        centerSub.textContent = state.liveMatch.clock;
        ticker.classList.add('hidden');
      } else {
        statusPill.className = 'inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-[11px] font-bold tracking-wide bg-[#EDBB00]/15 text-[#EDBB00] border border-[#EDBB00]/25 tabular-nums';
        statusPill.textContent = `HOY • ${kickoff12h}`;
        centerMain.textContent = 'VS';
        centerSub.className = 'mt-2 px-2 py-0.5 rounded-md bg-black/30 border border-white/[0.06] text-[11px] font-bold text-[#EDBB00] tabular-nums whitespace-nowrap';
        ticker.classList.add('hidden');
        updateClockAndCountdown();
      }
    }

    // -------------------------------------------------------------------------
    // 6. SIMULADOR "DEMO VIVO"
    // -------------------------------------------------------------------------
    function toggleDemo() {
      const btn = document.getElementById('btn-demo');
      const label = document.getElementById('demo-label');

      if (state.demoActive) {
        state.demoActive = false;
        clearInterval(state.demoTimer);
        state.demoTimer = null;
        label.textContent = 'Demo Vivo';
        btn.className = 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-[#A50044]/25 hover:bg-[#A50044]/40 border border-[#A50044]/45 text-[11px] font-semibold text-rose-200 transition active:scale-95';
        renderHero();
        return;
      }

      state.demoActive = true;
      state.demoMinute = 14;
      state.demoHomeScore = 0;
      state.demoAwayScore = 0;
      state.demoEvents = [];
      label.textContent = 'Salir Demo';
      btn.className = 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-rose-600 hover:bg-rose-500 border border-rose-400/50 text-[11px] font-semibold text-white transition active:scale-95';
      renderHero();

      state.demoTimer = setInterval(() => {
        state.demoMinute += 1;
        const ev = DEMO_EVENTS_SCRIPT.find(e => e.min === state.demoMinute);
        if (ev) {
          state.demoEvents.push(ev);
          if (ev.icon === '⚽') {
            if (ev.team === 'FC Barcelona') state.demoAwayScore += 1;
            else state.demoHomeScore += 1;
          }
        }
        if (state.demoMinute >= 90) {
          clearInterval(state.demoTimer);
          state.demoTimer = null;
        }
        renderHero();
      }, 1500);
    }

    // -------------------------------------------------------------------------
    // 7. MOTOR DE ACTUALIZACIÓN ULTRARRÁPIDA (1s POR DEFECTO + ANTI-SOLAPAMIENTO)
    // -------------------------------------------------------------------------
    function updateAutoPillUI() {
      const dot = document.getElementById('auto-dot');
      const label = document.getElementById('auto-label');
      const opt = INTERVAL_OPTIONS.find(o => o.ms === state.intervalMs) || INTERVAL_OPTIONS[0];

      label.textContent = opt.ms === 0 ? 'Auto Off' : `Auto ${opt.label}`;

      if (opt.ms === 0) {
        dot.className = 'w-1.5 h-1.5 rounded-full bg-slate-500';
      } else if (state.rateLimited) {
        dot.className = 'w-1.5 h-1.5 rounded-full bg-amber-400 animate-live-dot';
      } else {
        dot.className = 'w-1.5 h-1.5 rounded-full bg-emerald-400 animate-live-dot';
      }

      renderModalSpeedButtons();
    }

    function setPollingInterval(ms, fromRateLimit = false) {
      state.intervalMs = ms;
      state.rateLimited = fromRateLimit;
      clearInterval(state.pollTimer);
      state.pollTimer = null;

      if (ms > 0) {
        state.pollTimer = setInterval(() => pollESPN(false), ms);
      }
      updateAutoPillUI();
    }

    function cyclePollingInterval() {
      const idx = INTERVAL_OPTIONS.findIndex(o => o.ms === state.intervalMs);
      const next = INTERVAL_OPTIONS[(idx + 1) % INTERVAL_OPTIONS.length];
      setPollingInterval(next.ms, false);
    }

    function updateModalConnectionUI() {
      const dot = document.getElementById('modal-status-dot');
      const text = document.getElementById('modal-status-text');
      const badge = document.getElementById('modal-status-badge');

      if (state.connectionMode === 'live') {
        dot.className = 'w-1.5 h-1.5 rounded-full bg-emerald-400 animate-live-dot';
        badge.className = 'inline-flex items-center gap-1.5 font-semibold text-emerald-400';
        text.textContent = state.rateLimited ? 'ESPN (Límite 15s)' : 'Conectado a ESPN';
      } else if (state.connectionMode === 'fallback') {
        dot.className = 'w-1.5 h-1.5 rounded-full bg-amber-400';
        badge.className = 'inline-flex items-center gap-1.5 font-semibold text-amber-300';
        text.textContent = 'Modo respaldo local';
      } else {
        dot.className = 'w-1.5 h-1.5 rounded-full bg-sky-400 animate-pulse';
        badge.className = 'inline-flex items-center gap-1.5 font-semibold text-sky-300';
        text.textContent = 'Verificando ESPN...';
      }
    }

    async function fetchESPN(url, timeoutMs = 3500) {
      const controller = new AbortController();
      const t = setTimeout(() => controller.abort(), timeoutMs);
      try {
        const sep = url.includes('?') ? '&' : '?';
        const res = await fetch(`${url}${sep}_t=${Date.now()}`, {
          signal: controller.signal,
          cache: 'no-store'
        });
        clearTimeout(t);
        if (res.status === 429) {
          const e = new Error('429');
          e.status = 429;
          throw e;
        }
        if (!res.ok) throw new Error('HTTP ' + res.status);
        return await res.json();
      } catch (err) {
        clearTimeout(t);
        throw err;
      }
    }

    async function pollESPN(manual = false) {
      if (state.isFetching) return;
      state.isFetching = true;

      const icon = document.getElementById('refresh-icon');
      if (manual) icon.classList.add('animate-spin');

      const endpoints = [
        'https://site.api.espn.com/apis/site/v2/sports/soccer/esp.copa_del_rey/scoreboard',
        'https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/scoreboard',
        'https://site.api.espn.com/apis/site/v2/sports/soccer/uefa.champions/scoreboard'
      ];

      try {
        const results = await Promise.allSettled(endpoints.map(u => fetchESPN(u)));
        let anyOk = false;
        let hit429 = false;
        let liveFound = null;

        for (const r of results) {
          if (r.status === 'rejected' && r.reason?.status === 429) {
            hit429 = true;
            continue;
          }
          if (r.status !== 'fulfilled' || !r.value?.events) continue;
          anyOk = true;

          for (const ev of r.value.events) {
            const comp = ev.competitions?.[0];
            if (!comp?.competitors) continue;
            const hasBarca = comp.competitors.some(c =>
              String(c.team?.id) === '83' ||
              (c.team?.displayName || '').toLowerCase().includes('barcelona')
            );
            if (hasBarca && ev.status?.type?.state === 'in') {
              const homeC = comp.competitors.find(c => c.homeAway === 'home');
              const awayC = comp.competitors.find(c => c.homeAway === 'away');
              liveFound = {
                homeScore: homeC?.score ?? '0',
                awayScore: awayC?.score ?? '0',
                clock: ev.status.displayClock || 'En juego'
              };
            }
          }
        }

        if (hit429) {
          state.connectionMode = 'live';
          if (state.intervalMs > 0 && state.intervalMs < 15000) {
            setPollingInterval(15000, true);
          } else {
            state.rateLimited = true;
            updateAutoPillUI();
          }
        } else if (anyOk) {
          state.connectionMode = 'live';
          const changed = JSON.stringify(state.liveMatch) !== JSON.stringify(liveFound);
          state.liveMatch = liveFound;
          if (changed) renderHero();
        } else {
          state.connectionMode = 'fallback';
        }
      } catch {
        state.connectionMode = 'fallback';
      } finally {
        state.isFetching = false;
        document.getElementById('last-sync-time').textContent = formatTime12h(new Date(), true);
        updateModalConnectionUI();
        if (manual) {
          setTimeout(() => icon.classList.remove('animate-spin'), 350);
        }
      }
    }

    // -------------------------------------------------------------------------
    // 8. RENDERIZADO DE PESTAÑAS (PRÓXIMOS, RESULTADOS, RACHA Y STATS)
    // -------------------------------------------------------------------------
    function filterComp(list) {
      return state.activeComp === 'Todas'
        ? list
        : list.filter(m => m.competition === state.activeComp);
    }

    function renderTabContent() {
      const container = document.getElementById('tab-content');

      // --- PRÓXIMOS ---
      if (state.activeTab === 'upcoming') {
        const items = filterComp(state.upcoming);
        if (!items.length) {
          container.innerHTML = `<div class="py-10 text-center text-[12px] text-slate-500">Sin partidos próximos en ${state.activeComp}.</div>`;
          return;
        }

        container.innerHTML = `<div class="space-y-2">
          ${items.map(m => {
            const time12 = formatTime12h(m.isoDate, false);
            const dateStr = m.isToday ? 'Hoy 15 Dic' : formatShortDateES(m.isoDate);
            return `
              <article class="rounded-xl bg-[#141D2E] hover:bg-[#19243A] border border-white/[0.05] px-3 py-2.5 transition">
                <div class="flex items-center justify-between gap-2 mb-2 text-[10px]">
                  <span class="inline-flex items-center gap-1.5 font-semibold text-slate-300">
                    <span class="w-1.5 h-1.5 rounded-full ${getCompDotColor(m.competition)}"></span>
                    <span>${m.competition}</span>
                  </span>
                  <span class="text-slate-400 tabular-nums">${dateStr} • <strong class="text-slate-200">${time12}</strong></span>
                </div>
                <div class="grid grid-cols-[1fr_auto_1fr] items-center gap-2">
                  <div class="flex items-center gap-2 min-w-0">
                    ${renderCrestImg(m.home, 24)}
                    <span class="text-[12px] truncate ${m.home === 'FC Barcelona' ? 'font-bold text-white' : 'font-medium text-slate-300'}">${m.home}</span>
                  </div>
                  <span class="px-2 py-0.5 rounded-md bg-black/30 text-[10px] font-bold text-slate-400">VS</span>
                  <div class="flex items-center justify-end gap-2 min-w-0">
                    <span class="text-[12px] truncate text-right ${m.away === 'FC Barcelona' ? 'font-bold text-white' : 'font-medium text-slate-300'}">${m.away}</span>
                    ${renderCrestImg(m.away, 24)}
                  </div>
                </div>
              </article>
            `;
          }).join('')}
        </div>`;
        return;
      }

      // --- RESULTADOS ---
      if (state.activeTab === 'results') {
        const items = filterComp(state.results);
        if (!items.length) {
          container.innerHTML = `<div class="py-10 text-center text-[12px] text-slate-500">Sin resultados en ${state.activeComp}.</div>`;
          return;
        }

        container.innerHTML = `<div class="space-y-2">
          ${items.map(m => {
            const time12 = formatTime12h(m.isoDate, false);
            const dateStr = formatShortDateES(m.isoDate);
            const badgeCls = m.outcome === 'V'
              ? 'bg-emerald-500/20 text-emerald-300 border-emerald-500/30'
              : m.outcome === 'E'
                ? 'bg-amber-500/20 text-amber-300 border-amber-500/30'
                : 'bg-rose-500/20 text-rose-300 border-rose-500/30';

            return `
              <article class="rounded-xl bg-[#141D2E] hover:bg-[#19243A] border border-white/[0.05] px-3 py-2.5 transition">
                <div class="flex items-center justify-between gap-2 mb-2 text-[10px]">
                  <span class="inline-flex items-center gap-1.5 font-semibold text-slate-300">
                    <span class="w-1.5 h-1.5 rounded-full ${getCompDotColor(m.competition)}"></span>
                    <span>${m.competition}</span>
                  </span>
                  <div class="flex items-center gap-1.5">
                    <span class="text-slate-400 tabular-nums">${dateStr} • ${time12}</span>
                    <span class="w-4 h-4 rounded border text-[9px] font-extrabold flex items-center justify-center ${badgeCls}">${m.outcome}</span>
                  </div>
                </div>
                <div class="grid grid-cols-[1fr_auto_1fr] items-center gap-2">
                  <div class="flex items-center gap-2 min-w-0">
                    ${renderCrestImg(m.home, 24)}
                    <span class="text-[12px] truncate ${m.home === 'FC Barcelona' ? 'font-bold text-white' : 'font-medium text-slate-300'}">${m.home}</span>
                  </div>
                  <span class="px-2.5 py-0.5 rounded-md bg-black/35 border border-white/[0.06] text-[12px] font-extrabold text-white tabular-nums">
                    ${m.homeScore} - ${m.awayScore}
                  </span>
                  <div class="flex items-center justify-end gap-2 min-w-0">
                    <span class="text-[12px] truncate text-right ${m.away === 'FC Barcelona' ? 'font-bold text-white' : 'font-medium text-slate-300'}">${m.away}</span>
                    ${renderCrestImg(m.away, 24)}
                  </div>
                </div>
              </article>
            `;
          }).join('')}
        </div>`;
        return;
      }

      // --- RACHA Y STATS ---
      const items = filterComp(state.results);
      const played = items.length;
      const wins = items.filter(m => m.outcome === 'V').length;
      let gf = 0, ga = 0;
      items.forEach(m => {
        if (m.home === 'FC Barcelona') { gf += m.homeScore; ga += m.awayScore; }
        else { gf += m.awayScore; ga += m.homeScore; }
      });
      const avgGf = played ? (gf / played).toFixed(2) : '0.00';
      const lastFive = items.slice(0, 5);

      container.innerHTML = `
        <div class="space-y-3">
          <!-- KPI 2x2 -->
          <div class="grid grid-cols-2 gap-2">
            <div class="rounded-xl bg-[#141D2E] border border-white/[0.05] p-3">
              <p class="text-[11px] text-slate-400">Victorias</p>
              <p class="text-[20px] font-black text-emerald-400 tabular-nums mt-0.5">${wins}<span class="text-[12px] font-semibold text-slate-500"> / ${played}</span></p>
            </div>
            <div class="rounded-xl bg-[#141D2E] border border-white/[0.05] p-3">
              <p class="text-[11px] text-slate-400">Goles a favor</p>
              <p class="text-[20px] font-black text-white tabular-nums mt-0.5">${gf}</p>
            </div>
            <div class="rounded-xl bg-[#141D2E] border border-white/[0.05] p-3">
              <p class="text-[11px] text-slate-400">En contra</p>
              <p class="text-[20px] font-black text-slate-300 tabular-nums mt-0.5">${ga}</p>
            </div>
            <div class="rounded-xl bg-[#141D2E] border border-white/[0.05] p-3">
              <p class="text-[11px] text-slate-400">Prom. Goles/P</p>
              <p class="text-[20px] font-black text-[#EDBB00] tabular-nums mt-0.5">${avgGf}</p>
            </div>
          </div>

          <!-- Últimos 5 partidos -->
          <div class="rounded-xl bg-[#141D2E] border border-white/[0.05] p-3">
            <p class="text-[11px] font-semibold text-slate-300 mb-2.5">Últimos ${lastFive.length} partidos</p>
            ${lastFive.length === 0
              ? '<p class="text-[11px] text-slate-500">Sin partidos en esta competición.</p>'
              : `<div class="grid grid-cols-5 gap-1.5">
                  ${lastFive.map(m => {
                    const rival = m.home === 'FC Barcelona' ? m.away : m.home;
                    const badgeCls = m.outcome === 'V'
                      ? 'bg-emerald-500/20 text-emerald-300 border-emerald-500/30'
                      : m.outcome === 'E'
                        ? 'bg-amber-500/20 text-amber-300 border-amber-500/30'
                        : 'bg-rose-500/20 text-rose-300 border-rose-500/30';
                    return `
                      <div class="flex flex-col items-center gap-1.5 py-2 px-1 rounded-lg bg-black/25 border border-white/[0.04]">
                        <span class="w-5 h-4 rounded border text-[9px] font-extrabold flex items-center justify-center ${badgeCls}">${m.outcome}</span>
                        ${renderCrestImg(rival, 22)}
                        <span class="text-[10px] font-bold text-slate-200 tabular-nums">${m.homeScore}-${m.awayScore}</span>
                      </div>
                    `;
                  }).join('')}
                </div>`
            }
          </div>
        </div>
      `;
    }

    // -------------------------------------------------------------------------
    // 9. MODAL DE CONFIGURACIÓN Y EVENTOS
    // -------------------------------------------------------------------------
    function renderModalSpeedButtons() {
      const grid = document.getElementById('modal-speed-grid');
      if (!grid) return;
      grid.innerHTML = INTERVAL_OPTIONS.map(opt => {
        const active = opt.ms === state.intervalMs;
        return `
          <button
            type="button"
            data-speed="${opt.ms}"
            class="speed-btn py-1.5 rounded-lg text-[11px] font-semibold border transition ${
              active
                ? 'bg-[#004D98] text-white border-[#004D98]'
                : 'bg-white/[0.04] text-slate-300 border-white/[0.07] hover:bg-white/[0.09]'
            }"
          >
            ${opt.label}
          </button>
        `;
      }).join('');

      grid.querySelectorAll('.speed-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          setPollingInterval(parseInt(btn.dataset.speed, 10), false);
        });
      });
    }

    function initEvents() {
      // Pestañas
      document.querySelectorAll('.tab-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.activeTab = btn.dataset.tab;
          document.querySelectorAll('.tab-btn').forEach(b => {
            const active = b.dataset.tab === state.activeTab;
            b.setAttribute('aria-selected', String(active));
            b.className = active
              ? 'tab-btn py-1.5 px-2 rounded-lg text-[12px] font-semibold transition text-white bg-[#004D98] shadow-sm'
              : 'tab-btn py-1.5 px-2 rounded-lg text-[12px] font-semibold transition text-slate-400 hover:text-white';
          });
          renderTabContent();
        });
      });

      // Filtros de competición
      document.querySelectorAll('.comp-pill').forEach(pill => {
        pill.addEventListener('click', () => {
          state.activeComp = pill.dataset.comp;
          document.querySelectorAll('.comp-pill').forEach(p => {
            const active = p.dataset.comp === state.activeComp;
            p.className = active
              ? 'comp-pill shrink-0 px-3 py-1 rounded-full text-[11px] font-semibold transition bg-[#EDBB00] text-slate-950'
              : 'comp-pill shrink-0 px-3 py-1 rounded-full text-[11px] font-semibold transition bg-white/[0.05] text-slate-300 hover:bg-white/[0.1] border border-white/[0.06]';
          });
          renderTabContent();
        });
      });

      // Alternar vista compacta (460px) / ancha (860px en 2 columnas)
      document.getElementById('btn-expand').addEventListener('click', () => {
        state.isExpanded = !state.isExpanded;
        const shell = document.getElementById('widget-shell');
        const body = document.getElementById('widget-body');

        shell.classList.toggle('max-w-[460px]', !state.isExpanded);
        shell.classList.toggle('max-w-[860px]', state.isExpanded);

        if (state.isExpanded) {
          body.className = 'p-4 grid grid-cols-1 md:grid-cols-2 gap-4 items-start';
        } else {
          body.className = 'p-4 space-y-4';
        }
      });

      // Controles del Hero
      document.getElementById('btn-auto-cycle').addEventListener('click', cyclePollingInterval);
      document.getElementById('btn-refresh').addEventListener('click', () => pollESPN(true));
      document.getElementById('btn-demo').addEventListener('click', toggleDemo);

      // Modal de configuración
      const modal = document.getElementById('settings-modal');
      const inputKey = document.getElementById('input-api-key');
      inputKey.value = localStorage.getItem('fcb_api_key') || '';

      document.getElementById('btn-settings').addEventListener('click', () => {
        renderModalSpeedButtons();
        updateModalConnectionUI();
        modal.classList.remove('hidden');
      });
      document.getElementById('btn-close-settings').addEventListener('click', () => modal.classList.add('hidden'));
      modal.addEventListener('click', e => { if (e.target === modal) modal.classList.add('hidden'); });

      document.getElementById('btn-save-key').addEventListener('click', () => {
        localStorage.setItem('fcb_api_key', inputKey.value.trim());
        modal.classList.add('hidden');
        pollESPN(true);
      });
    }

    // -------------------------------------------------------------------------
    // 10. INICIALIZACIÓN
    // -------------------------------------------------------------------------
    window.addEventListener('DOMContentLoaded', () => {
      document.getElementById('header-fcb-crest').innerHTML = renderCrestImg('FC Barcelona', 32);
      initEvents();
      renderHero();
      renderTabContent();
      updateClockAndCountdown();
      setPollingInterval(1000, false);
      pollESPN(false);

      setInterval(updateClockAndCountdown, 1000);
    });
  </script>
</body>
</html>
```
