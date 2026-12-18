<!DOCTYPE html>
<html lang="es" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ROAD TO D1 — THE JOURNEY</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Barlow Condensed (Sports/2K style) & Inter (Clean UI) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,500;0,600;0,700;0,800;1,700&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            display: ['"Barlow Condensed"', 'sans-serif'],
            sans: ['"Inter"', 'sans-serif'],
          },
          colors: {
            obsidian: '#090a0c',
            graphite: '#12141a',
            slatecard: '#1a1d26',
            borderdark: '#262b38',
            hoop: '#f97316',
            hoopbright: '#ff6b00',
            realemerald: '#10b981',
          },
          boxShadow: {
            'hoop-glow': '0 0 20px rgba(249, 115, 22, 0.25)',
            'real-glow': '0 0 20px rgba(16, 185, 129, 0.22)',
          }
        }
      }
    };
  </script>
  <style>
    :root {
      color-scheme: dark;
    }
    html, body {
      background-color: #090a0c;
      color: #f5f7fa;
      font-family: 'Inter', sans-serif;
      overflow-x: hidden;
    }
    /* Custom Scrollbar */
    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: #090a0c; }
    ::-webkit-scrollbar-thumb { background: #262b38; border-radius: 999px; }
    ::-webkit-scrollbar-thumb:hover { background: #3b4254; }

    /* Subtle grid background texture */
    .bg-court-grid {
      background-image:
        linear-gradient(to right, rgba(255,255,255,0.02) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(255,255,255,0.02) 1px, transparent 1px);
      background-size: 32px 32px;
    }
    .font-display {
      font-family: 'Barlow Condensed', sans-serif;
      letter-spacing: 0.02em;
    }
    .card-surface {
      background: linear-gradient(145deg, #151821 0%, #101218 100%);
      border: 1px solid #262b38;
      border-radius: 14px;
    }
    .card-surface:hover {
      border-color: #343b4d;
    }
    .nav-btn-active-real {
      background: linear-gradient(90deg, rgba(16,185,129,0.16) 0%, rgba(16,185,129,0.02) 100%);
      border-left: 3px solid #10b981;
      color: #f5f7fa;
    }
    .nav-btn-active-sim {
      background: linear-gradient(90deg, rgba(249,115,22,0.18) 0%, rgba(249,115,22,0.02) 100%);
      border-left: 3px solid #f97316;
      color: #f5f7fa;
    }
    /* Toast Animation */
    @keyframes slideInToast {
      from { transform: translateY(20px); opacity: 0; }
      to { transform: translateY(0); opacity: 1; }
    }
    .toast-anim {
      animation: slideInToast 0.25s ease-out forwards;
    }
    .view-fade {
      animation: viewFade 0.22s ease-out;
    }
    @keyframes viewFade {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    /* 2K Player Card Shine */
    .card-2k {
      background: radial-gradient(circle at 20% 0%, rgba(249,115,22,0.18) 0%, rgba(18,20,26,0.98) 55%, #0c0e13 100%);
      border: 1px solid #303748;
      position: relative;
      overflow: hidden;
    }
    .card-2k-real {
      background: radial-gradient(circle at 20% 0%, rgba(16,185,129,0.14) 0%, rgba(18,20,26,0.98) 55%, #0c0e13 100%);
      border: 1px solid #2b3838;
      position: relative;
      overflow: hidden;
    }
    input, select, textarea {
      background-color: #0d0f14;
      border: 1px solid #262b38;
      color: #f5f7fa;
      border-radius: 10px;
      outline: none;
      transition: border-color 0.15s ease, box-shadow 0.15s ease;
    }
    input:focus, select:focus, textarea:focus {
      border-color: #f97316;
      box-shadow: 0 0 0 2px rgba(249, 115, 22, 0.18);
    }
    /* Hide scrollbar on horizontal mobile nav */
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
</head>
<body class="bg-obsidian bg-court-grid text-[#f5f7fa] min-h-screen flex flex-col lg:flex-row">

  <!-- ==========================================
       DESKTOP LEFT SIDEBAR
  =========================================== -->
  <aside class="hidden lg:flex lg:flex-col lg:w-64 xl:w-72 bg-[#0d0f14] border-r border-borderdark min-h-screen sticky top-0 h-screen z-30 shrink-0">
    <!-- Brand -->
    <div class="p-5 border-b border-borderdark">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-hoop to-orange-700 flex items-center justify-center shadow-hoop-glow shrink-0">
          <!-- Basketball SVG Icon -->
          <svg class="w-6 h-6 text-white" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="12" cy="12" r="9"></circle>
            <path d="M3.6 9h16.8M3.6 15h16.8M12 3c2.5 2.5 3.5 5.5 3.5 9s-1 6.5-3.5 9M12 3c-2.5 2.5-3.5 5.5-3.5 9s1 6.5 3.5 9"></path>
          </svg>
        </div>
        <div>
          <h1 class="font-display font-extrabold text-2xl leading-none tracking-wide text-white">ROAD TO D1</h1>
          <p class="text-[11px] font-medium text-hoop tracking-[0.2em] uppercase mt-0.5">The Journey</p>
        </div>
      </div>
    </div>

    <!-- Navigation Links -->
    <nav id="desktop-nav" class="flex-1 overflow-y-auto py-4 px-3 space-y-1">
      <!-- Populated by JS -->
    </nav>

    <!-- Backup & Storage Footer -->
    <div class="p-4 border-t border-borderdark space-y-2">
      <p class="text-[10px] uppercase tracking-widest text-[#8b95a5] font-semibold px-1 mb-1">Guardado Local (JSON)</p>
      <div class="grid grid-cols-2 gap-2">
        <button onclick="exportData()" class="px-2.5 py-2 rounded-lg bg-slatecard hover:bg-[#232734] border border-borderdark text-xs font-medium text-gray-200 transition flex items-center justify-center gap-1.5">
          <svg class="w-3.5 h-3.5 text-hoop" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
          Exportar
        </button>
        <label class="cursor-pointer px-2.5 py-2 rounded-lg bg-slatecard hover:bg-[#232734] border border-borderdark text-xs font-medium text-gray-200 transition flex items-center justify-center gap-1.5">
          <svg class="w-3.5 h-3.5 text-realemerald" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="17 8 12 3 7 8"/><line x1="12" y1="3" x2="12" y2="15"/></svg>
          Importar
          <input type="file" accept=".json" class="hidden" onchange="importData(event)" />
        </label>
      </div>
      <button onclick="openResetModal()" class="w-full px-2.5 py-1.5 rounded-lg bg-transparent hover:bg-red-500/10 border border-transparent hover:border-red-500/30 text-[11px] font-medium text-[#8b95a5] hover:text-red-400 transition">
        Reiniciar datos
      </button>
    </div>
  </aside>

  <!-- ==========================================
       MAIN CONTENT SHELL
  =========================================== -->
  <div class="flex-1 flex flex-col min-w-0">

    <!-- Top Bar with Dual Mode Switcher -->
    <header class="sticky top-0 z-20 bg-[#090a0c]/90 backdrop-blur-md border-b border-borderdark px-4 sm:px-6 py-3">
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
        <!-- Mobile Brand + Current View Title -->
        <div class="flex items-center justify-between gap-3">
          <div class="flex items-center gap-2.5 lg:hidden">
            <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-hoop to-orange-700 flex items-center justify-center">
              <svg class="w-5 h-5 text-white" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><path d="M3.6 9h16.8M3.6 15h16.8M12 3c2.5 2.5 3.5 5.5 3.5 9s-1 6.5-3.5 9M12 3c-2.5 2.5-3.5 5.5-3.5 9s1 6.5 3.5 9"/></svg>
            </div>
            <span class="font-display font-extrabold text-xl tracking-wide">ROAD TO D1</span>
          </div>
          <div class="hidden sm:flex items-center gap-2">
            <span id="header-section-title" class="font-display font-bold text-xl tracking-wide uppercase text-white">HOME — MY JOURNEY</span>
          </div>
          <!-- Mobile Export quick button -->
          <button onclick="exportData()" class="lg:hidden px-2.5 py-1.5 rounded-lg bg-slatecard border border-borderdark text-xs text-gray-200">
            Backup
          </button>
        </div>

        <!-- DUAL MODE SWITCHER -->
        <div class="flex items-center gap-2 self-start sm:self-auto w-full sm:w-auto">
          <div class="flex items-center p-1 rounded-xl bg-[#12141a] border border-borderdark w-full sm:w-auto">
            <button id="btn-mode-real" onclick="switchMode('real')" class="flex-1 sm:flex-initial px-3 sm:px-4 py-1.5 rounded-lg text-xs font-bold tracking-wider uppercase transition flex items-center justify-center gap-2">
              <span class="w-2 h-2 rounded-full bg-realemerald"></span>
              REAL LIFE MODE
            </button>
            <button id="btn-mode-sim" onclick="switchMode('sim')" class="flex-1 sm:flex-initial px-3 sm:px-4 py-1.5 rounded-lg text-xs font-bold tracking-wider uppercase transition flex items-center justify-center gap-2">
              <span class="w-2 h-2 rounded-full bg-hoop"></span>
              CAREER SIM
            </button>
          </div>
        </div>
      </div>

      <!-- Active Mode Banner Pill -->
      <div id="mode-warning-bar" class="mt-2.5 px-3 py-1.5 rounded-lg text-xs flex items-center justify-between gap-2">
        <!-- Populated by JS -->
      </div>
    </header>

    <!-- Mobile Navigation (Horizontal Scroll) -->
    <nav id="mobile-nav" class="lg:hidden flex overflow-x-auto no-scrollbar gap-1.5 px-4 py-2.5 bg-[#0d0f14] border-b border-borderdark">
      <!-- Populated by JS -->
    </nav>

    <!-- Dynamic View Container -->
    <main id="app-content" class="flex-1 p-4 sm:p-6 lg:p-8 max-w-[1440px] w-full mx-auto view-fade">
      <!-- Views rendered dynamically by JS -->
    </main>

    <!-- Footer -->
    <footer class="px-6 py-4 border-t border-borderdark text-center sm:text-left flex flex-col sm:flex-row justify-between items-center gap-2 text-xs text-[#8b95a5]">
      <p>ROAD TO D1 — THE JOURNEY · Datos guardados localmente en tu navegador (GitHub Pages ready).</p>
      <p id="save-status" class="text-realemerald font-medium">● Guardado automático activo</p>
    </footer>
  </div>

  <!-- ==========================================
       MODAL: RESET CONFIRMATION
  =========================================== -->
  <div id="reset-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
    <div class="card-surface max-w-md w-full p-6 space-y-4">
      <h3 class="font-display font-bold text-2xl text-white">¿REINICIAR TODOS LOS DATOS?</h3>
      <p class="text-sm text-[#8b95a5]">
        Esta acción borrará tus registros locales tanto del <strong class="text-white">Real Life Mode</strong> como del <strong class="text-hoop">Career Simulation Mode</strong>. Recomendamos exportar un backup JSON antes de continuar.
      </p>
      <div class="flex items-center justify-end gap-3 pt-2">
        <button onclick="closeResetModal()" class="px-4 py-2 rounded-lg bg-slatecard border border-borderdark text-sm font-medium text-gray-200 hover:bg-[#232734]">Cancelar</button>
        <button onclick="confirmResetAll()" class="px-4 py-2 rounded-lg bg-red-600 hover:bg-red-700 text-sm font-semibold text-white">Sí, reiniciar todo</button>
      </div>
    </div>
  </div>

  <!-- ==========================================
       TOAST NOTIFICATION CONTAINER
  =========================================== -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-xs w-full pointer-events-none"></div>

  <!-- ==========================================
       APPLICATION LOGIC (JS)
  =========================================== -->
  <script>
    const STORAGE_KEY = 'road_to_d1_journey_v1';

    // Navigation definition
    const NAV_ITEMS = [
      { id: 'home', label: 'HOME', sub: 'My Journey', icon: 'home' },
      { id: 'player', label: 'MY PLAYER', sub: 'Ficha 2K', icon: 'user' },
      { id: 'development', label: 'DEVELOPMENT', sub: 'Entrenamientos', icon: 'activity' },
      { id: 'competition', label: 'COMPETITION', sub: 'Partidos', icon: 'trophy' },
      { id: 'recruiting', label: 'RECRUITING', sub: 'Pipeline NCAA', icon: 'target' },
      { id: 'simulator', label: 'CAREER SIM', sub: 'Decisiones', icon: 'gamepad' },
      { id: 'academics', label: 'ACADEMICS', sub: 'UAB Matemàtiques', icon: 'book' },
      { id: 'film', label: 'FILM STUDY', sub: 'Análisis táctico', icon: 'video' },
      { id: 'journey', label: 'PRO JOURNEY', sub: 'España → NBA', icon: 'map' },
    ];

    const WORKOUT_DRILLS = [
      'Bandejas derecha',
      'Bandejas izquierda',
      'Eurosteps',
      'Reversos',
      'Floaters',
      'Pull-ups',
      'Stepback mid-range',
      'Triples estáticos',
      'Triples tras bote',
      'Tiros libres'
    ];

    const RECRUITING_STATUSES = [
      'Not contacted',
      'Contacted',
      'Response received',
      'Evaluation',
      'Interest',
      'Visit',
      'Offer',
      'Committed',
      'Rejected'
    ];

    const ATTRIBUTE_GROUPS = {
      OFFENSE: [
        { key: 'finishing', label: 'Finishing' },
        { key: 'layup', label: 'Layup' },
        { key: 'driving', label: 'Driving' },
        { key: 'midRange', label: 'Mid-range' },
        { key: 'threePoint', label: 'Three-point shooting' },
        { key: 'ballHandling', label: 'Ball handling' },
        { key: 'passing', label: 'Passing' },
        { key: 'shotCreation', label: 'Shot creation' },
        { key: 'decisionMaking', label: 'Decision making' }
      ],
      DEFENSE: [
        { key: 'perimeterDefense', label: 'Perimeter defense' },
        { key: 'lateralQuickness', label: 'Lateral quickness' },
        { key: 'onBallDefense', label: 'On-ball defense' },
        { key: 'steals', label: 'Steals' },
        { key: 'defensiveAwareness', label: 'Defensive awareness' }
      ],
      PHYSICAL: [
        { key: 'speed', label: 'Speed' },
        { key: 'acceleration', label: 'Acceleration' },
        { key: 'strength', label: 'Strength' },
        { key: 'vertical', label: 'Vertical' },
        { key: 'stamina', label: 'Stamina' }
      ]
    };

    // Neutral reference list of real NCAA D1 programs (ALL Not contacted, ZERO fake contacts)
    function createInitialRecruitingList() {
      return [
        { id: 'rec_1', school: 'San Francisco', conference: 'WCC', tier: 'Mid-Major+', coach: 'Por investigar', status: 'Not contacted', interest: 0, scholarship: 'Ninguna', favorite: false, notes: 'Programa con historial de jugadores internacionales.' },
        { id: 'rec_2', school: 'Gonzaga', conference: 'WCC', tier: 'High-Major', coach: 'Por investigar', status: 'Not contacted', interest: 0, scholarship: 'Ninguna', favorite: true, notes: 'Referente en desarrollo de bases y talento europeo.' },
        { id: 'rec_3', school: 'Davidson', conference: 'A-10', tier: 'Mid-Major+', coach: 'Por investigar', status: 'Not contacted', interest: 0, scholarship: 'Ninguna', favorite: false, notes: 'Gran equilibrio académico y baloncesto inteligente.' },
        { id: 'rec_4', school: 'UC Santa Barbara', conference: 'Big West', tier: 'Mid-Major', coach: 'Por investigar', status: 'Not contacted', interest: 0, scholarship: 'Ninguna', favorite: false, notes: 'Buen destino potencial de evaluación.' },
        { id: 'rec_5', school: 'Loyola Chicago', conference: 'A-10', tier: 'Mid-Major+', coach: 'Por investigar', status: 'Not contacted', interest: 0, scholarship: 'Ninguna', favorite: false, notes: 'Perfil defensivo exigente.' },
        { id: 'rec_6', school: 'Vermont', conference: 'America East', tier: 'Mid-Major', coach: 'Por investigar', status: 'Not contacted', interest: 0, scholarship: 'Ninguna', favorite: false, notes: 'Disciplina táctica y control del ritmo.' }
      ];
    }

    function createEmptyAttributes() {
      const attrs = {};
      Object.values(ATTRIBUTE_GROUPS).flat().forEach(a => attrs[a.key] = null);
      return attrs;
    }

    function createSimBaseAttributes() {
      return {
        finishing: 66, layup: 67, driving: 64, midRange: 58, threePoint: 56,
        ballHandling: 63, passing: 61, shotCreation: 62, decisionMaking: 59,
        perimeterDefense: 65, lateralQuickness: 66, onBallDefense: 64, steals: 60, defensiveAwareness: 58,
        speed: 68, acceleration: 67, strength: 55, vertical: 62, stamina: 65
      };
    }

    function createInitialJourneyMilestones() {
      return [
        { id: 'm1', stage: 'ESPAÑA (2026–2027)', title: 'Fase de Preparación Física y Técnica', requirement: 'Consolidar finalización en pintura (ambas manos), defensa exterior y base física.', status: 'En curso' },
        { id: 'm2', stage: 'ESPAÑA (2027)', title: 'Competición Federada en España', requirement: 'Sumar minutos competitivos reales, grabar film de partido y crear highlight reel.', status: 'Pendiente' },
        { id: 'm3', stage: 'ESPAÑA → NCAA (2027–2028)', title: 'Elegibilidad Académica y Contacto Inicial', requirement: 'Mantener rendimiento en Matemáticas (UAB), verificar elegibilidad NCAA y enviar correos a programas.', status: 'Pendiente' },
        { id: 'm4', stage: 'NCAA D1 (2028–2029)', title: 'Oportunidad NCAA Division I', requirement: 'Recibir interés real / evaluación / oferta sujeta a nivel deportivo y elegibilidad.', status: 'Objetivo' },
        { id: 'm5', stage: 'G LEAGUE', title: 'Transición Profesional', requirement: 'Destacar en entorno universitario o profesional internacional con eficiencia y defensa élite.', status: 'Largo plazo' },
        { id: 'm6', stage: 'NBA', title: 'El Techo Máximo', requirement: 'Impacto probado de dos vías (finalización, lectura y defensa perimetral) al más alto nivel.', status: 'Sueño / Meta' }
      ];
    }

    function createInitialFilmReferences() {
      return [
        { id: 'f1', player: 'Shai Gilgeous-Alexander', game: 'Referencia de estudio (Ofensiva)', focus: 'Desaceleración, ángulos en la pintura y mid-range tras contacto', pnr: 'Pacience off the screen, snake dribble', defense: 'Uso de envergadura en líneas de pase', mistakes: '', learnings: 'No hace falta ir siempre al 100%; el cambio de ritmo crea la ventaja.' },
        { id: 'f2', player: 'Dylan Harper', game: 'Referencia de estudio (Ofensiva)', focus: 'Finalización física y lectura de ayudas en transición', pnr: 'Ataca el hombro del grande defensor', defense: 'Posición sólida contra guards físicos', mistakes: '', learnings: 'Usar el cuerpo para absorber contacto antes del layup.' },
        { id: 'f3', player: 'Jrue Holiday', game: 'Referencia de estudio (Defensa)', focus: 'Defensa en el punto de ataque y manos activas sin hacer falta', pnr: 'Pelea por encima del bloqueo (Fight over)', defense: 'Postura baja, pies activos, disciplina vertical', mistakes: '', learnings: 'La mejor defensa empieza antes de que el atacante reciba el balón.' }
      ];
    }

    function createInitialAcademics() {
      return [
        { id: 'ac1', name: 'Càlcul I', credits: 6, studyHours: 0, examDate: '', grade: '' },
        { id: 'ac2', name: 'Àlgebra Lineal', credits: 6, studyHours: 0, examDate: '', grade: '' },
        { id: 'ac3', name: 'Geometria', credits: 6, studyHours: 0, examDate: '', grade: '' },
        { id: 'ac4', name: 'Matemàtica Discreta', credits: 6, studyHours: 0, examDate: '', grade: '' }
      ];
    }

    const SIM_EVENTS_DECK = [
      {
        id: 'ev_exams_workout',
        title: 'SEMANA DE PARCIALES EN LA UAB VS SESIÓN EXTRA',
        context: 'Tienes parcial de Álgebra Lineal en 3 días. Al mismo tiempo, un entrenador auxiliar te ha sugerido reforzar tu finalización con mano izquierda y floaters esta semana.',
        options: [
          {
            label: 'Equilibrar: 2h estudio + 1h pista técnica',
            risk: 'Bajo riesgo · Progreso moderado en ambos frentes',
            effects: { attrs: { layup: 1, decisionMaking: 1 }, fatigue: 5, academicsNote: 'Parcial preparado con disciplina.' },
            outcome: 'Logras mantener el ritmo académico y pulir detalles técnicos sin quemarte.'
          },
          {
            label: 'Doblar turno en pista y estudiar de noche',
            risk: 'Alto riesgo de fatiga · Mejora rápida de finalización',
            effects: { attrs: { finishing: 2, driving: 1, stamina: -1 }, fatigue: 18, academicsNote: 'Dormiste poco antes del parcial.' },
            outcome: 'Tu juego en la pintura sube un peldaño, pero la fatiga acumulada y el poco sueño pasan factura.'
          },
          {
            label: 'Priorizar 100% Matemáticas esta semana',
            risk: 'Seguro académicamente · Pierdes ritmo físico',
            effects: { attrs: { defensiveAwareness: 1 }, fatigue: -10, academicsNote: 'Excelente preparación para el examen.' },
            outcome: 'Proteges tu elegibilidad académica y recuperas piernas, listo para apretar la próxima semana.'
          }
        ]
      },
      {
        id: 'ev_minutes_vs_tier',
        title: 'OFERTA FICTICIA: MINUTOS VS NIVEL COMPETITIVO',
        context: 'Dos clubes de simulación muestran interés. El Club A (categoría superior) te ofrece 10 minutos como base de rotación defensiva. El Club B (categoría media) te ofrece 28 minutos como anotador principal.',
        options: [
          {
            label: 'Elegir Club B (28 min, rol principal)',
            risk: 'Más volumen ofensivo · Menor nivel de rivales',
            effects: { attrs: { shotCreation: 2, layup: 1, midRange: 1 }, fatigue: 8, recruitBoost: 5 },
            outcome: 'Ganas confianza, produces mejores números y generas un highlight reel más completo.'
          },
          {
            label: 'Elegir Club A (10 min, máxima exigencia)',
            risk: 'Pocos tiros · Defensa y lectura de alto nivel',
            effects: { attrs: { perimeterDefense: 2, lateralQuickness: 1, decisionMaking: 2 }, fatigue: 6, recruitBoost: 8 },
            outcome: 'Te curtes defendiendo a bases más grandes y rápidos. Los ojeadores valoran tu madurez.'
          }
        ]
      },
      {
        id: 'ev_eval_invite',
        title: 'INVITACIÓN FICTICIA A EVALUACIÓN DE VERANO',
        context: 'Una academia internacional (FICTICIA) invita a jugadores de 2008/2009 a un campus de evaluación. El viaje cuesta energía y tiempo de preparación.',
        options: [
          {
            label: 'Aceptar y preparar defensa + penetraciones',
            risk: 'Exige energía · Alta visibilidad ficticia',
            effects: { attrs: { onBallDefense: 2, driving: 1, speed: 1 }, fatigue: 12, recruitBoost: 12, newFictitiousContact: true },
            outcome: 'Haces un gran trabajo en defensa sobre el balón. Un asistente de simulación anota tu nombre en evaluación.'
          },
          {
            label: 'Quedarte trabajando fuerza y tiro exterior',
            risk: 'Sin visibilidad inmediata · Mejora base sólida',
            effects: { attrs: { strength: 2, threePoint: 2, stamina: 1 }, fatigue: 4, recruitBoost: 0 },
            outcome: 'No sales en la foto del campus, pero vuelves más fuerte físicamente y con un tiro más fiable.'
          }
        ]
      },
      {
        id: 'ev_rotation_change',
        title: 'CAMBIO DE ROTACIÓN EN EL EQUIPO',
        context: 'El entrenador cambia el sistema a un juego más rápido y pide a los bases que castiguen el closeout con tiro tras bote o lectura del extra pass.',
        options: [
          {
            label: 'Atacar siempre la pintura y doblar el balón',
            risk: 'Fiel a tu identidad · Exige gran toma de decisiones',
            effects: { attrs: { passing: 2, finishing: 1, decisionMaking: 1 }, fatigue: 5, recruitBoost: 4 },
            outcome: 'Tu capacidad de atraer ayudas y encontrar tiradores abre la defensa rival.'
          },
          {
            label: 'Forzar volumen en el triple tras bote',
            risk: 'Riesgo de porcentajes bajos · Desarrollo exterior',
            effects: { attrs: { threePoint: 2, ballHandling: 1 }, fatigue: 5, recruitBoost: 2 },
            outcome: 'Amplías tu arsenal, aunque el entrenador te recuerda no abandonar tu dominio en la pintura.'
          }
        ]
      }
    ];

    function createDefaultState() {
      return {
        mode: 'real', // 'real' | 'sim'
        activeView: 'home',
        profile: {
          name: 'Jugador',
          nationality: 'Española',
          country: 'España',
          primaryPos: 'PG',
          secondaryPos: 'SG',
          height: '1,88 m',
          university: 'Universitat Autònoma de Barcelona (Matemáticas)',
          target: 'NCAA Division I (2028-29) → G League → NBA',
          style: 'Base anotador, dominante atacando la pintura y muy exigente defensivamente.',
          refsOffense: 'Dylan Harper, Shai Gilgeous-Alexander, Darius Acuff Jr.',
          refsDefense: 'Jrue Holiday, Davion Mitchell'
        },
        // STRICTLY SEPARATED REAL LIFE DATA (starts EMPTY, NO FAKE STATS)
        realData: {
          attributes: createEmptyAttributes(),
          progressionLog: [],
          workouts: [],
          games: [],
          recruiting: createInitialRecruitingList(),
          academics: createInitialAcademics(),
          weeklyBalance: { math: 20, court: 10, gym: 4, film: 2, rest: 56 },
          filmStudy: createInitialFilmReferences(),
          milestones: createInitialJourneyMilestones(),
          stageText: 'Oct 2026 – Abr 2027: Fase de Preparación'
        },
        // STRICTLY SEPARATED CAREER SIMULATION DATA
        simData: {
          activeSlotId: 'slot_1',
          slots: [
            {
              id: 'slot_1',
              name: 'Carrera Principal (Ficticia)',
              currentDate: '2026-10', // YYYY-MM
              fatigue: 20,
              reputation: 15,
              attributes: createSimBaseAttributes(),
              progressionLog: [
                { id: 'sl0', date: '2026-10', attr: 'INICIO SIM', from: '-', to: 'BASE', reason: 'Perfil inicial ficticio generado para Career Simulation Mode.' }
              ],
              workouts: [],
              games: [],
              recruiting: createInitialRecruitingList(),
              eventHistory: [],
              currentEvent: SIM_EVENTS_DECK[0]
            }
          ]
        }
      };
    }

    let state = loadState();

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return createDefaultState();
        const parsed = JSON.parse(raw);
        if (!parsed.realData || !parsed.simData) return createDefaultState();
        return parsed;
      } catch (e) {
        console.error('Error cargando estado:', e);
        return createDefaultState();
      }
    }

    function saveState(silent = true) {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        const statusEl = document.getElementById('save-status');
        if (statusEl) {
          const now = new Date();
          const hh = String(now.getHours()).padStart(2, '0');
          const mm = String(now.getMinutes()).padStart(2, '0');
          statusEl.textContent = `● Guardado localmente (${hh}:${mm})`;
        }
        if (!silent) showToast('Datos guardados correctamente', 'success');
      } catch (e) {
        console.error('Error guardando estado:', e);
        showToast('Error al guardar en localStorage', 'error');
      }
    }

    function getActiveSimSlot() {
      return state.simData.slots.find(s => s.id === state.simData.activeSlotId) || state.simData.slots[0];
    }

    function isSim() {
      return state.mode === 'sim';
    }

    function showToast(message, type = 'info') {
      const container = document.getElementById('toast-container');
      const div = document.createElement('div');
      const colors = {
        success: 'bg-[#121a16] border-realemerald/50 text-realemerald',
        error: 'bg-[#1f1314] border-red-500/50 text-red-400',
        sim: 'bg-[#1d150f] border-hoop/60 text-hoop',
        info: 'bg-slatecard border-borderdark text-gray-100'
      };
      div.className = `toast-anim pointer-events-auto px-4 py-3 rounded-xl border shadow-xl text-xs font-medium flex items-center gap-2 ${colors[type] || colors.info}`;
      div.innerHTML = `<span class="w-2 h-2 rounded-full bg-current shrink-0"></span><span>${message}</span>`;
      container.appendChild(div);
      setTimeout(() => {
        div.style.opacity = '0';
        div.style.transition = 'opacity 0.2s ease';
        setTimeout(() => div.remove(), 220);
      }, 2800);
    }

    // SVG Icons helper
    function getIcon(name, cls = 'w-4 h-4') {
      const icons = {
        home: `<svg class="${cls}" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 10.5L12 3l9 7.5"/><path d="M5 9.5V20a1 1 0 0 0 1 1h12a1 1 0 0 0 1-1V9.5"/></svg>`,
        user: `<svg class="${cls}" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="8" r="4"/><path d="M4 20c0-4 3.6-6 8-6s8 2 8 6"/></svg>`,
        activity: `<svg class="${cls}" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg>`,
        trophy: `<svg class="${cls}" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 9H4a2 2 0 0 1-2-2V5h4"/><path d="M18 9h2a2 2 0 0 0 2-2V5h-4"/><path d="M6 4h12v5a6 6 0 0 1-12 0V4z"/><path d="M12 15v5M8 20h8"/></svg>`,
        target: `<svg class="${cls}" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="5"/><circle cx="12" cy="12" r="1"/></svg>`,
        gamepad: `<svg class="${cls}" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="6" width="20" height="12" rx="4"/><path d="M6 12h4M8 10v4M15 11h.01M18 13h.01"/></svg>`,
        book: `<svg class="${cls}" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg>`,
        video: `<svg class="${cls}" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="5" width="14" height="14" rx="2"/><polygon points="22 7 16 12 22 17 22 7"/></svg>`,
        map: `<svg class="${cls}" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="1 6 1 22 8 18 16 22 23 18 23 2 16 6 8 2 1 6"/><line x1="8" y1="2" x2="8" y2="18"/><line x1="16" y1="6" x2="16" y2="22"/></svg>`
      };
      return icons[name] || '';
    }

    function switchMode(newMode) {
      if (state.mode === newMode) return;
      state.mode = newMode;
      saveState(true);
      showToast(newMode === 'real' ? 'Modo REAL LIFE activado (datos reales aislados)' : 'Modo CAREER SIMULATION activado (SIMULACIÓN FICTICIA)', newMode === 'real' ? 'success' : 'sim');
      render();
    }

    function navigate(viewId) {
      state.activeView = viewId;
      saveState(true);
      render();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function calculateOverall(attrs) {
      const vals = Object.values(attrs).filter(v => typeof v === 'number' && !isNaN(v));
      if (vals.length < 19) return null; // Only calculate OVR when all 19 attributes are evaluated
      const avg = vals.reduce((a, b) => a + b, 0) / vals.length;
      return Math.round(avg);
    }

    function formatMonthES(ym) {
      const [y, m] = ym.split('-').map(Number);
      const months = ['Enero', 'Febrero', 'Marzo', 'Abril', 'Mayo', 'Junio', 'Julio', 'Agosto', 'Septiembre', 'Octubre', 'Noviembre', 'Diciembre'];
      return `${months[(m - 1) % 12]} ${y}`;
    }

    function advanceSimMonth(step = 1) {
      const slot = getActiveSimSlot();
      let [y, m] = slot.currentDate.split('-').map(Number);
      m += step;
      while (m > 12) { m -= 12; y++; }
      slot.currentDate = `${y}-${String(m).padStart(2, '0')}`;
      // Recover slight fatigue on advancing month
      slot.fatigue = Math.max(0, slot.fatigue - 6);
      // Draw a new event from deck
      const nextEv = SIM_EVENTS_DECK[Math.floor(Math.random() * SIM_EVENTS_DECK.length)];
      slot.currentEvent = nextEv;
      saveState(true);
      showToast(`Calendario simulado avanzado a ${formatMonthES(slot.currentDate)}`, 'sim');
      render();
    }

    function renderNavigation() {
      const desktopNav = document.getElementById('desktop-nav');
      const mobileNav = document.getElementById('mobile-nav');
      const activeCls = isSim() ? 'nav-btn-active-sim' : 'nav-btn-active-real';

      desktopNav.innerHTML = NAV_ITEMS.map(item => {
        const isActive = state.activeView === item.id;
        return `
          <button onclick="navigate('${item.id}')" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-r-xl text-left transition ${isActive ? activeCls : 'text-[#8b95a5] hover:text-white hover:bg-slatecard/60'}">
            <span class="${isActive ? (isSim() ? 'text-hoop' : 'text-realemerald') : ''}">${getIcon(item.icon)}</span>
            <div class="leading-tight">
              <div class="font-display font-bold text-[15px] tracking-wide uppercase">${item.label}</div>
              <div class="text-[11px] opacity-75">${item.sub}</div>
            </div>
          </button>
        `;
      }).join('');

      mobileNav.innerHTML = NAV_ITEMS.map(item => {
        const isActive = state.activeView === item.id;
        const mCls = isActive
          ? (isSim() ? 'bg-hoop/20 text-hoop border-hoop/50' : 'bg-realemerald/20 text-realemerald border-realemerald/50')
          : 'bg-slatecard text-[#8b95a5] border-borderdark';
        return `
          <button onclick="navigate('${item.id}')" class="shrink-0 px-3 py-1.5 rounded-lg border text-xs font-display font-bold uppercase tracking-wide flex items-center gap-1.5 ${mCls}">
            ${getIcon(item.icon, 'w-3.5 h-3.5')}
            ${item.label}
          </button>
        `;
      }).join('');
    }

    function renderHeaderModeUI() {
      const btnReal = document.getElementById('btn-mode-real');
      const btnSim = document.getElementById('btn-mode-sim');
      const warning = document.getElementById('mode-warning-bar');
      const titleEl = document.getElementById('header-section-title');

      const navItem = NAV_ITEMS.find(n => n.id === state.activeView);
      if (titleEl && navItem) titleEl.textContent = `${navItem.label} — ${navItem.sub}`;

      if (isSim()) {
        btnSim.className = 'flex-1 sm:flex-initial px-3 sm:px-4 py-1.5 rounded-lg text-xs font-bold tracking-wider uppercase transition flex items-center justify-center gap-2 bg-hoop/20 text-hoop border border-hoop/50 shadow-hoop-glow';
        btnReal.className = 'flex-1 sm:flex-initial px-3 sm:px-4 py-1.5 rounded-lg text-xs font-bold tracking-wider uppercase transition flex items-center justify-center gap-2 text-[#8b95a5] hover:text-white border border-transparent';
        warning.className = 'mt-2.5 px-3 py-1.5 rounded-lg text-xs flex flex-wrap items-center justify-between gap-2 bg-hoop/10 border border-hoop/30 text-orange-200';
        warning.innerHTML = `<div class="flex items-center gap-2"><span class="px-1.5 py-0.5 rounded bg-hoop text-black font-bold text-[10px]">SIMULACIÓN FICTICIA</span> Estás viendo el modo carrera interactivo. Ningún dato aquí afecta a tu historial real.</div><span class="font-display font-bold tracking-wide text-hoop">${formatMonthES(getActiveSimSlot().currentDate)}</span>`;
      } else {
        btnReal.className = 'flex-1 sm:flex-initial px-3 sm:px-4 py-1.5 rounded-lg text-xs font-bold tracking-wider uppercase transition flex items-center justify-center gap-2 bg-realemerald/20 text-realemerald border border-realemerald/50 shadow-real-glow';
        btnSim.className = 'flex-1 sm:flex-initial px-3 sm:px-4 py-1.5 rounded-lg text-xs font-bold tracking-wider uppercase transition flex items-center justify-center gap-2 text-[#8b95a5] hover:text-white border border-transparent';
        warning.className = 'mt-2.5 px-3 py-1.5 rounded-lg text-xs flex flex-wrap items-center justify-between gap-2 bg-realemerald/10 border border-realemerald/30 text-emerald-200';
        warning.innerHTML = `<div class="flex items-center gap-2"><span class="px-1.5 py-0.5 rounded bg-realemerald text-black font-bold text-[10px]">REAL LIFE MODE</span> Registro real y verificable. No se inventan estadísticas, ratings ni contactos NCAA.</div><span class="font-display font-bold tracking-wide text-realemerald">${state.realData.stageText}</span>`;
      }
    }

    function render() {
      renderNavigation();
      renderHeaderModeUI();
      const container = document.getElementById('app-content');
      container.classList.remove('view-fade');
      void container.offsetWidth; // trigger reflow
      container.classList.add('view-fade');

      switch (state.activeView) {
        case 'home': container.innerHTML = viewHome(); break;
        case 'player': container.innerHTML = viewPlayer(); break;
        case 'development': container.innerHTML = viewDevelopment(); break;
        case 'competition': container.innerHTML = viewCompetition(); break;
        case 'recruiting': container.innerHTML = viewRecruiting(); break;
        case 'simulator': container.innerHTML = viewSimulator(); break;
        case 'academics': container.innerHTML = viewAcademics(); break;
        case 'film': container.innerHTML = viewFilmStudy(); break;
        case 'journey': container.innerHTML = viewJourney(); break;
        default: container.innerHTML = viewHome();
      }
    }

    // ==========================================
    // 1. HOME — MY JOURNEY
    // ==========================================
    function viewHome() {
      const sim = isSim();
      const slot = getActiveSimSlot();
      const workouts = sim ? slot.workouts : state.realData.workouts;
      const games = sim ? slot.games : state.realData.games;
      const recruiting = sim ? slot.recruiting : state.realData.recruiting;
      const attrs = sim ? slot.attributes : state.realData.attributes;
      const ovr = calculateOverall(attrs);
      const ovrText = ovr !== null ? ovr : 'N/E';

      const activeContacts = recruiting.filter(r => r.status !== 'Not contacted').length;
      const totalStudy = state.realData.academics.reduce((s, a) => s + Number(a.studyHours || 0), 0);

      const recentWorkoutsHtml = workouts.length === 0
        ? `<div class="p-4 rounded-xl bg-[#0d0f14] border border-dashed border-borderdark text-center text-xs text-[#8b95a5]">Aún no hay entrenamientos registrados en este modo. <button onclick="navigate('development')" class="text-hoop underline font-medium ml-1">Registrar primero</button></div>`
        : workouts.slice(-3).reverse().map(w => {
            const pct = w.attempts > 0 ? Math.round((w.makes / w.attempts) * 100) : 0;
            return `<div class="flex items-center justify-between p-3 rounded-xl bg-[#0d0f14] border border-borderdark">
              <div>
                <div class="text-sm font-semibold text-white">${w.drill}</div>
                <div class="text-[11px] text-[#8b95a5]">${w.date} · ${w.type} · ${w.duration} min</div>
              </div>
              <div class="text-right">
                <div class="font-display font-bold text-lg text-hoop">${pct}%</div>
                <div class="text-[10px] text-[#8b95a5]">${w.makes}/${w.attempts}</div>
              </div>
            </div>`;
          }).join('');

      return `
        <div class="space-y-6">
          <!-- Hero Player Banner -->
          <section class="${sim ? 'card-2k' : 'card-2k-real'} rounded-2xl p-6 sm:p-8 flex flex-col md:flex-row md:items-center justify-between gap-6">
            <div class="space-y-2.5 max-w-2xl">
              <div class="flex flex-wrap items-center gap-2">
                <span class="px-2.5 py-0.5 rounded-full text-[11px] font-bold uppercase tracking-wider ${sim ? 'bg-hoop/20 text-hoop border border-hoop/40' : 'bg-realemerald/20 text-realemerald border border-realemerald/40'}">
                  ${sim ? 'SIMULACIÓN FICTICIA' : 'REAL LIFE PROFILE'}
                </span>
                <span class="text-xs text-[#8b95a5]">España · PG / SG · ${state.profile.height}</span>
              </div>
              <h2 class="font-display font-extrabold text-4xl sm:text-5xl tracking-wide uppercase text-white leading-none">
                ${state.profile.name} <span class="${sim ? 'text-hoop' : 'text-realemerald'}">#1</span>
              </h2>
              <p class="text-sm text-gray-300 leading-relaxed">${state.profile.style}</p>
              <div class="flex flex-wrap gap-x-4 gap-y-1 text-xs text-[#8b95a5] pt-1">
                <span><strong class="text-white">Ofensiva:</strong> ${state.profile.refsOffense}</span>
                <span><strong class="text-white">Defensa:</strong> ${state.profile.refsDefense}</span>
              </div>
            </div>

            <!-- OVR Badge -->
            <div class="flex sm:flex-col items-center justify-between sm:justify-center gap-2 bg-[#0b0d12]/80 border border-borderdark rounded-2xl px-6 py-4 min-w-[140px]">
              <span class="text-[11px] font-bold tracking-[0.2em] uppercase text-[#8b95a5]">OVERALL</span>
              <span class="font-display font-extrabold text-5xl sm:text-6xl leading-none ${ovr !== null ? (sim ? 'text-hoop' : 'text-realemerald') : 'text-gray-400'}">${ovrText}</span>
              <span class="text-[10px] text-[#8b95a5] text-center">${ovr !== null ? 'Evaluado' : 'No Evaluado'}</span>
            </div>
          </section>

          <!-- Quick KPI Row -->
          <section class="grid grid-cols-2 lg:grid-cols-4 gap-4">
            <div class="card-surface p-4">
              <div class="text-[11px] uppercase tracking-wider text-[#8b95a5] font-semibold">Entrenamientos</div>
              <div class="font-display font-bold text-3xl text-white mt-1">${workouts.length}</div>
              <div class="text-[11px] text-[#8b95a5] mt-0.5">${sim ? 'Sesiones simuladas' : 'Registros reales'}</div>
            </div>
            <div class="card-surface p-4">
              <div class="text-[11px] uppercase tracking-wider text-[#8b95a5] font-semibold">Partidos</div>
              <div class="font-display font-bold text-3xl text-white mt-1">${games.length}</div>
              <div class="text-[11px] text-[#8b95a5] mt-0.5">${games.length === 0 ? 'Sin registros aún' : 'Promedios activos'}</div>
            </div>
            <div class="card-surface p-4">
              <div class="text-[11px] uppercase tracking-wider text-[#8b95a5] font-semibold">Pipeline NCAA</div>
              <div class="font-display font-bold text-3xl ${sim ? 'text-hoop' : 'text-realemerald'} mt-1">${activeContacts} / ${recruiting.length}</div>
              <div class="text-[11px] text-[#8b95a5] mt-0.5">Programas contactados</div>
            </div>
            <div class="card-surface p-4">
              <div class="text-[11px] uppercase tracking-wider text-[#8b95a5] font-semibold">Estudio UAB</div>
              <div class="font-display font-bold text-3xl text-white mt-1">${totalStudy} h</div>
              <div class="text-[11px] text-[#8b95a5] mt-0.5">Matemáticas registradas</div>
            </div>
          </section>

          <!-- Two-Column Dashboard Grid -->
          <section class="grid grid-cols-1 lg:grid-cols-3 gap-6">
            <!-- Recent Workouts -->
            <div class="card-surface p-5 lg:col-span-2 space-y-4">
              <div class="flex items-center justify-between">
                <h3 class="font-display font-bold text-xl uppercase tracking-wide">Últimos Entrenamientos</h3>
                <button onclick="navigate('development')" class="text-xs font-semibold text-hoop hover:underline">Ver todo →</button>
              </div>
              <div class="space-y-2.5">${recentWorkoutsHtml}</div>
            </div>

            <!-- Next Step / Career Stage -->
            <div class="card-surface p-5 space-y-4">
              <h3 class="font-display font-bold text-xl uppercase tracking-wide">Etapa Actual</h3>
              <div class="p-3.5 rounded-xl bg-[#0d0f14] border border-borderdark space-y-2">
                <div class="text-xs font-bold uppercase tracking-wider ${sim ? 'text-hoop' : 'text-realemerald'}">${sim ? formatMonthES(slot.currentDate) : 'Oct 2026 – Abr 2027'}</div>
                <div class="text-sm font-semibold text-white">${sim ? 'Simulación de Carrera Activa' : 'Fase de Preparación'}</div>
                <p class="text-xs text-[#8b95a5]">Objetivo deportivo: ${state.profile.target}</p>
              </div>
              <div class="space-y-2">
                <button onclick="navigate('player')" class="w-full py-2.5 rounded-xl bg-slatecard hover:bg-[#232734] border border-borderdark text-xs font-bold uppercase tracking-wider transition">Abrir Ficha 2K (My Player)</button>
                <button onclick="navigate('simulator')" class="w-full py-2.5 rounded-xl bg-hoop hover:bg-hoopbright text-black text-xs font-extrabold uppercase tracking-wider transition">Ir al Career Simulator</button>
              </div>
            </div>
          </section>
        </div>
      `;
    }

    // ==========================================
    // 2. MY PLAYER (NBA 2K CARD)
    // ==========================================
    function viewPlayer() {
      const sim = isSim();
      const slot = getActiveSimSlot();
      const attrs = sim ? slot.attributes : state.realData.attributes;
      const log = sim ? slot.progressionLog : state.realData.progressionLog;
      const ovr = calculateOverall(attrs);

      function renderGroup(groupName, list) {
        return `
          <div class="card-surface p-5 space-y-3">
            <h3 class="font-display font-bold text-xl uppercase tracking-wide ${sim ? 'text-hoop' : 'text-realemerald'}">${groupName}</h3>
            <div class="space-y-3">
              ${list.map(a => {
                const val = attrs[a.key];
                const isEvaluated = typeof val === 'number';
                const pct = isEvaluated ? Math.min(99, Math.max(0, val)) : 0;
                const barColor = pct >= 80 ? 'bg-hoop' : pct >= 65 ? 'bg-emerald-500' : 'bg-blue-500';
                return `
                  <div>
                    <div class="flex items-center justify-between text-xs mb-1">
                      <span class="text-gray-200 font-medium">${a.label}</span>
                      <span class="font-display font-bold text-base ${isEvaluated ? 'text-white' : 'text-[#8b95a5]'}">${isEvaluated ? val : 'NO EVALUADO'}</span>
                    </div>
                    <div class="h-2 w-full bg-[#090a0c] rounded-full overflow-hidden border border-borderdark">
                      ${isEvaluated ? `<div class="h-full ${barColor} transition-all duration-300" style="width:${pct}%"></div>` : ''}
                    </div>
                  </div>
                `;
              }).join('')}
            </div>
          </div>
        `;
      }

      const attrOptions = Object.values(ATTRIBUTE_GROUPS).flat().map(a => `<option value="${a.key}">${a.label}</option>`).join('');

      return `
        <div class="space-y-6">
          <!-- Player Card Header -->
          <div class="${sim ? 'card-2k' : 'card-2k-real'} rounded-2xl p-6 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div class="space-y-1">
              <div class="text-xs font-bold uppercase tracking-widest ${sim ? 'text-hoop' : 'text-realemerald'}">${sim ? 'SIMULACIÓN FICTICIA — ATRIBUTOS SIMULADOS' : 'REAL LIFE MODE — REGLA DE REALISMO'}</div>
              <h2 class="font-display font-extrabold text-3xl sm:text-4xl uppercase">${state.profile.name} · PG / SG · ${state.profile.height}</h2>
              <p class="text-xs text-[#8b95a5]">${sim ? 'Los atributos evolucionan con tus decisiones del Career Simulator.' : 'Todos los atributos empiezan como NO EVALUADO hasta que introduzcas una evaluación justificada.'}</p>
            </div>
            <div class="flex items-center gap-4">
              <div class="text-center bg-[#0a0c10] border border-borderdark rounded-xl px-5 py-3">
                <div class="text-[10px] uppercase tracking-widest text-[#8b95a5]">OVERALL</div>
                <div class="font-display font-extrabold text-4xl ${ovr !== null ? (sim ? 'text-hoop' : 'text-realemerald') : 'text-gray-400'}">${ovr !== null ? ovr : 'N/E'}</div>
              </div>
            </div>
          </div>

          <!-- Attribute Columns -->
          <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
            ${renderGroup('OFFENSE', ATTRIBUTE_GROUPS.OFFENSE)}
            ${renderGroup('DEFENSE', ATTRIBUTE_GROUPS.DEFENSE)}
            ${renderGroup('PHYSICAL', ATTRIBUTE_GROUPS.PHYSICAL)}
          </div>

          <!-- Update Attribute with Justification -->
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <div class="card-surface p-5 space-y-4">
              <h3 class="font-display font-bold text-xl uppercase tracking-wide">Actualizar Atributo (Justificado)</h3>
              <form onsubmit="handleAttributeUpdate(event)" class="space-y-3">
                <div class="grid grid-cols-2 gap-3">
                  <div>
                    <label class="block text-xs text-[#8b95a5] mb-1">Atributo</label>
                    <select name="attrKey" class="w-full px-3 py-2 text-sm">${attrOptions}</select>
                  </div>
                  <div>
                    <label class="block text-xs text-[#8b95a5] mb-1">Nuevo valor (0–99)</label>
                    <input type="number" name="attrVal" min="0" max="99" required placeholder="Ej. 68" class="w-full px-3 py-2 text-sm" />
                  </div>
                </div>
                <div>
                  <label class="block text-xs text-[#8b95a5] mb-1">Justificación (Obligatoria)</label>
                  <input type="text" name="reason" required placeholder="Ej. 10 sesiones de bandejas izquierda con >75% acierto" class="w-full px-3 py-2 text-sm" />
                </div>
                <button type="submit" class="px-4 py-2 rounded-xl bg-hoop hover:bg-hoopbright text-black text-xs font-extrabold uppercase tracking-wider transition">Guardar Progresión</button>
              </form>
            </div>

            <!-- Progression History Log -->
            <div class="card-surface p-5 space-y-4">
              <h3 class="font-display font-bold text-xl uppercase tracking-wide">Historial de Progresión</h3>
              <div class="space-y-2 max-h-60 overflow-y-auto pr-1">
                ${log.length === 0
                  ? `<p class="text-xs text-[#8b95a5] py-4 text-center">Sin cambios de atributos registrados aún.</p>`
                  : log.slice().reverse().map(item => `
                    <div class="p-3 rounded-xl bg-[#0d0f14] border border-borderdark text-xs">
                      <div class="flex items-center justify-between">
                        <span class="font-bold text-white uppercase">${item.attr}</span>
                        <span class="text-[#8b95a5]">${item.date}</span>
                      </div>
                      <div class="text-hoop font-display font-bold text-sm my-0.5">${item.from} → ${item.to}</div>
                      <div class="text-[#8b95a5]">${item.reason}</div>
                    </div>
                  `).join('')}
              </div>
            </div>
          </div>
        </div>
      `;
    }

    function handleAttributeUpdate(e) {
      e.preventDefault();
      const fd = new FormData(e.target);
      const key = fd.get('attrKey');
      const val = Math.max(0, Math.min(99, Number(fd.get('attrVal'))));
      const reason = fd.get('reason').trim();
      const label = Object.values(ATTRIBUTE_GROUPS).flat().find(a => a.key === key)?.label || key;
      const dateStr = new Date().toISOString().slice(0, 10);

      if (isSim()) {
        const slot = getActiveSimSlot();
        const prev = slot.attributes[key] ?? 'N/E';
        slot.attributes[key] = val;
        slot.progressionLog.push({ id: 'p_' + Date.now(), date: slot.currentDate, attr: label, from: prev, to: val, reason });
      } else {
        const prev = state.realData.attributes[key] ?? 'N/E';
        state.realData.attributes[key] = val;
        state.realData.progressionLog.push({ id: 'p_' + Date.now(), date: dateStr, attr: label, from: prev, to: val, reason });
      }
      saveState(false);
      render();
    }

    // ==========================================
    // 3. DEVELOPMENT (Workouts + SVG Chart)
    // ==========================================
    function buildWorkoutChartSVG(workouts) {
      const valid = workouts.filter(w => w.attempts > 0).slice(-10);
      if (valid.length === 0) {
        return `<div class="h-44 flex items-center justify-center text-xs text-[#8b95a5] border border-dashed border-borderdark rounded-xl">Registra al menos un entrenamiento con intentos para ver el gráfico de evolución.</div>`;
      }
      const width = 600, height = 180, pad = 28;
      const points = valid.map((w, i) => {
        const pct = Math.round((w.makes / w.attempts) * 100);
        const x = valid.length === 1 ? width / 2 : pad + (i / (valid.length - 1)) * (width - pad * 2);
        const y = height - pad - (pct / 100) * (height - pad * 2);
        return { x, y, pct, label: w.date.slice(5) };
      });
      const poly = points.map(p => `${p.x},${p.y}`).join(' ');
      return `
        <svg viewBox="0 0 ${width} ${height}" class="w-full h-44 bg-[#0b0d12] rounded-xl border border-borderdark">
          <!-- Grid lines -->
          <line x1="${pad}" y1="${pad}" x2="${width-pad}" y2="${pad}" stroke="#262b38" stroke-dasharray="4"/>
          <line x1="${pad}" y1="${height/2}" x2="${width-pad}" y2="${height/2}" stroke="#262b38" stroke-dasharray="4"/>
          <line x1="${pad}" y1="${height-pad}" x2="${width-pad}" y2="${height-pad}" stroke="#262b38"/>
          <text x="6" y="${pad+4}" fill="#8b95a5" font-size="10">100%</text>
          <text x="12" y="${height/2+4}" fill="#8b95a5" font-size="10">50%</text>
          <text x="18" y="${height-pad+4}" fill="#8b95a5" font-size="10">0%</text>
          ${points.length > 1 ? `<polyline fill="none" stroke="#f97316" stroke-width="3" points="${poly}" />` : ''}
          ${points.map(p => `
            <circle cx="${p.x}" cy="${p.y}" r="5" fill="#f97316" stroke="#090a0c" stroke-width="2" />
            <text x="${p.x}" y="${p.y - 10}" text-anchor="middle" fill="#f5f7fa" font-size="10" font-weight="bold">${p.pct}%</text>
            <text x="${p.x}" y="${height - 8}" text-anchor="middle" fill="#8b95a5" font-size="9">${p.label}</text>
          `).join('')}
        </svg>
      `;
    }

    function viewDevelopment() {
      const sim = isSim();
      const workouts = sim ? getActiveSimSlot().workouts : state.realData.workouts;
      const drillOpts = WORKOUT_DRILLS.map(d => `<option value="${d}">${d}</option>`).join('');
      const today = new Date().toISOString().slice(0, 10);

      return `
        <div class="space-y-6">
          <div class="grid grid-cols-1 lg:grid-cols-5 gap-6">
            <!-- Form -->
            <div class="card-surface p-5 lg:col-span-2 space-y-4">
              <h3 class="font-display font-bold text-xl uppercase tracking-wide">Registrar Entrenamiento</h3>
              <form onsubmit="handleAddWorkout(event)" class="space-y-3 text-xs">
                <div class="grid grid-cols-2 gap-3">
                  <div>
                    <label class="block text-[#8b95a5] mb-1">Fecha</label>
                    <input type="date" name="date" value="${today}" required class="w-full px-3 py-2" />
                  </div>
                  <div>
                    <label class="block text-[#8b95a5] mb-1">Duración (min)</label>
                    <input type="number" name="duration" value="60" min="5" required class="w-full px-3 py-2" />
                  </div>
                </div>
                <div class="grid grid-cols-2 gap-3">
                  <div>
                    <label class="block text-[#8b95a5] mb-1">Tipo</label>
                    <select name="type" class="w-full px-3 py-2">
                      <option value="${sim ? 'Simulación' : 'Realizado'}">${sim ? 'Simulación' : 'Realizado'}</option>
                      <option value="Planificado">Planificado</option>
                    </select>
                  </div>
                  <div>
                    <label class="block text-[#8b95a5] mb-1">Ejercicio</label>
                    <select name="drill" class="w-full px-3 py-2">${drillOpts}</select>
                  </div>
                </div>
                <div class="grid grid-cols-2 gap-3">
                  <div>
                    <label class="block text-[#8b95a5] mb-1">Aciertos</label>
                    <input type="number" name="makes" min="0" required placeholder="Ej. 35" class="w-full px-3 py-2" />
                  </div>
                  <div>
                    <label class="block text-[#8b95a5] mb-1">Intentos</label>
                    <input type="number" name="attempts" min="1" required placeholder="Ej. 50" class="w-full px-3 py-2" />
                  </div>
                </div>
                <div class="grid grid-cols-3 gap-2">
                  <div>
                    <label class="block text-[#8b95a5] mb-1">Sensación (1-10)</label>
                    <input type="number" name="feel" min="1" max="10" value="7" class="w-full px-2.5 py-2" />
                  </div>
                  <div>
                    <label class="block text-[#8b95a5] mb-1">Fatiga (1-10)</label>
                    <input type="number" name="fatigue" min="1" max="10" value="5" class="w-full px-2.5 py-2" />
                  </div>
                  <div>
                    <label class="block text-[#8b95a5] mb-1">Sueño (h)</label>
                    <input type="number" name="sleep" step="0.5" min="0" max="15" value="8" class="w-full px-2.5 py-2" />
                  </div>
                </div>
                <div>
                  <label class="block text-[#8b95a5] mb-1">Observaciones</label>
                  <input type="text" name="notes" placeholder="Detalles técnicos, mano débil, equilibrio..." class="w-full px-3 py-2" />
                </div>
                <button type="submit" class="w-full py-2.5 rounded-xl bg-hoop hover:bg-hoopbright text-black font-extrabold uppercase tracking-wider transition">Guardar Sesión</button>
              </form>
            </div>

            <!-- Evolution Chart -->
            <div class="card-surface p-5 lg:col-span-3 space-y-4">
              <div class="flex items-center justify-between">
                <h3 class="font-display font-bold text-xl uppercase tracking-wide">Evolución % de Tiro / Finalización</h3>
                <span class="text-xs text-[#8b95a5]">Últimas 10 sesiones</span>
              </div>
              ${buildWorkoutChartSVG(workouts)}
              <div class="overflow-x-auto">
                <table class="w-full text-left text-xs border-collapse">
                  <thead>
                    <tr class="border-b border-borderdark text-[#8b95a5] uppercase text-[10px]">
                      <th class="py-2 pr-3">Fecha</th>
                      <th class="py-2 pr-3">Ejercicio</th>
                      <th class="py-2 pr-3">Tipo</th>
                      <th class="py-2 pr-3">A/I</th>
                      <th class="py-2 pr-3">%</th>
                      <th class="py-2">Fatiga</th>
                    </tr>
                  </thead>
                  <tbody>
                    ${workouts.length === 0
                      ? `<tr><td colspan="6" class="py-6 text-center text-[#8b95a5]">No hay entrenamientos registrados en este modo.</td></tr>`
                      : workouts.slice().reverse().map(w => `
                        <tr class="border-b border-borderdark/50 hover:bg-slatecard/40">
                          <td class="py-2.5 pr-3 text-[#8b95a5]">${w.date}</td>
                          <td class="py-2.5 pr-3 font-medium text-white">${w.drill}</td>
                          <td class="py-2.5 pr-3"><span class="px-2 py-0.5 rounded-full text-[10px] bg-slatecard border border-borderdark">${w.type}</span></td>
                          <td class="py-2.5 pr-3">${w.makes}/${w.attempts}</td>
                          <td class="py-2.5 pr-3 font-bold text-hoop">${Math.round((w.makes/w.attempts)*100)}%</td>
                          <td class="py-2.5">${w.fatigue}/10</td>
                        </tr>
                      `).join('')}
                  </tbody>
                </table>
              </div>
            </div>
          </div>
        </div>
      `;
    }

    function handleAddWorkout(e) {
      e.preventDefault();
      const fd = new FormData(e.target);
      const entry = {
        id: 'w_' + Date.now(),
        date: fd.get('date'),
        duration: Number(fd.get('duration')),
        type: fd.get('type'),
        drill: fd.get('drill'),
        makes: Number(fd.get('makes')),
        attempts: Math.max(1, Number(fd.get('attempts'))),
        feel: Number(fd.get('feel')),
        fatigue: Number(fd.get('fatigue')),
        sleep: Number(fd.get('sleep')),
        notes: fd.get('notes').trim()
      };
      if (isSim()) {
        getActiveSimSlot().workouts.push(entry);
      } else {
        state.realData.workouts.push(entry);
      }
      saveState(false);
      render();
    }

    // ==========================================
    // 4. COMPETITION (Game Log + Averages)
    // ==========================================
    function viewCompetition() {
      const sim = isSim();
      const games = sim ? getActiveSimSlot().games : state.realData.games;
      const avg = (key) => games.length ? (games.reduce((s, g) => s + Number(g[key] || 0), 0) / games.length).toFixed(1) : '—';

      return `
        <div class="space-y-6">
          <!-- Season Averages -->
          <div class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-6 gap-3">
            ${[
              ['PTS', avg('pts')], ['REB', avg('reb')], ['AST', avg('ast')],
              ['STL', avg('stl')], ['BLK', avg('blk')], ['TOV', avg('tov')]
            ].map(([label, val]) => `
              <div class="card-surface p-4 text-center">
                <div class="text-[10px] font-bold tracking-widest text-[#8b95a5] uppercase">${label} / PP</div>
                <div class="font-display font-extrabold text-3xl ${games.length ? (sim ? 'text-hoop' : 'text-realemerald') : 'text-gray-500'} mt-1">${val}</div>
              </div>
            `).join('')}
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
            <div class="card-surface p-5 space-y-4">
              <h3 class="font-display font-bold text-xl uppercase tracking-wide">Registrar Partido (${sim ? 'Simulado' : 'Real'})</h3>
              <form onsubmit="handleAddGame(event)" class="space-y-3 text-xs">
                <div class="grid grid-cols-2 gap-2">
                  <input type="text" name="season" placeholder="Temporada (26-27)" required class="px-3 py-2" />
                  <input type="text" name="opponent" placeholder="Rival" required class="px-3 py-2" />
                </div>
                <div class="grid grid-cols-3 gap-2">
                  <input type="number" name="min" placeholder="MIN" required class="px-2.5 py-2" />
                  <input type="number" name="pts" placeholder="PTS" required class="px-2.5 py-2" />
                  <input type="number" name="reb" placeholder="REB" required class="px-2.5 py-2" />
                </div>
                <div class="grid grid-cols-4 gap-2">
                  <input type="number" name="ast" placeholder="AST" required class="px-2 py-2" />
                  <input type="number" name="stl" placeholder="STL" required class="px-2 py-2" />
                  <input type="number" name="blk" placeholder="BLK" required class="px-2 py-2" />
                  <input type="number" name="tov" placeholder="TOV" required class="px-2 py-2" />
                </div>
                <div class="grid grid-cols-3 gap-2">
                  <input type="number" name="fg" placeholder="TC%" min="0" max="100" class="px-2 py-2" />
                  <input type="number" name="tp" placeholder="T3%" min="0" max="100" class="px-2 py-2" />
                  <input type="number" name="ft" placeholder="TL%" min="0" max="100" class="px-2 py-2" />
                </div>
                <button type="submit" class="w-full py-2.5 rounded-xl bg-hoop hover:bg-hoopbright text-black font-extrabold uppercase tracking-wider transition">Añadir Partido</button>
              </form>
            </div>

            <div class="card-surface p-5 lg:col-span-2 space-y-3 overflow-x-auto">
              <h3 class="font-display font-bold text-xl uppercase tracking-wide">Historial de Partidos</h3>
              <table class="w-full text-left text-xs border-collapse">
                <thead>
                  <tr class="border-b border-borderdark text-[#8b95a5] uppercase text-[10px]">
                    <th class="py-2 pr-3">Temp</th>
                    <th class="py-2 pr-3">Rival</th>
                    <th class="py-2 pr-2">MIN</th>
                    <th class="py-2 pr-2">PTS</th>
                    <th class="py-2 pr-2">REB</th>
                    <th class="py-2 pr-2">AST</th>
                    <th class="py-2 pr-2">STL</th>
                    <th class="py-2">TC%</th>
                  </tr>
                </thead>
                <tbody>
                  ${games.length === 0
                    ? `<tr><td colspan="8" class="py-8 text-center text-[#8b95a5]">Aún no hay partidos registrados en este modo.</td></tr>`
                    : games.slice().reverse().map(g => `
                      <tr class="border-b border-borderdark/50">
                        <td class="py-2.5 pr-3 text-[#8b95a5]">${g.season}</td>
                        <td class="py-2.5 pr-3 font-semibold text-white">${g.opponent}</td>
                        <td class="py-2.5 pr-2">${g.min}</td>
                        <td class="py-2.5 pr-2 font-bold text-hoop">${g.pts}</td>
                        <td class="py-2.5 pr-2">${g.reb}</td>
                        <td class="py-2.5 pr-2">${g.ast}</td>
                        <td class="py-2.5 pr-2">${g.stl}</td>
                        <td class="py-2.5">${g.fg}%</td>
                      </tr>
                    `).join('')}
                </tbody>
              </table>
            </div>
          </div>
        </div>
      `;
    }

    function handleAddGame(e) {
      e.preventDefault();
      const fd = new FormData(e.target);
      const game = {
        id: 'g_' + Date.now(),
        season: fd.get('season'),
        opponent: fd.get('opponent'),
        min: Number(fd.get('min')),
        pts: Number(fd.get('pts')),
        reb: Number(fd.get('reb')),
        ast: Number(fd.get('ast')),
        stl: Number(fd.get('stl')),
        blk: Number(fd.get('blk')),
        tov: Number(fd.get('tov')),
        fg: Number(fd.get('fg') || 0),
        tp: Number(fd.get('tp') || 0),
        ft: Number(fd.get('ft') || 0)
      };
      if (isSim()) {
        getActiveSimSlot().games.push(game);
      } else {
        state.realData.games.push(game);
      }
      saveState(false);
      render();
    }

    // ==========================================
    // 5. RECRUITING (NCAA PIPELINE)
    // ==========================================
    function viewRecruiting() {
      const sim = isSim();
      const list = sim ? getActiveSimSlot().recruiting : state.realData.recruiting;

      return `
        <div class="space-y-6">
          <div class="card-surface p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div>
              <h3 class="font-display font-bold text-2xl uppercase tracking-wide">NCAA Division I Recruiting Pipeline</h3>
              <p class="text-xs text-[#8b95a5]">
                ${sim ? 'Modo simulación: los contactos y ofertas generados aquí están marcados como FICTICIOS.' : 'Modo real: lista neutral de referencia. Ningún entrenador ha contactado realmente hasta que tú lo registres.'}
              </p>
            </div>
          </div>

          <div class="card-surface p-5 overflow-x-auto">
            <table class="w-full text-left text-xs border-collapse">
              <thead>
                <tr class="border-b border-borderdark text-[#8b95a5] uppercase text-[10px]">
                  <th class="py-2 pr-3">Universidad</th>
                  <th class="py-2 pr-3">Conferencia</th>
                  <th class="py-2 pr-3">Nivel</th>
                  <th class="py-2 pr-3">Estado</th>
                  <th class="py-2 pr-3">Beca</th>
                  <th class="py-2">Fav</th>
                </tr>
              </thead>
              <tbody>
                ${list.map(r => `
                  <tr class="border-b border-borderdark/50 hover:bg-slatecard/40">
                    <td class="py-3 pr-3 font-semibold text-white">
                      ${r.school}
                      ${sim && r.status !== 'Not contacted' ? `<span class="ml-1.5 px-1.5 py-0.5 rounded bg-hoop/20 text-hoop text-[9px] font-bold">FICTICIO</span>` : ''}
                    </td>
                    <td class="py-3 pr-3 text-[#8b95a5]">${r.conference}</td>
                    <td class="py-3 pr-3">${r.tier}</td>
                    <td class="py-3 pr-3">
                      <select onchange="updateRecruitStatus('${r.id}', this.value)" class="px-2 py-1 text-[11px] bg-[#0d0f14] border border-borderdark rounded-lg">
                        ${RECRUITING_STATUSES.map(st => `<option value="${st}" ${r.status === st ? 'selected' : ''}>${st}</option>`).join('')}
                      </select>
                    </td>
                    <td class="py-3 pr-3 text-[#8b95a5]">${r.scholarship}</td>
                    <td class="py-3">
                      <button onclick="toggleRecruitFav('${r.id}')" class="text-base ${r.favorite ? 'text-hoop' : 'text-gray-600'}">★</button>
                    </td>
                  </tr>
                `).join('')}
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    function updateRecruitStatus(id, newStatus) {
      const list = isSim() ? getActiveSimSlot().recruiting : state.realData.recruiting;
      const item = list.find(r => r.id === id);
      if (item) {
        item.status = newStatus;
        saveState(true);
        showToast(`${item.school}: estado actualizado a ${newStatus}`, isSim() ? 'sim' : 'success');
        render();
      }
    }

    function toggleRecruitFav(id) {
      const list = isSim() ? getActiveSimSlot().recruiting : state.realData.recruiting;
      const item = list.find(r => r.id === id);
      if (item) {
        item.favorite = !item.favorite;
        saveState(true);
        render();
      }
    }

    // ==========================================
    // 6. CAREER SIMULATOR (Decision Engine)
    // ==========================================
    function viewSimulator() {
      if (!isSim()) {
        return `
          <div class="card-surface p-8 text-center space-y-4 max-w-xl mx-auto">
            <span class="px-3 py-1 rounded-full bg-hoop/20 text-hoop text-xs font-bold uppercase tracking-wider">Modo Simulación Requerido</span>
            <h3 class="font-display font-extrabold text-3xl uppercase">El Career Simulator está aislado</h3>
            <p class="text-sm text-[#8b95a5]">Para proteger la integridad de tus datos reales, el simulador de decisiones ficticias solo funciona en <strong>CAREER SIMULATION MODE</strong>.</p>
            <button onclick="switchMode('sim')" class="px-6 py-3 rounded-xl bg-hoop hover:bg-hoopbright text-black font-extrabold text-xs uppercase tracking-wider transition">Activar Career Simulation Mode</button>
          </div>
        `;
      }

      const slot = getActiveSimSlot();
      const ev = slot.currentEvent || SIM_EVENTS_DECK[0];

      return `
        <div class="space-y-6">
          <!-- Sim Control Bar -->
          <div class="card-2k rounded-2xl p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div>
              <div class="text-[10px] font-bold tracking-widest text-hoop uppercase">PARTIDA ACTIVA · SIMULACIÓN FICTICIA</div>
              <h2 class="font-display font-extrabold text-3xl uppercase text-white">${slot.name} — ${formatMonthES(slot.currentDate)}</h2>
            </div>
            <div class="flex flex-wrap items-center gap-3">
              <div class="px-3 py-1.5 rounded-lg bg-[#0d0f14] border border-borderdark text-xs">Fatiga: <strong class="${slot.fatigue > 60 ? 'text-red-400' : 'text-white'}">${slot.fatigue}%</strong></div>
              <div class="px-3 py-1.5 rounded-lg bg-[#0d0f14] border border-borderdark text-xs">Reputación: <strong class="text-hoop">${slot.reputation}</strong></div>
              <button onclick="advanceSimMonth(1)" class="px-4 py-2 rounded-xl bg-hoop hover:bg-hoopbright text-black text-xs font-extrabold uppercase tracking-wider transition">Avanzar 1 Mes →</button>
            </div>
          </div>

          <!-- Active Decision Card -->
          <div class="card-surface p-6 space-y-5 border-hoop/40">
            <div class="flex items-center justify-between">
              <span class="px-2.5 py-0.5 rounded bg-hoop/20 text-hoop text-[11px] font-bold uppercase tracking-wider">Evento / Decisión</span>
              <span class="text-xs text-[#8b95a5]">${formatMonthES(slot.currentDate)}</span>
            </div>
            <div class="space-y-2">
              <h3 class="font-display font-extrabold text-2xl sm:text-3xl text-white uppercase">${ev.title}</h3>
              <p class="text-sm text-gray-300 leading-relaxed max-w-3xl">${ev.context}</p>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 pt-2">
              ${ev.options.map((opt, idx) => `
                <button onclick="chooseSimOption(${idx})" class="text-left p-4 rounded-xl bg-[#0d0f14] hover:bg-[#191d28] border border-borderdark hover:border-hoop transition flex flex-col justify-between gap-3">
                  <div class="space-y-1.5">
                    <div class="font-semibold text-sm text-white">${opt.label}</div>
                    <div class="text-[11px] text-hoop">${opt.risk}</div>
                  </div>
                  <span class="text-[10px] font-bold uppercase tracking-widest text-[#8b95a5]">Elegir opción →</span>
                </button>
              `).join('')}
            </div>
          </div>

          <!-- History Log -->
          <div class="card-surface p-5 space-y-3">
            <h3 class="font-display font-bold text-xl uppercase tracking-wide">Historial de Decisiones Simuladas</h3>
            <div class="space-y-2 max-h-60 overflow-y-auto">
              ${slot.eventHistory.length === 0
                ? `<p class="text-xs text-[#8b95a5]">Toma tu primera decisión arriba para escribir la historia ficticia.</p>`
                : slot.eventHistory.slice().reverse().map(h => `
                  <div class="p-3 rounded-xl bg-[#0d0f14] border border-borderdark text-xs space-y-1">
                    <div class="flex justify-between"><strong class="text-white">${h.title}</strong><span class="text-hoop">${h.date}</span></div>
                    <div class="text-gray-300">Decisión: ${h.choice}</div>
                    <div class="text-[#8b95a5]">${h.outcome}</div>
                  </div>
                `).join('')}
            </div>
          </div>
        </div>
      `;
    }

    function chooseSimOption(idx) {
      const slot = getActiveSimSlot();
      const ev = slot.currentEvent || SIM_EVENTS_DECK[0];
      const opt = ev.options[idx];
      if (!opt) return;

      // Apply attribute deltas
      if (opt.effects.attrs) {
        Object.entries(opt.effects.attrs).forEach(([k, delta]) => {
          const prev = slot.attributes[k] || 50;
          const next = Math.max(0, Math.min(99, prev + delta));
          slot.attributes[k] = next;
          slot.progressionLog.push({ id: 'sl_' + Date.now() + k, date: slot.currentDate, attr: k, from: prev, to: next, reason: `Decisión simulada: ${opt.label}` });
        });
      }
      if (opt.effects.fatigue) slot.fatigue = Math.max(0, Math.min(100, slot.fatigue + opt.effects.fatigue));
      if (opt.effects.recruitBoost) slot.reputation = Math.min(100, slot.reputation + opt.effects.recruitBoost);
      if (opt.effects.newFictitiousContact) {
        const target = slot.recruiting.find(r => r.status === 'Not contacted');
        if (target) target.status = 'Evaluation';
      }

      slot.eventHistory.push({
        date: formatMonthES(slot.currentDate),
        title: ev.title,
        choice: opt.label,
        outcome: opt.outcome
      });

      // Pick next event
      const others = SIM_EVENTS_DECK.filter(e => e.id !== ev.id);
      slot.currentEvent = others[Math.floor(Math.random() * others.length)];

      saveState(true);
      showToast(opt.outcome, 'sim');
      render();
    }

    // ==========================================
    // 7. ACADEMICS (UAB Matemàtiques)
    // ==========================================
    function viewAcademics() {
      const totalCredits = state.realData.academics.reduce((s, a) => s + Number(a.credits), 0);
      const totalHours = state.realData.academics.reduce((s, a) => s + Number(a.studyHours || 0), 0);

      return `
        <div class="space-y-6">
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
            <div class="card-surface p-4"><div class="text-[11px] uppercase text-[#8b95a5]">Universidad</div><div class="font-display font-bold text-xl text-white mt-1">UAB · Matemàtiques</div></div>
            <div class="card-surface p-4"><div class="text-[11px] uppercase text-[#8b95a5]">Créditos activos</div><div class="font-display font-bold text-3xl text-realemerald mt-1">${totalCredits} ECTS</div></div>
            <div class="card-surface p-4"><div class="text-[11px] uppercase text-[#8b95a5]">Horas de estudio</div><div class="font-display font-bold text-3xl text-white mt-1">${totalHours} h</div></div>
          </div>

          <div class="card-surface p-5 overflow-x-auto space-y-4">
            <h3 class="font-display font-bold text-xl uppercase tracking-wide">Seguimiento de Asignaturas</h3>
            <table class="w-full text-left text-xs">
              <thead>
                <tr class="border-b border-borderdark text-[#8b95a5] uppercase text-[10px]">
                  <th class="py-2 pr-3">Asignatura</th>
                  <th class="py-2 pr-3">Créditos</th>
                  <th class="py-2 pr-3">Horas estudio</th>
                  <th class="py-2 pr-3">Nota</th>
                  <th class="py-2">Añadir horas</th>
                </tr>
              </thead>
              <tbody>
                ${state.realData.academics.map(a => `
                  <tr class="border-b border-borderdark/50">
                    <td class="py-3 pr-3 font-semibold text-white">${a.name}</td>
                    <td class="py-3 pr-3">${a.credits}</td>
                    <td class="py-3 pr-3 font-bold text-hoop">${a.studyHours} h</td>
                    <td class="py-3 pr-3">${a.grade || '—'}</td>
                    <td class="py-3">
                      <button onclick="addStudyHour('${a.id}')" class="px-2.5 py-1 rounded-lg bg-slatecard hover:bg-[#232734] border border-borderdark text-[11px] font-bold">+1h</button>
                    </td>
                  </tr>
                `).join('')}
              </tbody>
            </table>
          </div>
        </div>
      `;
    }

    function addStudyHour(id) {
      const a = state.realData.academics.find(x => x.id === id);
      if (a) { a.studyHours = Number(a.studyHours || 0) + 1; saveState(true); render(); }
    }

    // ==========================================
    // 8. FILM STUDY
    // ==========================================
    function viewFilmStudy() {
      return `
        <div class="space-y-6">
          <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
            <div class="card-surface p-5 space-y-4">
              <h3 class="font-display font-bold text-xl uppercase tracking-wide">Añadir Análisis Táctico</h3>
              <form onsubmit="handleAddFilm(event)" class="space-y-3 text-xs">
                <input type="text" name="player" required placeholder="Jugador (Ej. Shai / Davion Mitchell)" class="w-full px-3 py-2" />
                <input type="text" name="game" required placeholder="Partido o clip" class="w-full px-3 py-2" />
                <input type="text" name="pnr" placeholder="Lectura Pick-and-Roll" class="w-full px-3 py-2" />
                <input type="text" name="defense" placeholder="Cobertura defensiva" class="w-full px-3 py-2" />
                <textarea name="learnings" rows="3" required placeholder="Aprendizajes clave..." class="w-full px-3 py-2"></textarea>
                <button type="submit" class="w-full py-2.5 rounded-xl bg-hoop hover:bg-hoopbright text-black font-extrabold uppercase tracking-wider transition">Guardar en Biblioteca</button>
              </form>
            </div>

            <div class="lg:col-span-2 grid grid-cols-1 sm:grid-cols-2 gap-4">
              ${state.realData.filmStudy.map(f => `
                <div class="card-surface p-4 space-y-2">
                  <div class="flex items-center justify-between">
                    <span class="font-display font-bold text-lg text-white uppercase">${f.player}</span>
                    <span class="text-[10px] px-2 py-0.5 rounded bg-slatecard border border-borderdark text-hoop">FILM</span>
                  </div>
                  <div class="text-[11px] text-[#8b95a5]">${f.game}</div>
                  ${f.pnr ? `<div class="text-xs"><strong class="text-gray-200">PnR:</strong> <span class="text-[#8b95a5]">${f.pnr}</span></div>` : ''}
                  ${f.defense ? `<div class="text-xs"><strong class="text-gray-200">Defensa:</strong> <span class="text-[#8b95a5]">${f.defense}</span></div>` : ''}
                  <div class="p-2.5 rounded-lg bg-[#0d0f14] border border-borderdark text-xs text-gray-300 mt-1">${f.learnings}</div>
                </div>
              `).join('')}
            </div>
          </div>
        </div>
      `;
    }

    function handleAddFilm(e) {
      e.preventDefault();
      const fd = new FormData(e.target);
      state.realData.filmStudy.unshift({
        id: 'f_' + Date.now(),
        player: fd.get('player'),
        game: fd.get('game'),
        pnr: fd.get('pnr'),
        defense: fd.get('defense'),
        learnings: fd.get('learnings')
      });
      saveState(false);
      render();
    }

    // ==========================================
    // 9. PROFESSIONAL JOURNEY (Roadmap)
    // ==========================================
    function viewJourney() {
      return `
        <div class="space-y-6">
          <div class="card-surface p-6">
            <h3 class="font-display font-extrabold text-3xl uppercase tracking-wide text-white">España → NCAA D1 → G League → NBA</h3>
            <p class="text-xs text-[#8b95a5] mt-1">Hoja de ruta exigente y realista. Ninguna etapa está garantizada; depende del rendimiento real, elegibilidad y oportunidades.</p>
          </div>

          <div class="space-y-3">
            ${state.realData.milestones.map((m, i) => `
              <div class="card-surface p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div class="flex items-start gap-4">
                  <div class="w-9 h-9 rounded-xl bg-slatecard border border-borderdark flex items-center justify-center font-display font-bold text-lg text-hoop shrink-0">${i + 1}</div>
                  <div>
                    <div class="text-[11px] font-bold uppercase tracking-wider text-hoop">${m.stage}</div>
                    <div class="font-display font-bold text-xl text-white uppercase">${m.title}</div>
                    <p class="text-xs text-[#8b95a5] mt-0.5">${m.requirement}</p>
                  </div>
                </div>
                <span class="self-start sm:self-center px-3 py-1 rounded-full text-[11px] font-bold border ${m.status === 'En curso' ? 'bg-realemerald/20 text-realemerald border-realemerald/40' : 'bg-slatecard text-[#8b95a5] border-borderdark'}">${m.status}</span>
              </div>
            `).join('')}
          </div>
        </div>
      `;
    }

    // ==========================================
    // EXPORT / IMPORT / RESET
    // ==========================================
    function exportData() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `road-to-d1-backup-${new Date().toISOString().slice(0, 10)}.json`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('Backup JSON exportado correctamente', 'success');
    }

    function importData(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          const parsed = JSON.parse(e.target.result);
          if (!parsed.realData || !parsed.simData) throw new Error('Formato inválido');
          state = parsed;
          saveState(false);
          render();
        } catch (err) {
          showToast('Archivo JSON no válido', 'error');
        }
      };
      reader.readAsText(file);
    }

    function openResetModal() {
      const m = document.getElementById('reset-modal');
      m.classList.remove('hidden');
      m.classList.add('flex');
    }

    function closeResetModal() {
      const m = document.getElementById('reset-modal');
      m.classList.add('hidden');
      m.classList.remove('flex');
    }

    function confirmResetAll() {
      state = createDefaultState();
      saveState(false);
      closeResetModal();
      render();
      showToast('Todos los datos han sido reiniciados', 'info');
    }

    // Initial Render
    window.addEventListener('DOMContentLoaded', () => {
      render();
    });
  </script>
</body>
</html>
