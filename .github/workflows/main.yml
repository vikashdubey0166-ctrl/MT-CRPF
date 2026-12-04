```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#1e293b" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <title>GC AGT MT | CRPF Motor Transport Agartala</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.8.2/jspdf.plugin.autotable.min.js"></script>
  <style>
    * { font-family: 'Inter', sans-serif; -webkit-tap-highlight-color: transparent; }
    body { background-color: #f1f5f9; color: #0f172a; overflow-x: hidden; }
    /* Tactical CRPF Khaki / Olive / Navy Palette */
    .crpf-header { background: linear-gradient(135deg, #0f172a 0%, #1e3a2f 55%, #3f4e32 100%); }
    .crpf-khaki-badge { background-color: #c2b280; color: #1c1917; }
    .crpf-olive { background-color: #36452e; }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    @keyframes pulseRing {
      0% { transform: scale(0.8); opacity: 0.8; }
      100% { transform: scale(2.2); opacity: 0; }
    }
    .live-dot::before {
      content: ''; position: absolute; inset: 0; border-radius: 9999px;
      background-color: #22c55e; animation: pulseRing 1.6s cubic-bezier(0.215, 0.61, 0.355, 1) infinite;
    }
    @media print {
      .no-print { display: none !important; }
      body { background: #fff !important; }
    }
  </style>
</head>
<body class="pb-24 select-none">

  <!-- GLOBAL TOAST / NOTIFICATION BANNER -->
  <div id="toast-container" class="fixed top-3 left-3 right-3 z-[100] flex flex-col gap-2 pointer-events-none max-w-lg mx-auto"></div>

  <!-- LOADING OVERLAY -->
  <div id="app-loader" class="fixed inset-0 z-[90] crpf-header flex flex-col items-center justify-center text-white p-6">
    <div class="w-20 h-20 rounded-2xl bg-white/10 backdrop-blur border border-amber-400/40 flex items-center justify-center mb-4 shadow-2xl">
      <svg viewBox="0 0 100 100" class="w-14 h-14">
        <circle cx="50" cy="54" r="26" fill="none" stroke="#d4af37" stroke-width="4"/>
        <circle cx="50" cy="54" r="18" fill="none" stroke="#93c5fd" stroke-width="2"/>
        <path d="M25 22 L48 36 M75 22 L52 36" stroke="#f59e0b" stroke-width="3" stroke-linecap="round"/>
        <polygon points="22,20 35,16 32,27" fill="#f97316"/>
        <polygon points="78,20 65,16 68,27" fill="#16a34a"/>
        <rect x="24" y="83" width="52" height="10" rx="3" fill="#d4af37"/>
        <text x="50" y="90" font-size="6.5" font-weight="900" text-anchor="middle" fill="#0f172a">CRPF MT</text>
      </svg>
    </div>
    <h1 class="text-xl font-extrabold tracking-wider text-amber-300">GC AGT MT</h1>
    <p class="text-xs text-slate-300 mt-1 text-center">Motor Transport Platoon • GC CRPF Agartala</p>
    <div class="mt-6 flex items-center gap-2 text-xs text-emerald-300 bg-black/30 px-4 py-2 rounded-full border border-white/10">
      <i class="fa-solid fa-circle-notch fa-spin"></i>
      <span id="loader-status">Connecting Live Tactical Sync...</span>
    </div>
  </div>

  <!-- LOGIN VIEW -->
  <div id="login-view" class="hidden min-h-screen crpf-header flex flex-col justify-between p-5 text-white">
    <div class="pt-6 text-center max-w-md mx-auto w-full">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/20 border border-amber-400/40 text-amber-200 text-[11px] font-bold tracking-wider uppercase mb-4">
        <i class="fa-solid fa-shield-halved"></i> Group Centre Agartala • West Tripura
      </div>
      <div class="w-24 h-24 mx-auto rounded-3xl bg-gradient-to-br from-amber-400/20 to-emerald-500/20 border-2 border-amber-400/50 flex items-center justify-center shadow-2xl mb-4">
        <svg viewBox="0 0 100 100" class="w-16 h-16">
          <circle cx="50" cy="54" r="27" fill="none" stroke="#fbbf24" stroke-width="4.5"/>
          <circle cx="50" cy="54" r="17" fill="none" stroke="#60a5fa" stroke-width="2.5"/>
          <line x1="50" y1="37" x2="50" y2="71" stroke="#60a5fa" stroke-width="1.5"/>
          <line x1="33" y1="54" x2="67" y2="54" stroke="#60a5fa" stroke-width="1.5"/>
          <path d="M24 20 L48 35 M76 20 L52 35" stroke="#fbbf24" stroke-width="3.5" stroke-linecap="round"/>
          <polygon points="20,18 35,14 31,26" fill="#f97316"/>
          <polygon points="80,18 65,14 69,26" fill="#22c55e"/>
          <rect x="20" y="83" width="60" height="11" rx="4" fill="#fbbf24"/>
          <text x="50" y="91" font-size="7" font-weight="900" text-anchor="middle" fill="#0f172a">GC AGT MT</text>
        </svg>
      </div>
      <h1 class="text-2xl font-black tracking-tight text-white">GC AGT MT PORTAL</h1>
      <p class="text-xs text-slate-300 mt-1">CRPF Motor Transport Fleet, Duty & Parade Management</p>
    </div>

    <div class="bg-white text-slate-900 rounded-3xl p-6 shadow-2xl max-w-md mx-auto w-full my-6 border border-slate-200">
      <h2 class="text-lg font-extrabold text-slate-800 flex items-center gap-2">
        <i class="fa-solid fa-id-badge text-amber-600"></i> Personnel Login
      </h2>
      <p class="text-xs text-slate-500 mt-0.5 mb-5">Enter your CRPF Force Number & Password</p>

      <form id="login-form" class="space-y-4">
        <div>
          <label class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1.5">Force Number (User ID)</label>
          <div class="relative">
            <span class="absolute inset-y-0 left-0 pl-3.5 flex items-center text-slate-400">
              <i class="fa-solid fa-user-shield"></i>
            </span>
            <input type="text" id="login-forceno" required placeholder="e.g. 165060166"
              class="w-full pl-10 pr-4 py-3 bg-slate-50 border border-slate-300 rounded-xl text-sm font-bold text-slate-900 focus:ring-2 focus:ring-amber-500 focus:border-amber-500 outline-none" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1.5">Password</label>
          <div class="relative">
            <span class="absolute inset-y-0 left-0 pl-3.5 flex items-center text-slate-400">
              <i class="fa-solid fa-lock"></i>
            </span>
            <input type="password" id="login-password" required placeholder="Mt@[ForceNo]"
              class="w-full pl-10 pr-11 py-3 bg-slate-50 border border-slate-300 rounded-xl text-sm font-bold text-slate-900 focus:ring-2 focus:ring-amber-500 focus:border-amber-500 outline-none" />
            <button type="button" id="toggle-pwd-btn" class="absolute inset-y-0 right-0 pr-3.5 flex items-center text-slate-400 hover:text-slate-700">
              <i class="fa-solid fa-eye"></i>
            </button>
          </div>
        </div>

        <button type="submit" class="w-full py-3.5 rounded-xl bg-gradient-to-r from-slate-900 via-emerald-900 to-slate-900 text-amber-300 font-extrabold text-sm tracking-wide shadow-lg active:scale-[0.99] transition flex items-center justify-center gap-2">
          <i class="fa-solid fa-right-to-bracket"></i> SECURE LOGIN
        </button>
      </form>

      <!-- Quick Helper / Credential Guide -->
      <div class="mt-5 p-3.5 rounded-2xl bg-amber-50 border border-amber-200/80 text-xs text-slate-700 space-y-2">
        <div class="flex items-center justify-between">
          <span class="font-bold text-amber-900"><i class="fa-solid fa-circle-info mr-1"></i> Default Login Format:</span>
          <span class="font-mono bg-white px-2 py-0.5 rounded border border-amber-200 text-[11px] font-bold">Mt@[ForceNo]</span>
        </div>
        <div class="flex flex-wrap gap-2 pt-1">
          <button type="button" onclick="quickFillLogin('165060166')" class="flex-1 py-2 px-2.5 rounded-xl bg-slate-900 text-amber-300 font-bold text-[11px] flex items-center justify-center gap-1.5 shadow active:scale-95">
            <i class="fa-solid fa-crown"></i> Admin: Vikash Dubey
          </button>
          <button type="button" onclick="quickFillLogin('911262278')" class="flex-1 py-2 px-2.5 rounded-xl bg-emerald-800 text-white font-bold text-[11px] flex items-center justify-center gap-1.5 shadow active:scale-95">
            <i class="fa-solid fa-steering-wheel"></i> HC Debashish Deb
          </button>
        </div>
      </div>
    </div>

    <div class="text-center text-[11px] text-slate-400 pb-2">
      Motor Transport Platoon • GC CRPF Adarini, Agartala (Tripura West)
    </div>
  </div>

  <!-- MAIN APPLICATION SHELL -->
  <div id="main-app" class="hidden min-h-screen flex flex-col">

    <!-- STICKY TOP HEADER -->
    <header class="sticky top-0 z-40 crpf-header text-white shadow-lg no-print">
      <div class="max-w-4xl mx-auto px-4 py-3 flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-amber-400/20 border border-amber-400/50 flex items-center justify-center shrink-0">
            <i class="fa-solid fa-truck-monster text-amber-300 text-lg"></i>
          </div>
          <div>
            <div class="flex items-center gap-2">
              <h1 class="text-base font-black tracking-wide text-white leading-none">GC AGT MT</h1>
              <span class="relative flex h-2 w-2">
                <span class="live-dot relative inline-flex rounded-full h-2 w-2 bg-emerald-400"></span>
              </span>
              <span class="text-[10px] font-bold text-emerald-300 uppercase">Live</span>
            </div>
            <p id="header-user-info" class="text-[11px] text-amber-200/90 font-medium mt-0.5 truncate max-w-[190px] sm:max-w-xs">
              Loading User...
            </p>
          </div>
        </div>

        <div class="flex items-center gap-2">
          <!-- Notifications Bell -->
          <button onclick="openNotificationsModal()" class="relative p-2.5 rounded-xl bg-white/10 hover:bg-white/20 text-white transition">
            <i class="fa-solid fa-bell text-sm"></i>
            <span id="notif-badge" class="hidden absolute -top-1 -right-1 bg-rose-500 text-white text-[10px] font-black w-4 h-4 rounded-full flex items-center justify-center">0</span>
          </button>
          <!-- Admin / Account Settings -->
          <button onclick="openAccountModal()" class="p-2.5 rounded-xl bg-amber-400/20 border border-amber-400/40 text-amber-300 hover:bg-amber-400/30 transition">
            <i class="fa-solid fa-user-gear text-sm"></i>
          </button>
        </div>
      </div>

      <!-- SUB-NAV BAR FOR QUICK MODULES -->
      <div class="max-w-4xl mx-auto px-3 pb-2.5 flex items-center gap-1.5 overflow-x-auto no-scrollbar">
        <button onclick="switchTab('dashboard')" data-tab="dashboard" class="top-pill px-3 py-1.5 rounded-lg text-xs font-bold whitespace-nowrap bg-amber-400 text-slate-900">
          <i class="fa-solid fa-gauge-high mr-1"></i> Dashboard
        </button>
        <button onclick="switchTab('inout')" data-tab="inout" class="top-pill px-3 py-1.5 rounded-lg text-xs font-bold whitespace-nowrap bg-white/10 text-slate-200">
          <i class="fa-solid fa-right-left mr-1"></i> Veh IN/OUT
        </button>
        <button onclick="switchTab('duty')" data-tab="duty" class="top-pill px-3 py-1.5 rounded-lg text-xs font-bold whitespace-nowrap bg-white/10 text-slate-200">
          <i class="fa-solid fa-clipboard-list mr-1"></i> Duty Roster
        </button>
        <button onclick="switchTab('vehicles')" data-tab="vehicles" class="top-pill px-3 py-1.5 rounded-lg text-xs font-bold whitespace-nowrap bg-white/10 text-slate-200">
          <i class="fa-solid fa-truck mr-1"></i> Vehicles (42)
        </button>
        <button onclick="switchTab('personnel')" data-tab="personnel" class="top-pill px-3 py-1.5 rounded-lg text-xs font-bold whitespace-nowrap bg-white/10 text-slate-200">
          <i class="fa-solid fa-users mr-1"></i> Personnel (49)
        </button>
        <button onclick="switchTab('attachments')" data-tab="attachments" class="top-pill px-3 py-1.5 rounded-lg text-xs font-bold whitespace-nowrap bg-white/10 text-slate-200">
          <i class="fa-solid fa-paperclip mr-1"></i> Attachments
        </button>
        <button onclick="switchTab('documents')" data-tab="documents" class="top-pill px-3 py-1.5 rounded-lg text-xs font-bold whitespace-nowrap bg-white/10 text-slate-200">
          <i class="fa-solid fa-file-shield mr-1"></i> Orders & Docs
        </button>
      </div>
    </header>

    <!-- MAIN CONTENT CONTAINER -->
    <main class="flex-1 max-w-4xl w-full mx-auto p-3.5 sm:p-5 space-y-5">

      <!-- ==================== 1. DASHBOARD TAB ==================== -->
      <section id="tab-dashboard" class="tab-section space-y-5">
        <!-- Welcome & Quick Actions Banner -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <div class="flex items-center gap-2">
              <span id="role-badge" class="px-2.5 py-0.5 rounded-md text-[10px] font-extrabold uppercase bg-slate-800 text-amber-300">PERSONNEL</span>
              <span id="today-date-label" class="text-xs font-semibold text-slate-500"></span>
            </div>
            <h2 id="welcome-title" class="text-base sm:text-lg font-extrabold text-slate-900 mt-1">MT Platoon Parade & Fleet State</h2>
          </div>
          <div class="flex items-center gap-2">
            <button onclick="exportParadePDF()" class="flex-1 sm:flex-none px-3 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold flex items-center justify-center gap-1.5 shadow-sm active:scale-95">
              <i class="fa-solid fa-file-pdf"></i> Parade PDF
            </button>
            <button onclick="shareParadeWhatsApp()" class="flex-1 sm:flex-none px-3 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold flex items-center justify-center gap-1.5 shadow-sm active:scale-95">
              <i class="fa-brands fa-whatsapp text-sm"></i> Share WA
            </button>
          </div>
        </div>

        <!-- CRPF PERSONNEL PARADE STATE CARDS -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200">
          <div class="flex items-center justify-between mb-3">
            <h3 class="text-xs font-black uppercase tracking-wider text-slate-700 flex items-center gap-1.5">
              <i class="fa-solid fa-people-group text-emerald-700"></i> CRPF MT Personnel Parade State
            </h3>
            <span id="dash-pers-total-pill" class="text-xs font-extrabold px-2.5 py-0.5 rounded-full bg-slate-100 text-slate-800">Total: 49</span>
          </div>
          <div class="grid grid-cols-3 sm:grid-cols-6 gap-2.5">
            <button onclick="filterPersonnelFromDash('ALL')" class="p-3 rounded-xl bg-slate-900 text-white text-left active:scale-95 transition">
              <p class="text-[10px] font-bold text-slate-300 uppercase">Posted</p>
              <p id="stat-p-total" class="text-xl font-black text-amber-300 mt-0.5">49</p>
            </button>
            <button onclick="filterPersonnelFromDash('Present')" class="p-3 rounded-xl bg-emerald-50 border border-emerald-200 text-left active:scale-95 transition">
              <p class="text-[10px] font-bold text-emerald-800 uppercase">Present</p>
              <p id="stat-p-present" class="text-xl font-black text-emerald-700 mt-0.5">0</p>
            </button>
            <button onclick="filterPersonnelFromDash('On Duty')" class="p-3 rounded-xl bg-sky-50 border border-sky-200 text-left active:scale-95 transition">
              <p class="text-[10px] font-bold text-sky-800 uppercase">On Duty</p>
              <p id="stat-p-duty" class="text-xl font-black text-sky-700 mt-0.5">0</p>
            </button>
            <button onclick="filterPersonnelFromDash('Leave')" class="p-3 rounded-xl bg-amber-50 border border-amber-200 text-left active:scale-95 transition">
              <p class="text-[10px] font-bold text-amber-800 uppercase">On Leave</p>
              <p id="stat-p-leave" class="text-xl font-black text-amber-700 mt-0.5">0</p>
            </button>
            <button onclick="filterPersonnelFromDash('Attach Duty')" class="p-3 rounded-xl bg-purple-50 border border-purple-200 text-left active:scale-95 transition">
              <p class="text-[10px] font-bold text-purple-800 uppercase">Attached</p>
              <p id="stat-p-attach" class="text-xl font-black text-purple-700 mt-0.5">0</p>
            </button>
            <button onclick="filterPersonnelFromDash('Course')" class="p-3 rounded-xl bg-indigo-50 border border-indigo-200 text-left active:scale-95 transition">
              <p class="text-[10px] font-bold text-indigo-800 uppercase">Course</p>
              <p id="stat-p-course" class="text-xl font-black text-indigo-700 mt-0.5">0</p>
            </button>
          </div>
        </div>

        <!-- CRPF FLEET / VEHICLE STATE CARDS -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200">
          <div class="flex items-center justify-between mb-3">
            <h3 class="text-xs font-black uppercase tracking-wider text-slate-700 flex items-center gap-1.5">
              <i class="fa-solid fa-truck-front text-amber-700"></i> MT Fleet Operational State
            </h3>
            <span id="dash-veh-total-pill" class="text-xs font-extrabold px-2.5 py-0.5 rounded-full bg-slate-100 text-slate-800">Fleet: 42</span>
          </div>
          <div class="grid grid-cols-3 sm:grid-cols-6 gap-2.5">
            <button onclick="filterVehiclesFromDash('ALL')" class="p-3 rounded-xl bg-slate-800 text-white text-left active:scale-95 transition">
              <p class="text-[10px] font-bold text-slate-300 uppercase">Total Veh</p>
              <p id="stat-v-total" class="text-xl font-black text-amber-300 mt-0.5">42</p>
            </button>
            <button onclick="filterVehiclesFromDash('On Road / Available')" class="p-3 rounded-xl bg-emerald-50 border border-emerald-200 text-left active:scale-95 transition">
              <p class="text-[10px] font-bold text-emerald-800 uppercase">On Road</p>
              <p id="stat-v-onroad" class="text-xl font-black text-emerald-700 mt-0.5">0</p>
            </button>
            <button onclick="filterVehiclesFromDash('On Duty / Out')" class="p-3 rounded-xl bg-blue-50 border border-blue-200 text-left active:scale-95 transition">
              <p class="text-[10px] font-bold text-blue-800 uppercase">Out / Duty</p>
              <p id="stat-v-out" class="text-xl font-black text-blue-700 mt-0.5">0</p>
            </button>
            <button onclick="filterVehiclesFromDash('Off-Road')" class="p-3 rounded-xl bg-rose-50 border border-rose-200 text-left active:scale-95 transition">
              <p class="text-[10px] font-bold text-rose-800 uppercase">Off-Road</p>
              <p id="stat-v-offroad" class="text-xl font-black text-rose-700 mt-0.5">0</p>
            </button>
            <button onclick="filterVehiclesFromDash('Under CBP')" class="p-3 rounded-xl bg-orange-50 border border-orange-200 text-left active:scale-95 transition">
              <p class="text-[10px] font-bold text-orange-800 uppercase">Under CBP</p>
              <p id="stat-v-cbp" class="text-xl font-black text-orange-700 mt-0.5">0</p>
            </button>
            <button onclick="filterVehiclesFromDash('Attached')" class="p-3 rounded-xl bg-purple-50 border border-purple-200 text-left active:scale-95 transition">
              <p class="text-[10px] font-bold text-purple-800 uppercase">Attached</p>
              <p id="stat-v-attach" class="text-xl font-black text-purple-700 mt-0.5">0</p>
            </button>
          </div>
        </div>

        <!-- QUICK TACTICAL ACTION TILES -->
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
          <button onclick="switchTab('inout')" class="bg-gradient-to-br from-blue-600 to-blue-800 text-white p-4 rounded-2xl shadow-md text-left active:scale-95 transition">
            <i class="fa-solid fa-car-side text-2xl text-blue-200 mb-2"></i>
            <p class="text-sm font-extrabold">Vehicle IN / OUT</p>
            <p class="text-[11px] text-blue-100 mt-0.5">Log Gate Movement</p>
          </button>
          <button onclick="switchTab('duty')" class="bg-gradient-to-br from-emerald-700 to-emerald-900 text-white p-4 rounded-2xl shadow-md text-left active:scale-95 transition">
            <i class="fa-solid fa-shield-halved text-2xl text-emerald-200 mb-2"></i>
            <p class="text-sm font-extrabold">Guard & Park Duty</p>
            <p class="text-[11px] text-emerald-100 mt-0.5">Petrol Pump & MT Park</p>
          </button>
          <button onclick="switchTab('attachments')" class="bg-gradient-to-br from-purple-700 to-purple-900 text-white p-4 rounded-2xl shadow-md text-left active:scale-95 transition">
            <i class="fa-solid fa-right-left text-2xl text-purple-200 mb-2"></i>
            <p class="text-sm font-extrabold">Attachments</p>
            <p class="text-[11px] text-purple-100 mt-0.5">GC AGT ↔ Other Offices</p>
          </button>
          <button onclick="switchTab('documents')" class="bg-gradient-to-br from-amber-600 to-amber-800 text-white p-4 rounded-2xl shadow-md text-left active:scale-95 transition">
            <i class="fa-solid fa-bullhorn text-2xl text-amber-200 mb-2"></i>
            <p class="text-sm font-extrabold">Orders & Circulars</p>
            <p class="text-[11px] text-amber-100 mt-0.5">MT Notices & Docs</p>
          </button>
        </div>

        <!-- LIVE VEHICLES CURRENTLY OUT -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200">
          <div class="flex items-center justify-between mb-3">
            <h3 class="text-xs font-black uppercase tracking-wider text-slate-700 flex items-center gap-1.5">
              <i class="fa-solid fa-route text-blue-600"></i> Vehicles Currently OUT on Duty
            </h3>
            <button onclick="switchTab('inout')" class="text-xs font-bold text-blue-600">View Logbook →</button>
          </div>
          <div id="dash-active-out-list" class="space-y-2.5"></div>
        </div>

        <!-- LIVE ACTIVITY & REAL-TIME UPDATES FEED -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200">
          <div class="flex items-center justify-between mb-3">
            <h3 class="text-xs font-black uppercase tracking-wider text-slate-700 flex items-center gap-1.5">
              <i class="fa-solid fa-tower-broadcast text-rose-600"></i> Live Broadcast & Activity Log
            </h3>
            <span class="text-[10px] font-bold text-emerald-700 bg-emerald-50 px-2 py-0.5 rounded-full">Real-Time Sync</span>
          </div>
          <div id="dash-live-feed" class="space-y-2 max-h-60 overflow-y-auto"></div>
        </div>
      </section>

      <!-- ==================== 2. VEHICLE IN/OUT LOGBOOK TAB ==================== -->
      <section id="tab-inout" class="tab-section hidden space-y-4">
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <div>
              <h2 class="text-base font-extrabold text-slate-900 flex items-center gap-2">
                <i class="fa-solid fa-right-left text-blue-600"></i> Vehicle Gate IN / OUT Register
              </h2>
              <p class="text-xs text-slate-500">Strict Lock: Only the Driver who marks OUT or Admin can mark IN</p>
            </div>
            <div class="flex items-center gap-2">
              <button onclick="exportInOutPDF()" class="px-3 py-2 rounded-xl bg-rose-600 text-white text-xs font-bold flex items-center gap-1.5 shadow-sm">
                <i class="fa-solid fa-file-pdf"></i> PDF
              </button>
              <button onclick="shareInOutWhatsApp()" class="px-3 py-2 rounded-xl bg-emerald-600 text-white text-xs font-bold flex items-center gap-1.5 shadow-sm">
                <i class="fa-brands fa-whatsapp"></i> Share
              </button>
            </div>
          </div>

          <!-- MARK VEHICLE OUT FORM -->
          <form id="veh-out-form" class="bg-slate-50 p-3.5 rounded-xl border border-slate-200 space-y-3">
            <div class="flex items-center justify-between">
              <span class="text-xs font-black uppercase text-blue-800"><i class="fa-solid fa-arrow-up-from-bracket mr-1"></i> Dispatch / Mark Vehicle OUT</span>
              <span id="out-driver-tag" class="text-[11px] font-bold text-slate-600 bg-white px-2 py-0.5 rounded border"></span>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-[11px] font-bold text-slate-700 mb-1">Select Available Vehicle *</label>
                <select id="out-vehicle-select" required class="w-full p-2.5 bg-white border border-slate-300 rounded-xl text-xs font-bold text-slate-900">
                  <option value="">-- Choose Available Vehicle --</option>
                </select>
              </div>
              <div id="admin-driver-override-wrap" class="hidden">
                <label class="block text-[11px] font-bold text-amber-800 mb-1">Assign Driver (Admin Override)</label>
                <select id="out-driver-select" class="w-full p-2.5 bg-amber-50 border border-amber-300 rounded-xl text-xs font-bold text-slate-900"></select>
              </div>
              <div>
                <label class="block text-[11px] font-bold text-slate-700 mb-1">Destination / Duty Purpose *</label>
                <input type="text" id="out-purpose" required placeholder="e.g. Airport Duty / DIG Office / Ration" class="w-full p-2.5 bg-white border border-slate-300 rounded-xl text-xs font-semibold" />
              </div>
              <div>
                <label class="block text-[11px] font-bold text-slate-700 mb-1">Opening Odometer (KM) *</label>
                <input type="number" id="out-km" required placeholder="e.g. 45210" class="w-full p-2.5 bg-white border border-slate-300 rounded-xl text-xs font-semibold" />
              </div>
            </div>
            <button type="submit" class="w-full py-3 rounded-xl bg-blue-700 hover:bg-blue-800 text-white font-extrabold text-xs tracking-wide shadow active:scale-[0.99] transition">
              <i class="fa-solid fa-play mr-1"></i> MARK VEHICLE OUT (CAPTURE LIVE TIME)
            </button>
          </form>
        </div>

        <!-- CURRENTLY OUT VEHICLES (ACTIONABLE IN) -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200">
          <h3 class="text-xs font-black uppercase tracking-wider text-rose-700 mb-3 flex items-center gap-1.5">
            <i class="fa-solid fa-clock-rotate-left"></i> Currently OUT Vehicles (Pending Return / IN)
          </h3>
          <div id="inout-active-list" class="space-y-3"></div>
        </div>

        <!-- DATE-WISE IN/OUT ARCHIVE -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <h3 class="text-xs font-black uppercase tracking-wider text-slate-800 flex items-center gap-1.5">
              <i class="fa-solid fa-calendar-days text-emerald-700"></i> Date-Wise IN/OUT Storage History
            </h3>
            <div class="flex items-center gap-2">
              <input type="date" id="inout-date-filter" class="px-3 py-1.5 rounded-xl border border-slate-300 text-xs font-bold bg-slate-50" />
              <button onclick="clearInOutDateFilter()" class="px-2.5 py-1.5 rounded-xl bg-slate-200 text-slate-700 text-xs font-bold">All Dates</button>
            </div>
          </div>
          <div id="inout-history-list" class="space-y-2.5"></div>
        </div>
      </section>

      <!-- ==================== 3. GUARD & MT PARK DUTY ROSTER TAB ==================== -->
      <section id="tab-duty" class="tab-section hidden space-y-4">
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h2 class="text-base font-extrabold text-slate-900">Official CRPF Guard & MT Park Duty</h2>
              <p class="text-xs text-slate-500">Date-wise Duty Storage • Admin Editable</p>
            </div>
            <div class="flex items-center gap-2">
              <button onclick="exportDutyPDF()" class="px-3 py-2 rounded-xl bg-rose-600 text-white text-xs font-bold flex items-center gap-1.5 shadow-sm">
                <i class="fa-solid fa-file-pdf"></i> Duty PDF
              </button>
              <button onclick="shareDutyWhatsApp()" class="px-3 py-2 rounded-xl bg-emerald-600 text-white text-xs font-bold flex items-center gap-1.5 shadow-sm">
                <i class="fa-brands fa-whatsapp"></i> Share WA
              </button>
            </div>
          </div>

          <!-- Date Selector -->
          <div class="flex flex-wrap items-center gap-2 bg-slate-100 p-3 rounded-xl">
            <label class="text-xs font-extrabold text-slate-700"><i class="fa-solid fa-calendar-check mr-1 text-emerald-700"></i> Duty Date:</label>
            <input type="date" id="duty-date-picker" class="px-3 py-1.5 rounded-lg border border-slate-300 bg-white text-xs font-bold text-slate-900" />
            <span id="duty-next-date-label" class="text-xs font-bold text-slate-600"></span>
          </div>

          <!-- OFFICIAL CRPF DUTY ROSTER PREVIEW / EDITOR CARD -->
          <div id="duty-roster-sheet" class="border-2 border-slate-800 rounded-xl p-4 bg-white space-y-4">
            <!-- Header matching CRPF document -->
            <div class="text-center border-b-2 border-slate-800 pb-3">
              <p class="text-xs sm:text-sm font-black tracking-wide uppercase underline text-slate-900">
                PETROL PUMP GUARD DUTY GC CRPF ADARINI AGARTALA (TRIPURA WEST)
              </p>
              <div class="my-2 flex justify-center">
                <svg viewBox="0 0 100 100" class="w-12 h-12">
                  <circle cx="50" cy="54" r="26" fill="none" stroke="#92400e" stroke-width="4"/>
                  <circle cx="50" cy="54" r="17" fill="none" stroke="#1e3a8a" stroke-width="2.5"/>
                  <path d="M24 20 L48 35 M76 20 L52 35" stroke="#92400e" stroke-width="3"/>
                  <polygon points="20,18 35,14 31,26" fill="#ea580c"/>
                  <polygon points="80,18 65,14 69,26" fill="#15803d"/>
                  <rect x="18" y="83" width="64" height="11" rx="3" fill="#fef3c7" stroke="#92400e" stroke-width="1.5"/>
                  <text x="50" y="91" font-size="6.2" font-weight="900" text-anchor="middle" fill="#0f172a">CRPF INDIA</text>
                </svg>
              </div>
              <p id="roster-date-header" class="text-xs font-extrabold uppercase text-slate-800">
                AS ON DATE 20/07/2026 TO 21/07/2026
              </p>
            </div>

            <!-- TABLE 1: PETROL PUMP GUARD DUTY -->
            <div class="overflow-x-auto">
              <table class="w-full border-collapse border border-slate-800 text-xs">
                <thead>
                  <tr class="bg-slate-100 text-slate-900 font-extrabold">
                    <th class="border border-slate-800 px-2 py-1.5 text-center w-12">SR NO.</th>
                    <th class="border border-slate-800 px-2 py-1.5 text-left">FORCE NO.</th>
                    <th class="border border-slate-800 px-2 py-1.5 text-left">RANK</th>
                    <th class="border border-slate-800 px-2 py-1.5 text-left">NAME</th>
                    <th class="border border-slate-800 px-2 py-1.5 text-center">DUTY</th>
                  </tr>
                </thead>
                <tbody id="guard-duty-tbody"></tbody>
              </table>
              <div class="mt-1.5 flex items-center justify-center gap-2 text-xs font-black text-slate-900">
                <span>TIME -</span>
                <input type="text" id="guard-duty-time" value="18:00 TO 06:00" class="duty-editable text-center font-black border-b border-slate-400 px-2 py-0.5 bg-transparent w-40" />
              </div>
            </div>

            <!-- TABLE 2: MT PARK DUTY -->
            <div class="pt-2">
              <h4 class="text-center text-xs font-black uppercase underline text-slate-900 mb-2">MT PARK DUTY</h4>
              <div class="overflow-x-auto">
                <table class="w-full border-collapse border border-slate-800 text-xs">
                  <thead>
                    <tr class="bg-slate-100 text-slate-900 font-extrabold">
                      <th class="border border-slate-800 px-2 py-1.5 text-center w-12">SR. NO.</th>
                      <th class="border border-slate-800 px-2 py-1.5 text-left">FORCE NO.</th>
                      <th class="border border-slate-800 px-2 py-1.5 text-left">RANK</th>
                      <th class="border border-slate-800 px-2 py-1.5 text-left">NAME</th>
                      <th class="border border-slate-800 px-2 py-1.5 text-center">TIME</th>
                    </tr>
                  </thead>
                  <tbody id="park-duty-tbody"></tbody>
                </table>
              </div>
            </div>

            <!-- TABLE 3: SPECIAL / ESCORT / CONVOY DUTY -->
            <div class="pt-2">
              <div class="flex items-center justify-between mb-1.5">
                <h4 class="text-xs font-black uppercase underline text-slate-900">OTHER / ESCORT / SPECIAL DUTY</h4>
                <button type="button" onclick="addExtraDutyRow()" class="admin-only-btn hidden px-2.5 py-1 rounded-lg bg-slate-800 text-amber-300 text-[11px] font-bold">
                  + Add Duty Row
                </button>
              </div>
              <div class="overflow-x-auto">
                <table class="w-full border-collapse border border-slate-800 text-xs">
                  <thead>
                    <tr class="bg-slate-100 text-slate-900 font-extrabold">
                      <th class="border border-slate-800 px-2 py-1.5 text-center w-10">#</th>
                      <th class="border border-slate-800 px-2 py-1.5 text-left">PERSONNEL (FORCE NO / RANK / NAME)</th>
                      <th class="border border-slate-800 px-2 py-1.5 text-left">DUTY / VEHICLE / TIME</th>
                      <th class="border border-slate-800 px-2 py-1.5 text-center admin-only-col hidden">DEL</th>
                    </tr>
                  </thead>
                  <tbody id="extra-duty-tbody"></tbody>
                </table>
              </div>
            </div>

            <!-- Signature Block -->
            <div class="pt-6 flex justify-end">
              <div class="text-center">
                <p class="font-serif italic text-blue-900 text-sm font-bold">Sd/-</p>
                <input type="text" id="duty-signatory-rank" value="MT/HC" class="duty-editable text-center text-xs font-black uppercase block mx-auto bg-transparent" />
                <input type="text" id="duty-signatory-name" value="DEBASHISH DEB" class="duty-editable text-center text-xs font-black uppercase block mx-auto bg-transparent" />
              </div>
            </div>
          </div>

          <!-- SAVE DUTY BUTTON (ADMIN ONLY) -->
          <div id="admin-save-duty-bar" class="hidden">
            <button onclick="saveDutyRoster()" class="w-full py-3.5 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white font-extrabold text-xs tracking-wide shadow-lg flex items-center justify-center gap-2">
              <i class="fa-solid fa-cloud-arrow-up"></i> PUBLISH & BROADCAST DUTY ROSTER LIVE TO ALL MOBILE DEVICES
            </button>
          </div>
        </div>
      </section>

      <!-- ==================== 4. VEHICLES FLEET TAB ==================== -->
      <section id="tab-vehicles" class="tab-section hidden space-y-4">
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h2 class="text-base font-extrabold text-slate-900">MT Fleet Directory (42 Vehicles)</h2>
              <p class="text-xs text-slate-500">Tap any Registration No. for full details & history</p>
            </div>
            <div class="flex items-center gap-2">
              <button onclick="openAddVehicleModal()" class="admin-only-btn hidden px-3 py-2 rounded-xl bg-slate-900 text-amber-300 text-xs font-bold flex items-center gap-1.5 shadow">
                <i class="fa-solid fa-plus"></i> Add Vehicle
              </button>
              <button onclick="exportVehiclesPDF()" class="px-3 py-2 rounded-xl bg-rose-600 text-white text-xs font-bold flex items-center gap-1">
                <i class="fa-solid fa-file-pdf"></i> PDF
              </button>
              <button onclick="shareVehiclesWhatsApp()" class="px-3 py-2 rounded-xl bg-emerald-600 text-white text-xs font-bold flex items-center gap-1">
                <i class="fa-brands fa-whatsapp"></i> WA
              </button>
            </div>
          </div>

          <div class="flex flex-col sm:flex-row gap-2">
            <input type="text" id="veh-search" oninput="renderVehiclesList()" placeholder="Search Reg No (e.g. AS01, TR01, BUS, SAFARI)..."
              class="flex-1 px-3.5 py-2.5 bg-slate-50 border border-slate-300 rounded-xl text-xs font-semibold outline-none focus:ring-2 focus:ring-amber-500" />
            <select id="veh-status-filter" onchange="renderVehiclesList()" class="px-3 py-2.5 bg-slate-50 border border-slate-300 rounded-xl text-xs font-bold">
              <option value="ALL">All Statuses</option>
              <option value="On Road / Available">On Road / Available</option>
              <option value="On Duty / Out">On Duty / Out</option>
              <option value="Off-Road">Off-Road</option>
              <option value="Under CBP">Under CBP</option>
              <option value="Attached">Attached (Out / In)</option>
            </select>
          </div>
        </div>

        <div id="vehicles-grid" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
      </section>

      <!-- ==================== 5. PERSONNEL NOMINAL ROLL TAB ==================== -->
      <section id="tab-personnel" class="tab-section hidden space-y-4">
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h2 class="text-base font-extrabold text-slate-900">MT Nominal Roll (49 Personnel)</h2>
              <p class="text-xs text-slate-500">Tap any Name for Profile, Photo, License & Status</p>
            </div>
            <div class="flex items-center gap-2">
              <button onclick="openAddPersonnelModal()" class="admin-only-btn hidden px-3 py-2 rounded-xl bg-slate-900 text-amber-300 text-xs font-bold flex items-center gap-1.5 shadow">
                <i class="fa-solid fa-user-plus"></i> Add Personnel
              </button>
              <button onclick="exportPersonnelPDF()" class="px-3 py-2 rounded-xl bg-rose-600 text-white text-xs font-bold flex items-center gap-1">
                <i class="fa-solid fa-file-pdf"></i> PDF
              </button>
              <button onclick="sharePersonnelWhatsApp()" class="px-3 py-2 rounded-xl bg-emerald-600 text-white text-xs font-bold flex items-center gap-1">
                <i class="fa-brands fa-whatsapp"></i> WA
              </button>
            </div>
          </div>

          <div class="flex flex-col sm:flex-row gap-2">
            <input type="text" id="pers-search" oninput="renderPersonnelList()" placeholder="Search Name, Force No, Rank (HC/DVR, CT/DVR, MMV)..."
              class="flex-1 px-3.5 py-2.5 bg-slate-50 border border-slate-300 rounded-xl text-xs font-semibold outline-none focus:ring-2 focus:ring-amber-500" />
            <select id="pers-status-filter" onchange="renderPersonnelList()" class="px-3 py-2.5 bg-slate-50 border border-slate-300 rounded-xl text-xs font-bold">
              <option value="ALL">All Statuses</option>
              <option value="Present">Present</option>
              <option value="On Duty">On Duty</option>
              <option value="Leave">On Leave</option>
              <option value="Attach Duty">Attach Duty</option>
              <option value="Course">On Course</option>
              <option value="Medical/Rest">Medical/Rest</option>
            </select>
          </div>
        </div>

        <div id="personnel-list" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
      </section>

      <!-- ==================== 6. ATTACHMENTS MANAGER TAB ==================== -->
      <section id="tab-attachments" class="tab-section hidden space-y-4">
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200 flex flex-wrap items-center justify-between gap-2">
          <div>
            <h2 class="text-base font-extrabold text-slate-900">Attachment Movement Register</h2>
            <p class="text-xs text-slate-500">GC Agartala ↔ Other Offices / Units (Personnel & Vehicles)</p>
          </div>
          <div class="flex items-center gap-2">
            <button onclick="openAttachmentModal()" class="admin-only-btn hidden px-3 py-2 rounded-xl bg-purple-700 text-white text-xs font-bold flex items-center gap-1.5 shadow">
              <i class="fa-solid fa-plus"></i> Manage Attachment
            </button>
            <button onclick="exportAttachmentsPDF()" class="px-3 py-2 rounded-xl bg-rose-600 text-white text-xs font-bold flex items-center gap-1">
              <i class="fa-solid fa-file-pdf"></i> PDF
            </button>
            <button onclick="shareAttachmentsWhatsApp()" class="px-3 py-2 rounded-xl bg-emerald-600 text-white text-xs font-bold flex items-center gap-1">
              <i class="fa-brands fa-whatsapp"></i> WA
            </button>
          </div>
        </div>

        <!-- Attached Personnel Section -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200 space-y-3">
          <h3 class="text-xs font-black uppercase tracking-wider text-purple-800 flex items-center gap-1.5">
            <i class="fa-solid fa-user-tag"></i> Attached Personnel (Out from GC AGT / In from Other Office)
          </h3>
          <div id="attached-personnel-list" class="space-y-2.5"></div>
        </div>

        <!-- Attached Vehicles Section -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200 space-y-3">
          <h3 class="text-xs font-black uppercase tracking-wider text-indigo-800 flex items-center gap-1.5">
            <i class="fa-solid fa-truck-moving"></i> Attached Vehicles (Out from GC AGT / In from Other Office)
          </h3>
          <div id="attached-vehicles-list" class="space-y-2.5"></div>
        </div>
      </section>

      <!-- ==================== 7. DOCUMENTS & OFFICIAL ORDERS TAB ==================== -->
      <section id="tab-documents" class="tab-section hidden space-y-4">
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200 flex flex-wrap items-center justify-between gap-2">
          <div>
            <h2 class="text-base font-extrabold text-slate-900">MT Official Orders, Circulars & Docs</h2>
            <p class="text-xs text-slate-500">Uploaded by Admin • Instantly accessible to all personnel</p>
          </div>
          <button onclick="openUploadDocModal()" class="admin-only-btn hidden px-3.5 py-2 rounded-xl bg-amber-600 text-white text-xs font-bold flex items-center gap-1.5 shadow">
            <i class="fa-solid fa-cloud-arrow-up"></i> Upload Order / Doc
          </button>
        </div>

        <div id="documents-list" class="space-y-3"></div>
      </section>

    </main>

    <!-- BOTTOM MOBILE NAVIGATION BAR -->
    <nav class="fixed bottom-0 inset-x-0 z-40 bg-white border-t border-slate-200 shadow-2xl no-print">
      <div class="max-w-4xl mx-auto grid grid-cols-5 py-1.5">
        <button onclick="switchTab('dashboard')" data-nav="dashboard" class="bottom-nav flex flex-col items-center justify-center py-1 text-amber-600">
          <i class="fa-solid fa-house text-base"></i>
          <span class="text-[10px] font-extrabold mt-0.5">Home</span>
        </button>
        <button onclick="switchTab('inout')" data-nav="inout" class="bottom-nav flex flex-col items-center justify-center py-1 text-slate-500">
          <i class="fa-solid fa-right-left text-base"></i>
          <span class="text-[10px] font-bold mt-0.5">IN/OUT</span>
        </button>
        <button onclick="switchTab('duty')" data-nav="duty" class="bottom-nav flex flex-col items-center justify-center py-1 text-slate-500">
          <i class="fa-solid fa-clipboard-check text-base"></i>
          <span class="text-[10px] font-bold mt-0.5">Duty</span>
        </button>
        <button onclick="switchTab('vehicles')" data-nav="vehicles" class="bottom-nav flex flex-col items-center justify-center py-1 text-slate-500">
          <i class="fa-solid fa-truck text-base"></i>
          <span class="text-[10px] font-bold mt-0.5">Fleet</span>
        </button>
        <button onclick="switchTab('personnel')" data-nav="personnel" class="bottom-nav flex flex-col items-center justify-center py-1 text-slate-500">
          <i class="fa-solid fa-users text-base"></i>
          <span class="text-[10px] font-bold mt-0.5">Staff</span>
        </button>
      </div>
    </nav>
  </div>

  <!-- ==================== MODALS ==================== -->

  <!-- GENERIC MODAL BACKDROP -->
  <div id="modal-backdrop" class="hidden fixed inset-0 z-50 bg-slate-900/70 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4 overflow-y-auto">
    <div id="modal-box" class="bg-white w-full max-w-lg rounded-t-3xl sm:rounded-3xl shadow-2xl border border-slate-200 max-h-[92vh] flex flex-col overflow-hidden">
      <div class="px-5 py-4 crpf-header text-white flex items-center justify-between shrink-0">
        <h3 id="modal-title" class="text-sm font-extrabold tracking-wide uppercase text-amber-300">Modal Title</h3>
        <button onclick="closeModal()" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center text-white hover:bg-white/25">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="modal-body" class="p-5 overflow-y-auto space-y-4 text-sm text-slate-800"></div>
    </div>
  </div>

  <!-- FIREBASE + APPLICATION LOGIC -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { getFirestore, doc, setDoc, getDoc, updateDoc, deleteDoc, addDoc, onSnapshot, collection } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    // ==================== 1. INITIAL SEED DATA (49 PERSONNEL & 42 VEHICLES) ====================
    const INITIAL_PERSONNEL = [
      // SOs
      { forceNo: "900440064", rank: "INSP/MT", name: "MD. MOKTAR HUSSAIN", mobile: "9911439132", section: "SO" },
      { forceNo: "900991221", rank: "SI/MM", name: "EDLAPALLI HARINATH", mobile: "7889915950", section: "SO" },
      { forceNo: "923050413", rank: "ASI/MT", name: "HIT LAL PANDIT", mobile: "6005871431", section: "SO" },
      // HC/DVR
      { forceNo: "911262278", rank: "HC/DVR", name: "DEBASHISH DEB", mobile: "9954250964", section: "HC/DVR" },
      { forceNo: "913133824", rank: "HC/DVR", name: "R. MADESWARAN", mobile: "6006461611", section: "HC/DVR" },
      { forceNo: "943292662", rank: "HC/DVR", name: "M. BALA SUBRAMANIAN", mobile: "7847032096", section: "HC/DVR" },
      { forceNo: "940760076", rank: "HC/DVR", name: "SURESH KUMAR", mobile: "9555044278", section: "HC/DVR" },
      { forceNo: "941342109", rank: "HC/DVR", name: "MANI RAM CHETTRI", mobile: "8787564820", section: "HC/DVR" },
      { forceNo: "941352061", rank: "HC/DVR", name: "JOHN JUSTIN", mobile: "9944653058", section: "HC/DVR" },
      { forceNo: "951270048", rank: "HC/DVR", name: "MANIKANTAN S.", mobile: "6009143112", section: "HC/DVR" },
      { forceNo: "951431024", rank: "HC/DVR", name: "RAKESH KUMAR", mobile: "7780955823", section: "HC/DVR" },
      { forceNo: "971240795", rank: "HC/DVR", name: "NIPEN HAJARIKA", mobile: "8638181314", section: "HC/DVR" },
      { forceNo: "981241197", rank: "HC/DVR", name: "RAJEEV SHARMA", mobile: "8459824082", section: "HC/DVR" },
      { forceNo: "981231361", rank: "HC/DVR", name: "SHANKAR BISWAS", mobile: "7583992113", section: "HC/DVR" },
      { forceNo: "991241742", rank: "HC/DVR", name: "SUJIT KUMAR CHOUDHURI", mobile: "7005052327", section: "HC/DVR" },
      { forceNo: "991161115", rank: "HC/DVR", name: "R. RAMESH", mobile: "8946043679", section: "HC/DVR" },
      { forceNo: "005103742", rank: "HC/DVR", name: "KUSHAL NANDAN", mobile: "8837360651", section: "HC/DVR" },
      { forceNo: "005132199", rank: "HC/DVR", name: "SUBIR NATH", mobile: "6005393358", section: "HC/DVR" },
      { forceNo: "015261543", rank: "HC/DVR", name: "SUNIL KUMAR", mobile: "9149990669", section: "HC/DVR" },
      { forceNo: "015122276", rank: "HC/DVR", name: "PRAJAPATI HARISH KUMAR", mobile: "8401464056", section: "HC/DVR" },
      { forceNo: "025260477", rank: "HC/DVR", name: "SANDEEP KUMAR", mobile: "7505246363", section: "HC/DVR" },
      { forceNo: "035071624", rank: "HC/DVR", name: "PUSHP SHARMA", mobile: "9149654815", section: "HC/DVR" },
      { forceNo: "055132182", rank: "HC/DVR", name: "RAJEEV RANJAN", mobile: "6005921614", section: "HC/DVR" },
      // CT/DVR
      { forceNo: "031465834", rank: "CT/DVR", name: "RIZWAN AHAMAD KHAN", mobile: "7017786859", section: "CT/DVR" },
      { forceNo: "045022839", rank: "CT/DVR", name: "RAM KUMAR", mobile: "8077418326", section: "CT/DVR" },
      { forceNo: "085250359", rank: "CT/DVR", name: "KAMAL KUMAR", mobile: "8222091425", section: "CT/DVR" },
      { forceNo: "125350263", rank: "CT/DVR", name: "MANOJ KUMAR RAY", mobile: "9823468880", section: "CT/DVR" },
      { forceNo: "125002666", rank: "CT/DVR", name: "MAHAVEER SINGH", mobile: "9887129596", section: "CT/DVR" },
      { forceNo: "135352802", rank: "CT/DVR", name: "UPENDRA DEBNATH", mobile: "7002067665", section: "CT/DVR" },
      { forceNo: "135175564", rank: "CT/DVR", name: "NITESH KUMAR SINGH", mobile: "9430127325", section: "CT/DVR" },
      { forceNo: "155090312", rank: "CT/DVR", name: "RAJKUMAR TIWARI", mobile: "7217631157", section: "CT/DVR" },
      { forceNo: "155350367", rank: "CT/DVR", name: "BHUSAN DAS", mobile: "6009456306", section: "CT/DVR" },
      { forceNo: "165060166", rank: "CT/DVR", name: "VIKASH DUBEY", mobile: "9149753674", section: "CT/DVR", isAdmin: true },
      { forceNo: "175318309", rank: "CT/DVR", name: "BINOY MALICK", mobile: "7679207710", section: "CT/DVR" },
      { forceNo: "175091091", rank: "CT/DVR", name: "ABDUL SAHID", mobile: "9864501923", section: "CT/DVR" },
      { forceNo: "175091108", rank: "CT/DVR", name: "N. MANIMOHAN SINGH", mobile: "9959290638", section: "CT/DVR" },
      { forceNo: "175275977", rank: "CT/DVR", name: "SUDALA PRAVEEN", mobile: "9550622631", section: "CT/DVR" },
      { forceNo: "175170105", rank: "CT/DVR", name: "SANGEET GIRI", mobile: "8887560074", section: "CT/DVR" },
      { forceNo: "175170275", rank: "CT/DVR", name: "RITESH KUMAR PANDEY", mobile: "8877755556", section: "CT/DVR" },
      { forceNo: "175370657", rank: "CT/DVR", name: "ANUJ GAUTAM", mobile: "8954832390", section: "CT/DVR" },
      { forceNo: "175377413", rank: "CT/DVR", name: "AJEET SINGH", mobile: "9568783642", section: "CT/DVR" },
      { forceNo: "175376407", rank: "CT/DVR", name: "ATUL KUMAR", mobile: "6394818493", section: "CT/DVR" },
      { forceNo: "175219115", rank: "CT/DVR", name: "RAMESH JAMBHALE", mobile: "6006258448", section: "CT/DVR" },
      { forceNo: "175320249", rank: "CT/DVR", name: "MUKESH RAM", mobile: "7999851490", section: "CT/DVR" },
      // WORKSHOP SECTION
      { forceNo: "085120542", rank: "HC/MMV", name: "SHIV NANDAN DAS", mobile: "9852205010", section: "WORKSHOP" },
      { forceNo: "105081179", rank: "HC/MMV", name: "SANJEET KUMAR", mobile: "8102448327", section: "WORKSHOP" },
      { forceNo: "115176049", rank: "HC/MMV", name: "PRAMOD KUMAR PATEL", mobile: "9517259769", section: "WORKSHOP" },
      { forceNo: "175091064", rank: "CT/MMV", name: "JYOTIRMOY SAHARIYA", mobile: "7006457718", section: "WORKSHOP" },
      { forceNo: "115094667", rank: "CT/PTR", name: "MD. ROKIBUL ISLAM", mobile: "7002779898", section: "WORKSHOP" }
    ];

    const INITIAL_VEHICLES = [
      { regNo: "AS01 FH 5372", type: "TATA SAFARI", year: "2022" },
      { regNo: "AS01 EG 8169", type: "M/SCORPIO", year: "2019" },
      { regNo: "AS01 GL 5719", type: "M/BOLERO NEO", year: "2025" },
      { regNo: "AS01 BS 1818", type: "M/SWIFT DEZIRE", year: "2015" },
      { regNo: "TR01 G 1154", type: "EICHER", year: "2017" },
      { regNo: "TR01 G 1155", type: "EICHER", year: "2017" },
      { regNo: "AS01 RC 9843", type: "TATA STAR BUS", year: "2024" },
      { regNo: "AS01 NC 2289", type: "TRACTOR", year: "2021" },
      { regNo: "AS01 TU 6358", type: "RECOVERY", year: "2023" },
      { regNo: "AS01 JC 4423", type: "TATA 407", year: "2017" },
      { regNo: "AS01 RC 5206", type: "TATA WATER TRUCK", year: "2015" },
      { regNo: "UP70 AG 3863", type: "JETTING MACHINE", year: "2019" },
      { regNo: "AS01 DC 4000", type: "TATA BUS", year: "2011" },
      { regNo: "AS01 DC 3020", type: "TATA BUS", year: "2011" },
      { regNo: "TR01 JC 4424", type: "SML P/VAN", year: "2016" },
      { regNo: "UP70 AG 3879", type: "GARBAGE", year: "2019" },
      { regNo: "AS01 TC 0183", type: "TATA TRUCK", year: "2025" },
      { regNo: "AS01 DD 5605", type: "AMBULANCE", year: "2011" },
      { regNo: "AS01 FR 1039", type: "M/C HUNTER 350", year: "2023" },
      { regNo: "TR01 AC 1665", type: "SML (4x4)", year: "2017" },
      { regNo: "TR01 AC 1667", type: "SML (4x4)", year: "2017" },
      { regNo: "CG04 MA 3688", type: "TATA BUS", year: "2024" },
      { regNo: "AS01 TC 0197", type: "TATA STAR BUS", year: "2025" },
      { regNo: "AS01 KC 5200", type: "TATA 407", year: "2018" },
      { regNo: "TR01 G 1156", type: "TATA 407", year: "2017" },
      { regNo: "AS01 TC 0256", type: "A/LEYLAND W/TRUCK", year: "2025" },
      { regNo: "AS01 TC 8182", type: "SML AMBULANCE", year: "2024" },
      { regNo: "MH40 BG 4125", type: "TATA TRUCK", year: "2017" },
      { regNo: "JK02 DK 7573", type: "A/Leyland BUS", year: "2024" },
      { regNo: "AS01 DD 1809", type: "TATA BUS", year: "2011" },
      { regNo: "AS01 EL 1349", type: "JCB", year: "2020" },
      { regNo: "TR01 Q 0986", type: "TRACTOR", year: "2026" },
      { regNo: "TR01 C 1324", type: "SML MINI BUS", year: "2016" },
      { regNo: "AS01 DC 5000", type: "TATA BUS", year: "2011" },
      { regNo: "AS01 UC 1704", type: "MAHINDRA TRUCK", year: "2025" },
      { regNo: "AS01 UC 1724", type: "A/LEYLAND TRUCK", year: "2025" },
      { regNo: "AS01 RC 8830", type: "TATA WATER TRUCK", year: "2013" },
      { regNo: "TR01 AW 0427", type: "TATA SUMO", year: "2016" },
      { regNo: "AS01 RC 9782", type: "A/LEYLAND TRUCK", year: "2024" },
      { regNo: "AS01 TC 0178", type: "TATA TRUCK", year: "2025" },
      { regNo: "JK02 DK 7686", type: "TATA STAR BUS", year: "2024" },
      { regNo: "JK02 DK 7520", type: "ASHOK LEYLAND BUS", year: "2024" }
    ];

    // ==================== 2. GLOBAL STATE & FIREBASE SETUP ====================
    const appId = typeof __app_id !== 'undefined' ? __app_id : 'gc-agt-mt-crpf';
    const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;

    let db = null;
    let auth = null;
    let firebaseUser = null;
    let currentUser = null; // Logged-in CRPF personnel object
    let activeTab = 'dashboard';
    let lastActivityTimestamp = Date.now();

    const state = {
      personnel: [],
      vehicles: [],
      inoutLogs: [],
      duties: {}, // keyed by YYYY-MM-DD
      documents: [],
      activities: []
    };

    // Helper: Get Today YYYY-MM-DD in local time
    function getTodayStr() {
      const d = new Date();
      const offset = d.getTimezoneOffset() * 60000;
      return new Date(d.getTime() - offset).toISOString().split('T')[0];
    }

    function formatDisplayDate(yyyyMmDd) {
      if (!yyyyMmDd) return '';
      const [y, m, d] = yyyyMmDd.split('-');
      return `${d}/${m}/${y}`;
    }

    function getNextDayStr(yyyyMmDd) {
      const dt = new Date(yyyyMmDd + 'T00:00:00');
      dt.setDate(dt.getDate() + 1);
      const y = dt.getFullYear();
      const m = String(dt.getMonth() + 1).padStart(2, '0');
      const d = String(dt.getDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }

    function getCurrentTimeStr() {
      return new Date().toLocaleTimeString('en-IN', { hour: '2-digit', minute: '2-digit', hour12: false });
    }

    // ==================== 3. TOAST & BROWSER PUSH NOTIFICATIONS ====================
    window.showToast = function(title, message, type = 'info') {
      const container = document.getElementById('toast-container');
      const colors = {
        info: 'bg-slate-900 border-amber-400 text-white',
        success: 'bg-emerald-900 border-emerald-400 text-white',
        error: 'bg-rose-900 border-rose-400 text-white',
        live: 'bg-indigo-950 border-amber-400 text-white'
      };
      const el = document.createElement('div');
      el.className = `pointer-events-auto p-3.5 rounded-2xl border-l-4 shadow-2xl flex items-start gap-3 transition-all duration-300 ${colors[type] || colors.info}`;
      el.innerHTML = `
        <div class="mt-0.5 text-amber-300"><i class="fa-solid fa-bell"></i></div>
        <div class="flex-1 min-w-0">
          <p class="text-xs font-extrabold tracking-wide text-amber-300">${title}</p>
          <p class="text-xs text-slate-100 mt-0.5 leading-snug">${message}</p>
        </div>
        <button onclick="this.parentElement.remove()" class="text-slate-400 hover:text-white"><i class="fa-solid fa-xmark"></i></button>
      `;
      container.appendChild(el);
      setTimeout(() => { if (el.parentElement) el.remove(); }, 5500);
    };

    function triggerSystemNotification(title, body) {
      if ("Notification" in window && Notification.permission === "granted") {
        try {
          new Notification(title, { body });
        } catch (e) { /* ignore in restricted webviews */ }
      }
    }

    function requestNotificationPermission() {
      if ("Notification" in window && Notification.permission === "default") {
        Notification.requestPermission();
      }
    }

    async function broadcastActivity(title, detail) {
      if (!db || !firebaseUser) return;
      try {
        await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'activities'), {
          title,
          detail,
          actor: currentUser ? `${currentUser.rank} ${currentUser.name}` : 'SYSTEM',
          timestamp: Date.now(),
          timeStr: `${formatDisplayDate(getTodayStr())} ${getCurrentTimeStr()}`
        });
      } catch (err) {
        console.error("Activity broadcast failed", err);
      }
    }

    // ==================== 4. INITIALIZE FIREBASE & SEED DATA ====================
    async function initApp() {
      try {
        if (!firebaseConfig) {
          throw new Error("Firebase configuration unavailable.");
        }
        const app = initializeApp(firebaseConfig);
        auth = getAuth(app);
        db = getFirestore(app);

        document.getElementById('loader-status').textContent = "Authenticating CRPF Secure Channel...";
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
        firebaseUser = auth.currentUser;

        document.getElementById('loader-status').textContent = "Syncing Nominal Roll & Fleet Database...";
        await ensureSeeded();
        attachRealtimeListeners();

        // Check saved session in sessionStorage (tab session only)
        const savedForceNo = sessionStorage.getItem('gc_agt_mt_forceno');
        setTimeout(() => {
          document.getElementById('app-loader').classList.add('hidden');
          if (savedForceNo && state.personnel.length > 0) {
            const found = state.personnel.find(p => p.forceNo === savedForceNo);
            if (found) {
              loginSuccess(found, true);
              return;
            }
          }
          document.getElementById('login-view').classList.remove('hidden');
        }, 700);

      } catch (err) {
        console.error(err);
        document.getElementById('loader-status').textContent = "Error: " + err.message;
      }
    }

    async function ensureSeeded() {
      const metaRef = doc(db, 'artifacts', appId, 'public', 'data', 'meta', 'seed_v1');
      const metaSnap = await getDoc(metaRef);
      if (metaSnap.exists()) return;

      // Seed 49 Personnel
      for (const p of INITIAL_PERSONNEL) {
        await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'personnel', p.forceNo), {
          forceNo: p.forceNo,
          rank: p.rank,
          name: p.name,
          mobile: p.mobile,
          section: p.section,
          password: `Mt@${p.forceNo}`,
          isAdmin: p.forceNo === "165060166",
          status: "Present",
          licenseNo: "",
          licenseExpiry: "",
          licenseDoc: "",
          photo: "",
          attachDirection: "", // "GC AGT to Other Office" or "Other Office to GC AGT"
          attachOffice: "",
          attachOrder: "",
          attachDate: "",
          remarks: ""
        });
      }

      // Seed 42 Vehicles
      for (const v of INITIAL_VEHICLES) {
        const cleanId = v.regNo.replace(/\s+/g, '_');
        await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'vehicles', cleanId), {
          id: cleanId,
          regNo: v.regNo,
          type: v.type,
          year: v.year,
          status: "On Road / Available",
          odometer: 0,
          inspectionDate: getTodayStr(),
          defectReason: "",
          attachDirection: "",
          attachOffice: "",
          attachOrder: "",
          attachDate: "",
          currentOutLogId: "",
          currentDriverName: "",
          currentDriverForceNo: ""
        });
      }

      // Seed Default Duty Roster for Today using exact template names from uploaded docx
      const today = getTodayStr();
      await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'duties', today), {
        date: today,
        guardTime: "18:00 TO 06:00",
        guardRows: [
          { slot: "GUARD COMMANDER", forceNo: "951270048", rank: "HC/DVR", name: "MANIKANTAN S." },
          { slot: "I", forceNo: "175219115", rank: "CT/DVR", name: "RAMESH JAMBHALE" },
          { slot: "II", forceNo: "175377413", rank: "CT/DVR", name: "AJEET SINGH" },
          { slot: "III", forceNo: "175370657", rank: "CT/DVR", name: "ANUJ GAUTAM" },
          { slot: "IV", forceNo: "175170275", rank: "CT/DVR", name: "RITESH KUMAR PANDEY" }
        ],
        parkRows: [
          { forceNo: "941342109", rank: "HC/DVR", name: "MANI RAM CHETTRI", time: "18:00-20:00" },
          { forceNo: "175320249", rank: "CT/DVR", name: "MUKESH RAM", time: "20:00-04:00 & 12:00-15:00" }
        ],
        extraRows: [],
        signatoryRank: "MT/HC",
        signatoryName: "DEBASHISH DEB"
      });

      // Seed Initial Welcome Order
      await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'documents'), {
        title: "GC AGT MT Digital Logbook & Real-Time Duty System Activated",
        category: "Standing Order",
        date: today,
        description: "All MT Platoon personnel are directed to check daily Petrol Pump Guard Duty, MT Park Duty, and mark Vehicle IN/OUT entries accurately with opening/closing KM.",
        fileData: "",
        fileName: "",
        postedBy: "CT/DVR VIKASH DUBEY (ADMIN)",
        timestamp: Date.now()
      });

      await setDoc(metaRef, { seededAt: Date.now() });
    }

    function attachRealtimeListeners() {
      // 1. Personnel Live Listener
      onSnapshot(collection(db, 'artifacts', appId, 'public', 'data', 'personnel'), (snap) => {
        const list = [];
        snap.forEach(d => list.push(d.data()));
        // Sort by rank hierarchy then name
        const rankOrder = { "INSP/MT": 1, "SI/MM": 2, "ASI/MT": 3, "HC/DVR": 4, "CT/DVR": 5, "HC/MMV": 6, "CT/MMV": 7, "CT/PTR": 8 };
        list.sort((a, b) => (rankOrder[a.rank] || 99) - (rankOrder[b.rank] || 99) || a.name.localeCompare(b.name));
        state.personnel = list;

        // Refresh logged-in user privileges live (e.g. if admin role transferred or password reset)
        if (currentUser) {
          const updatedSelf = list.find(p => p.forceNo === currentUser.forceNo);
          if (updatedSelf) {
            currentUser = updatedSelf;
            updateUserRoleUI();
          }
        }
        renderAll();
      }, (err) => console.error("Personnel listener error:", err));

      // 2. Vehicles Live Listener
      onSnapshot(collection(db, 'artifacts', appId, 'public', 'data', 'vehicles'), (snap) => {
        const list = [];
        snap.forEach(d => list.push(d.data()));
        list.sort((a, b) => a.regNo.localeCompare(b.regNo));
        state.vehicles = list;
        renderAll();
      }, (err) => console.error("Vehicles listener error:", err));

      // 3. IN/OUT Logs Live Listener
      onSnapshot(collection(db, 'artifacts', appId, 'public', 'data', 'inout_logs'), (snap) => {
        const list = [];
        snap.forEach(d => list.push({ id: d.id, ...d.data() }));
        list.sort((a, b) => (b.outTimestamp || 0) - (a.outTimestamp || 0));
        state.inoutLogs = list;
        renderAll();
      }, (err) => console.error("IN/OUT listener error:", err));

      // 4. Duties Live Listener
      onSnapshot(collection(db, 'artifacts', appId, 'public', 'data', 'duties'), (snap) => {
        const map = {};
        snap.forEach(d => { map[d.id] = d.data(); });
        state.duties = map;
        renderDutyRoster();
      }, (err) => console.error("Duties listener error:", err));

      // 5. Documents Live Listener
      onSnapshot(collection(db, 'artifacts', appId, 'public', 'data', 'documents'), (snap) => {
        const list = [];
        snap.forEach(d => list.push({ id: d.id, ...d.data() }));
        list.sort((a, b) => (b.timestamp || 0) - (a.timestamp || 0));
        state.documents = list;
        renderDocumentsList();
      }, (err) => console.error("Docs listener error:", err));

      // 6. Real-Time Broadcast Activities Listener
      onSnapshot(collection(db, 'artifacts', appId, 'public', 'data', 'activities'), (snap) => {
        const list = [];
        snap.forEach(d => list.push({ id: d.id, ...d.data() }));
        list.sort((a, b) => (b.timestamp || 0) - (a.timestamp || 0));
        state.activities = list;

        // Trigger instant toast & push notification for new live changes
        if (list.length > 0 && currentUser) {
          const latest = list[0];
          if (latest.timestamp > lastActivityTimestamp) {
            lastActivityTimestamp = latest.timestamp;
            showToast(`LIVE UPDATE: ${latest.title}`, `${latest.detail} — by ${latest.actor}`, 'live');
            triggerSystemNotification(`GC AGT MT: ${latest.title}`, `${latest.detail} (${latest.actor})`);
          }
        }
        renderLiveFeed();
      }, (err) => console.error("Activities listener error:", err));
    }

    // ==================== 5. AUTHENTICATION & ROLE CONTROL ====================
    window.quickFillLogin = function(forceNo) {
      document.getElementById('login-forceno').value = forceNo;
      document.getElementById('login-password').value = `Mt@${forceNo}`;
    };

    document.getElementById('toggle-pwd-btn').addEventListener('click', () => {
      const inp = document.getElementById('login-password');
      inp.type = inp.type === 'password' ? 'text' : 'password';
    });

    document.getElementById('login-form').addEventListener('submit', (e) => {
      e.preventDefault();
      const forceNo = document.getElementById('login-forceno').value.trim();
      const pwd = document.getElementById('login-password').value.trim();

      const person = state.personnel.find(p => p.forceNo === forceNo);
      if (!person) {
        showToast("Login Failed", "Force Number not found in GC AGT MT Nominal Roll.", "error");
        return;
      }
      if (person.password !== pwd) {
        showToast("Invalid Password", "Incorrect password. Default format is Mt@[ForceNo]", "error");
        return;
      }
      loginSuccess(person, false);
    });

    function loginSuccess(person, silent) {
      currentUser = person;
      sessionStorage.setItem('gc_agt_mt_forceno', person.forceNo);
      document.getElementById('login-view').classList.add('hidden');
      document.getElementById('main-app').classList.remove('hidden');

      // Initialize default date pickers
      const today = getTodayStr();
      document.getElementById('duty-date-picker').value = today;
      document.getElementById('today-date-label').textContent = `Date: ${formatDisplayDate(today)}`;

      updateUserRoleUI();
      requestNotificationPermission();
      renderAll();

      if (!silent) {
        showToast("Jai Hind!", `Welcome ${person.rank} ${person.name}`, "success");
      }
    }

    function updateUserRoleUI() {
      if (!currentUser) return;
      const isAdmin = !!currentUser.isAdmin;
      document.getElementById('header-user-info').textContent = `${currentUser.rank} ${currentUser.name} (${currentUser.forceNo})`;

      const roleBadge = document.getElementById('role-badge');
      if (isAdmin) {
        roleBadge.textContent = "ADMIN CONTROL";
        roleBadge.className = "px-2.5 py-0.5 rounded-md text-[10px] font-extrabold uppercase bg-amber-400 text-slate-950";
      } else {
        roleBadge.textContent = currentUser.rank;
        roleBadge.className = "px-2.5 py-0.5 rounded-md text-[10px] font-extrabold uppercase bg-slate-800 text-white";
      }

      document.querySelectorAll('.admin-only-btn').forEach(el => {
        el.classList.toggle('hidden', !isAdmin);
      });
      document.querySelectorAll('.admin-only-col').forEach(el => {
        el.classList.toggle('hidden', !isAdmin);
      });
      document.getElementById('admin-save-duty-bar').classList.toggle('hidden', !isAdmin);
      document.getElementById('admin-driver-override-wrap').classList.toggle('hidden', !isAdmin);
      document.getElementById('out-driver-tag').textContent = `Driver: ${currentUser.rank} ${currentUser.name}`;
    }

    window.logoutUser = function() {
      sessionStorage.removeItem('gc_agt_mt_forceno');
      currentUser = null;
      closeModal();
      document.getElementById('main-app').classList.add('hidden');
      document.getElementById('login-view').classList.remove('hidden');
      showToast("Logged Out", "Session closed securely.", "info");
    };

    // ==================== 6. TAB NAVIGATION ====================
    window.switchTab = function(tabName) {
      activeTab = tabName;
      document.querySelectorAll('.tab-section').forEach(sec => sec.classList.add('hidden'));
      const target = document.getElementById(`tab-${tabName}`);
      if (target) target.classList.remove('hidden');

      // Update Top Pills
      document.querySelectorAll('.top-pill').forEach(btn => {
        const isSelected = btn.getAttribute('data-tab') === tabName;
        btn.className = isSelected
          ? "top-pill px-3 py-1.5 rounded-lg text-xs font-bold whitespace-nowrap bg-amber-400 text-slate-900 shadow"
          : "top-pill px-3 py-1.5 rounded-lg text-xs font-bold whitespace-nowrap bg-white/10 text-slate-200 hover:bg-white/20";
      });

      // Update Bottom Nav
      document.querySelectorAll('.bottom-nav').forEach(btn => {
        const isSelected = btn.getAttribute('data-nav') === tabName;
        btn.className = isSelected
          ? "bottom-nav flex flex-col items-center justify-center py-1 text-amber-600"
          : "bottom-nav flex flex-col items-center justify-center py-1 text-slate-500";
      });

      window.scrollTo({ top: 0, behavior: 'smooth' });
    };

    window.filterPersonnelFromDash = function(status) {
      document.getElementById('pers-status-filter').value = status;
      switchTab('personnel');
      renderPersonnelList();
    };

    window.filterVehiclesFromDash = function(status) {
      document.getElementById('veh-status-filter').value = status;
      switchTab('vehicles');
      renderVehiclesList();
    };

    // ==================== 7. RENDER DASHBOARD & ALL LISTS ====================
    function renderAll() {
      if (!currentUser) return;
      renderDashboardStats();
      renderInOutModule();
      renderDutyRoster();
      renderVehiclesList();
      renderPersonnelList();
      renderAttachmentsTab();
      renderDocumentsList();
    }

    function renderDashboardStats() {
      const P = state.personnel;
      const V = state.vehicles;

      document.getElementById('stat-p-total').textContent = P.length;
      document.getElementById('dash-pers-total-pill').textContent = `Total: ${P.length}`;
      document.getElementById('stat-p-present').textContent = P.filter(x => x.status === 'Present').length;
      document.getElementById('stat-p-duty').textContent = P.filter(x => x.status === 'On Duty').length;
      document.getElementById('stat-p-leave').textContent = P.filter(x => x.status === 'Leave').length;
      document.getElementById('stat-p-attach').textContent = P.filter(x => x.status === 'Attach Duty').length;
      document.getElementById('stat-p-course').textContent = P.filter(x => x.status === 'Course').length;

      document.getElementById('stat-v-total').textContent = V.length;
      document.getElementById('dash-veh-total-pill').textContent = `Fleet: ${V.length}`;
      document.getElementById('stat-v-onroad').textContent = V.filter(x => x.status === 'On Road / Available').length;
      document.getElementById('stat-v-out').textContent = V.filter(x => x.status === 'On Duty / Out').length;
      document.getElementById('stat-v-offroad').textContent = V.filter(x => x.status === 'Off-Road').length;
      document.getElementById('stat-v-cbp').textContent = V.filter(x => x.status === 'Under CBP').length;
      document.getElementById('stat-v-attach').textContent = V.filter(x => x.status === 'Attached').length;

      // Active Out Vehicles on Dashboard
      const activeLogs = state.inoutLogs.filter(l => l.status === 'OUT');
      const dashOutEl = document.getElementById('dash-active-out-list');
      if (activeLogs.length === 0) {
        dashOutEl.innerHTML = `<p class="text-xs text-slate-400 italic py-2 text-center">All available fleet vehicles are currently inside MT Park.</p>`;
      } else {
        dashOutEl.innerHTML = activeLogs.map(log => `
          <div class="p-3 rounded-xl bg-blue-50/70 border border-blue-200 flex items-center justify-between gap-2">
            <div>
              <button onclick="openVehicleDetail('${log.vehicleId}')" class="text-xs font-black text-blue-900 underline">${log.regNo}</button>
              <span class="text-[11px] font-semibold text-slate-600 ml-1">(${log.vehicleType})</span>
              <p class="text-[11px] text-slate-700 mt-0.5">Driver: <b>${log.driverRank} ${log.driverName}</b> • Purpose: ${log.purpose}</p>
              <p class="text-[10px] text-slate-500">OUT: ${formatDisplayDate(log.outDate)} at <b>${log.outTime}</b> | Open KM: ${log.openKm}</p>
            </div>
            <button onclick="switchTab('inout')" class="px-2.5 py-1.5 rounded-lg bg-blue-700 text-white text-[11px] font-bold shrink-0">Log IN</button>
          </div>
        `).join('');
      }
    }

    function renderLiveFeed() {
      const feedEl = document.getElementById('dash-live-feed');
      const badge = document.getElementById('notif-badge');
      badge.textContent = Math.min(state.activities.length, 99);
      badge.classList.toggle('hidden', state.activities.length === 0);

      if (state.activities.length === 0) {
        feedEl.innerHTML = `<p class="text-xs text-slate-400 text-center py-3">No recent activity broadcasts.</p>`;
        return;
      }
      feedEl.innerHTML = state.activities.slice(0, 12).map(act => `
        <div class="p-2.5 rounded-xl bg-slate-50 border border-slate-200/80 flex items-start justify-between gap-2">
          <div>
            <p class="text-xs font-bold text-slate-900">${act.title}</p>
            <p class="text-[11px] text-slate-600">${act.detail}</p>
          </div>
          <div class="text-right shrink-0">
            <span class="text-[10px] font-bold text-slate-500 block">${act.timeStr || ''}</span>
            <span class="text-[10px] font-semibold text-emerald-700">${act.actor || ''}</span>
          </div>
        </div>
      `).join('');
    }

    // ==================== 8. VEHICLE IN/OUT MODULE (STRICT DRIVER LOCK) ====================
    function renderInOutModule() {
      // Populate available vehicles dropdown
      const availVehicles = state.vehicles.filter(v => v.status === 'On Road / Available');
      const vehSel = document.getElementById('out-vehicle-select');
      const prevVal = vehSel.value;
      vehSel.innerHTML = `<option value="">-- Choose Available Vehicle (${availVehicles.length}) --</option>` +
        availVehicles.map(v => `<option value="${v.id}">${v.regNo} — ${v.type} (${v.year})</option>`).join('');
      if (prevVal) vehSel.value = prevVal;

      // Admin driver override dropdown
      const drvSel = document.getElementById('out-driver-select');
      drvSel.innerHTML = `<option value="${currentUser.forceNo}">${currentUser.rank} ${currentUser.name} (Self)</option>` +
        state.personnel.filter(p => p.forceNo !== currentUser.forceNo).map(p => `<option value="${p.forceNo}">${p.rank} ${p.name} (${p.forceNo})</option>`).join('');

      // Active OUT Vehicles list
      const activeLogs = state.inoutLogs.filter(l => l.status === 'OUT');
      const activeEl = document.getElementById('inout-active-list');
      if (activeLogs.length === 0) {
        activeEl.innerHTML = `<div class="p-4 rounded-xl bg-slate-50 text-center text-xs text-slate-500">No vehicles are currently OUT.</div>`;
      } else {
        activeEl.innerHTML = activeLogs.map(log => {
          const canCheckIn = currentUser.isAdmin || currentUser.forceNo === log.driverForceNo;
          return `
            <div class="p-3.5 rounded-2xl border-2 ${canCheckIn ? 'border-emerald-300 bg-emerald-50/40' : 'border-slate-200 bg-slate-50'} space-y-2.5">
              <div class="flex items-start justify-between gap-2">
                <div>
                  <button onclick="openVehicleDetail('${log.vehicleId}')" class="text-sm font-black text-slate-900 underline">${log.regNo}</button>
                  <span class="text-xs font-bold text-slate-600 ml-1">${log.vehicleType}</span>
                  <p class="text-xs text-slate-700 mt-1">
                    <i class="fa-solid fa-id-card text-blue-600 mr-1"></i> Taken OUT by: <b>${log.driverRank} ${log.driverName}</b> (${log.driverForceNo})
                  </p>
                  <p class="text-xs text-slate-600">
                    <i class="fa-solid fa-location-dot text-rose-600 mr-1"></i> Purpose: <b>${log.purpose}</b> • Open KM: <b>${log.openKm}</b>
                  </p>
                  <p class="text-[11px] font-bold text-blue-800 mt-0.5">
                    <i class="fa-regular fa-clock mr-1"></i> OUT Date/Time: ${formatDisplayDate(log.outDate)} at ${log.outTime}
                  </p>
                </div>
                <span class="px-2.5 py-1 rounded-full text-[10px] font-black bg-blue-600 text-white uppercase">OUT</span>
              </div>

              ${canCheckIn ? `
                <div class="pt-2 border-t border-emerald-200 flex flex-col sm:flex-row gap-2">
                  <input type="number" id="close-km-${log.id}" placeholder="Closing KM (>${log.openKm})" class="flex-1 px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-bold" />
                  <input type="text" id="close-rem-${log.id}" placeholder="Return Remarks (OK / Fuel)" class="flex-1 px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold" />
                  <button onclick="markVehicleIn('${log.id}')" class="px-4 py-2 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white font-extrabold text-xs shadow active:scale-95">
                    <i class="fa-solid fa-check-double mr-1"></i> MARK IN
                  </button>
                </div>
              ` : `
                <div class="pt-2 border-t border-slate-200 text-[11px] font-bold text-rose-700 flex items-center gap-1.5">
                  <i class="fa-solid fa-lock"></i> Locked: Only ${log.driverRank} ${log.driverName} or Admin can mark this vehicle IN.
                </div>
              `}
            </div>
          `;
        }).join('');
      }

      // Date-wise History List
      const filterDate = document.getElementById('inout-date-filter').value;
      const filteredLogs = filterDate
        ? state.inoutLogs.filter(l => l.outDate === filterDate || l.inDate === filterDate)
        : state.inoutLogs;

      const histEl = document.getElementById('inout-history-list');
      if (filteredLogs.length === 0) {
        histEl.innerHTML = `<p class="text-xs text-slate-400 text-center py-4">No IN/OUT movement records found for selected filter.</p>`;
      } else {
        histEl.innerHTML = filteredLogs.map(l => `
          <div class="p-3 rounded-xl border border-slate-200 bg-slate-50/70 flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs">
            <div>
              <div class="flex items-center gap-2">
                <button onclick="openVehicleDetail('${l.vehicleId}')" class="font-black text-slate-900 underline">${l.regNo}</button>
                <span class="text-slate-500 font-semibold">${l.vehicleType}</span>
                <span class="px-2 py-0.5 rounded text-[10px] font-extrabold ${l.status === 'OUT' ? 'bg-blue-100 text-blue-800' : 'bg-emerald-100 text-emerald-800'}">${l.status}</span>
              </div>
              <p class="text-slate-700 mt-1">Driver: <b>${l.driverRank} ${l.driverName}</b> • Purpose: ${l.purpose}</p>
              <p class="text-[11px] text-slate-600 mt-0.5">
                OUT: <b>${formatDisplayDate(l.outDate)} ${l.outTime}</b> (${l.openKm} KM)
                ${l.status === 'IN' ? ` → IN: <b>${formatDisplayDate(l.inDate)} ${l.inTime}</b> (${l.closeKm} KM • Run: ${Number(l.closeKm) - Number(l.openKm)} KM)` : ''}
              </p>
            </div>
            ${currentUser.isAdmin ? `
              <button onclick="deleteInOutLog('${l.id}')" class="self-end sm:self-center px-2.5 py-1.5 rounded-lg bg-rose-100 text-rose-700 hover:bg-rose-200 text-[11px] font-bold">
                <i class="fa-solid fa-trash"></i>
              </button>
            ` : ''}
          </div>
        `).join('');
      }
    }

    document.getElementById('inout-date-filter').addEventListener('change', renderInOutModule);
    window.clearInOutDateFilter = function() {
      document.getElementById('inout-date-filter').value = '';
      renderInOutModule();
    };

    document.getElementById('veh-out-form').addEventListener('submit', async (e) => {
      e.preventDefault();
      const vehicleId = document.getElementById('out-vehicle-select').value;
      const purpose = document.getElementById('out-purpose').value.trim();
      const openKm = Number(document.getElementById('out-km').value);

      if (!vehicleId) return;
      const vehicle = state.vehicles.find(v => v.id === vehicleId);
      if (!vehicle || vehicle.status !== 'On Road / Available') {
        showToast("Unavailable", "Selected vehicle is no longer available.", "error");
        return;
      }

      let driver = currentUser;
      if (currentUser.isAdmin) {
        const chosenForceNo = document.getElementById('out-driver-select').value;
        const found = state.personnel.find(p => p.forceNo === chosenForceNo);
        if (found) driver = found;
      }

      const outDate = getTodayStr();
      const outTime = getCurrentTimeStr();

      try {
        const logRef = await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'inout_logs'), {
          vehicleId: vehicle.id,
          regNo: vehicle.regNo,
          vehicleType: vehicle.type,
          driverForceNo: driver.forceNo,
          driverRank: driver.rank,
          driverName: driver.name,
          purpose,
          openKm,
          closeKm: null,
          outDate,
          outTime,
          outTimestamp: Date.now(),
          inDate: null,
          inTime: null,
          inRemarks: "",
          status: "OUT"
        });

        await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'vehicles', vehicle.id), {
          status: "On Duty / Out",
          odometer: openKm,
          currentOutLogId: logRef.id,
          currentDriverName: `${driver.rank} ${driver.name}`,
          currentDriverForceNo: driver.forceNo
        });

        // Also update driver status to On Duty if currently Present
        if (driver.status === 'Present') {
          await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'personnel', driver.forceNo), {
            status: 'On Duty'
          });
        }

        document.getElementById('veh-out-form').reset();
        showToast("Vehicle Marked OUT", `${vehicle.regNo} dispatched with ${driver.rank} ${driver.name}`, "success");
        await broadcastActivity("Vehicle OUT", `${vehicle.regNo} (${vehicle.type}) marked OUT by ${driver.rank} ${driver.name} for ${purpose}`);
      } catch (err) {
        showToast("Error", err.message, "error");
      }
    });

    window.markVehicleIn = async function(logId) {
      const log = state.inoutLogs.find(l => l.id === logId);
      if (!log) return;

      // Enforce strict rule: only same driver or admin
      if (!currentUser.isAdmin && currentUser.forceNo !== log.driverForceNo) {
        showToast("Access Denied", "Only the driver who marked OUT or Admin can mark this vehicle IN.", "error");
        return;
      }

      const closeKmVal = document.getElementById(`close-km-${logId}`).value;
      const remVal = document.getElementById(`close-rem-${logId}`).value.trim() || "Vehicle Checked IN OK";
      const closeKm = Number(closeKmVal);

      if (!closeKmVal || closeKm < Number(log.openKm)) {
        showToast("Invalid Closing KM", `Closing KM must be greater than or equal to Opening KM (${log.openKm}).`, "error");
        return;
      }

      const inDate = getTodayStr();
      const inTime = getCurrentTimeStr();

      try {
        await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'inout_logs', logId), {
          status: "IN",
          closeKm,
          inDate,
          inTime,
          inRemarks: remVal,
          checkedInBy: `${currentUser.rank} ${currentUser.name}`
        });

        await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'vehicles', log.vehicleId), {
          status: "On Road / Available",
          odometer: closeKm,
          currentOutLogId: "",
          currentDriverName: "",
          currentDriverForceNo: ""
        });

        const drv = state.personnel.find(p => p.forceNo === log.driverForceNo);
        if (drv && drv.status === 'On Duty') {
          await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'personnel', drv.forceNo), {
            status: 'Present'
          });
        }

        showToast("Vehicle Marked IN", `${log.regNo} checked IN at ${inTime} (Closing KM: ${closeKm})`, "success");
        await broadcastActivity("Vehicle IN", `${log.regNo} returned IN at ${inTime} (Closing KM: ${closeKm})`);
      } catch (err) {
        showToast("Error", err.message, "error");
      }
    };

    window.deleteInOutLog = async function(logId) {
      if (!currentUser.isAdmin) return;
      try {
        await deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', 'inout_logs', logId));
        showToast("Log Removed", "IN/OUT record deleted by Admin.", "info");
      } catch (err) {
        showToast("Error", err.message, "error");
      }
    };

    // ==================== 9. GUARD & MT PARK DUTY ROSTER MODULE ====================
    let currentDutyDraft = null;

    document.getElementById('duty-date-picker').addEventListener('change', () => {
      currentDutyDraft = null;
      renderDutyRoster();
    });

    function getDefaultDutyStructure(dateStr) {
      return {
        date: dateStr,
        guardTime: "18:00 TO 06:00",
        guardRows: [
          { slot: "GUARD COMMANDER", forceNo: "951270048", rank: "HC/DVR", name: "MANIKANTAN S." },
          { slot: "I", forceNo: "175219115", rank: "CT/DVR", name: "RAMESH JAMBHALE" },
          { slot: "II", forceNo: "175377413", rank: "CT/DVR", name: "AJEET SINGH" },
          { slot: "III", forceNo: "175370657", rank: "CT/DVR", name: "ANUJ GAUTAM" },
          { slot: "IV", forceNo: "175170275", rank: "CT/DVR", name: "RITESH KUMAR PANDEY" }
        ],
        parkRows: [
          { forceNo: "941342109", rank: "HC/DVR", name: "MANI RAM CHETTRI", time: "18:00-20:00" },
          { forceNo: "175320249", rank: "CT/DVR", name: "MUKESH RAM", time: "20:00-04:00 & 12:00-15:00" }
        ],
        extraRows: [],
        signatoryRank: "MT/HC",
        signatoryName: "DEBASHISH DEB"
      };
    }

    function renderDutyRoster() {
      if (!currentUser) return;
      const dateStr = document.getElementById('duty-date-picker').value || getTodayStr();
      const nextStr = getNextDayStr(dateStr);
      document.getElementById('duty-next-date-label').textContent = `→ To ${formatDisplayDate(nextStr)}`;
      document.getElementById('roster-date-header').textContent = `AS ON DATE ${formatDisplayDate(dateStr)} TO ${formatDisplayDate(nextStr)}`;

      const saved = state.duties[dateStr];
      if (!currentDutyDraft || currentDutyDraft.date !== dateStr) {
        currentDutyDraft = saved ? JSON.parse(JSON.stringify(saved)) : getDefaultDutyStructure(dateStr);
      }

      const isAdmin = !!currentUser.isAdmin;
      const hcList = state.personnel.filter(p => p.rank.startsWith('HC') || p.rank.includes('ASI') || p.rank.includes('SI'));
      const ctList = state.personnel.filter(p => p.rank.startsWith('CT'));
      const allDrivers = state.personnel;

      document.getElementById('guard-duty-time').value = currentDutyDraft.guardTime || "18:00 TO 06:00";
      document.getElementById('guard-duty-time').disabled = !isAdmin;
      document.getElementById('duty-signatory-rank').value = currentDutyDraft.signatoryRank || "MT/HC";
      document.getElementById('duty-signatory-rank').disabled = !isAdmin;
      document.getElementById('duty-signatory-name').value = currentDutyDraft.signatoryName || "DEBASHISH DEB";
      document.getElementById('duty-signatory-name').disabled = !isAdmin;

      // Render Table 1: Petrol Pump Guard Duty
      const guardTbody = document.getElementById('guard-duty-tbody');
      guardTbody.innerHTML = currentDutyDraft.guardRows.map((row, idx) => {
        const pool = idx === 0 ? hcList : ctList;
        const optionsHtml = pool.map(p => `<option value="${p.forceNo}" ${p.forceNo === row.forceNo ? 'selected' : ''}>${p.name} (${p.forceNo})</option>`).join('');
        return `
          <tr>
            <td class="border border-slate-800 px-2 py-1.5 text-center font-bold">${idx + 1}.</td>
            <td class="border border-slate-800 px-2 py-1.5 font-mono font-bold">${row.forceNo}</td>
            <td class="border border-slate-800 px-2 py-1.5 font-bold">${row.rank}</td>
            <td class="border border-slate-800 px-2 py-1.5 font-extrabold">
              ${isAdmin ? `
                <select onchange="onSelectDutyPerson('guard', ${idx}, this.value)" class="w-full bg-amber-50 border border-amber-300 rounded px-1.5 py-1 text-xs font-extrabold">
                  ${optionsHtml}
                </select>
              ` : `<button onclick="openPersonnelDetail('${row.forceNo}')" class="text-left underline hover:text-blue-700">${row.name}</button>`}
            </td>
            <td class="border border-slate-800 px-2 py-1.5 text-center font-black">${row.slot}</td>
          </tr>
        `;
      }).join('');

      // Render Table 2: MT Park Duty
      const parkTbody = document.getElementById('park-duty-tbody');
      parkTbody.innerHTML = currentDutyDraft.parkRows.map((row, idx) => {
        const pool = idx === 0 ? hcList : ctList;
        const optionsHtml = pool.map(p => `<option value="${p.forceNo}" ${p.forceNo === row.forceNo ? 'selected' : ''}>${p.name} (${p.forceNo})</option>`).join('');
        return `
          <tr>
            <td class="border border-slate-800 px-2 py-1.5 text-center font-bold">${idx + 1}.</td>
            <td class="border border-slate-800 px-2 py-1.5 font-mono font-bold">${row.forceNo}</td>
            <td class="border border-slate-800 px-2 py-1.5 font-bold">${row.rank}</td>
            <td class="border border-slate-800 px-2 py-1.5 font-extrabold">
              ${isAdmin ? `
                <select onchange="onSelectDutyPerson('park', ${idx}, this.value)" class="w-full bg-amber-50 border border-amber-300 rounded px-1.5 py-1 text-xs font-extrabold">
                  ${optionsHtml}
                </select>
              ` : `<button onclick="openPersonnelDetail('${row.forceNo}')" class="text-left underline hover:text-blue-700">${row.name}</button>`}
            </td>
            <td class="border border-slate-800 px-2 py-1.5 text-center font-bold">
              ${isAdmin ? `
                <input type="text" value="${row.time}" onchange="currentDutyDraft.parkRows[${idx}].time = this.value" class="w-full bg-amber-50 border border-amber-300 rounded px-1.5 py-1 text-xs font-bold text-center" />
              ` : row.time}
            </td>
          </tr>
        `;
      }).join('');

      // Render Table 3: Extra / Escort / Special Duty
      const extraTbody = document.getElementById('extra-duty-tbody');
      const extras = currentDutyDraft.extraRows || [];
      if (extras.length === 0) {
        extraTbody.innerHTML = `<tr><td colspan="4" class="border border-slate-800 px-2 py-2 text-center text-slate-400 italic">No extra escort/special duties added for this date.</td></tr>`;
      } else {
        extraTbody.innerHTML = extras.map((row, idx) => {
          const opts = allDrivers.map(p => `<option value="${p.forceNo}" ${p.forceNo === row.forceNo ? 'selected' : ''}>${p.rank} ${p.name} (${p.forceNo})</option>`).join('');
          return `
            <tr>
              <td class="border border-slate-800 px-2 py-1.5 text-center font-bold">${idx + 1}</td>
              <td class="border border-slate-800 px-2 py-1.5 font-bold">
                ${isAdmin ? `
                  <select onchange="onSelectDutyPerson('extra', ${idx}, this.value)" class="w-full bg-amber-50 border border-amber-300 rounded px-1.5 py-1 text-xs font-bold">${opts}</select>
                ` : `${row.rank} ${row.name} (${row.forceNo})`}
              </td>
              <td class="border border-slate-800 px-2 py-1.5 font-bold">
                ${isAdmin ? `
                  <input type="text" value="${row.dutyDesc || ''}" placeholder="e.g. Convoy / Escort / Vehicle No" onchange="currentDutyDraft.extraRows[${idx}].dutyDesc = this.value" class="w-full bg-amber-50 border border-amber-300 rounded px-1.5 py-1 text-xs font-bold" />
                ` : (row.dutyDesc || '')}
              </td>
              ${isAdmin ? `
                <td class="border border-slate-800 px-2 py-1.5 text-center">
                  <button onclick="removeExtraDutyRow(${idx})" class="text-rose-600 font-bold"><i class="fa-solid fa-trash"></i></button>
                </td>
              ` : ''}
            </tr>
          `;
        }).join('');
      }
    }

    window.onSelectDutyPerson = function(tableType, idx, forceNo) {
      const p = state.personnel.find(x => x.forceNo === forceNo);
      if (!p) return;
      if (tableType === 'guard') {
        currentDutyDraft.guardRows[idx].forceNo = p.forceNo;
        currentDutyDraft.guardRows[idx].rank = p.rank;
        currentDutyDraft.guardRows[idx].name = p.name;
      } else if (tableType === 'park') {
        currentDutyDraft.parkRows[idx].forceNo = p.forceNo;
        currentDutyDraft.parkRows[idx].rank = p.rank;
        currentDutyDraft.parkRows[idx].name = p.name;
      } else if (tableType === 'extra') {
        currentDutyDraft.extraRows[idx].forceNo = p.forceNo;
        currentDutyDraft.extraRows[idx].rank = p.rank;
        currentDutyDraft.extraRows[idx].name = p.name;
      }
      renderDutyRoster();
    };

    window.addExtraDutyRow = function() {
      if (!currentUser.isAdmin) return;
      const first = state.personnel[0];
      if (!currentDutyDraft.extraRows) currentDutyDraft.extraRows = [];
      currentDutyDraft.extraRows.push({
        forceNo: first.forceNo,
        rank: first.rank,
        name: first.name,
        dutyDesc: "Special MT Duty"
      });
      renderDutyRoster();
    };

    window.removeExtraDutyRow = function(idx) {
      currentDutyDraft.extraRows.splice(idx, 1);
      renderDutyRoster();
    };

    window.saveDutyRoster = async function() {
      if (!currentUser.isAdmin) return;
      const dateStr = document.getElementById('duty-date-picker').value || getTodayStr();
      currentDutyDraft.date = dateStr;
      currentDutyDraft.guardTime = document.getElementById('guard-duty-time').value.trim();
      currentDutyDraft.signatoryRank = document.getElementById('duty-signatory-rank').value.trim();
      currentDutyDraft.signatoryName = document.getElementById('duty-signatory-name').value.trim();

      try {
        await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'duties', dateStr), currentDutyDraft);
        showToast("Duty Published!", `Guard & MT Park Duty for ${formatDisplayDate(dateStr)} is now LIVE on all mobiles.`, "success");
        await broadcastActivity("Duty Roster Updated", `Petrol Pump Guard & MT Park Duty published for ${formatDisplayDate(dateStr)}`);
      } catch (err) {
        showToast("Save Error", err.message, "error");
      }
    };

    // ==================== 10. VEHICLES DIRECTORY & DETAIL MODAL ====================
    function getVehicleBadgeClass(status) {
      switch (status) {
        case 'On Road / Available': return 'bg-emerald-100 text-emerald-800 border-emerald-200';
        case 'On Duty / Out': return 'bg-blue-100 text-blue-800 border-blue-200';
        case 'Off-Road': return 'bg-rose-100 text-rose-800 border-rose-200';
        case 'Under CBP': return 'bg-orange-100 text-orange-800 border-orange-200';
        case 'Attached': return 'bg-purple-100 text-purple-800 border-purple-200';
        default: return 'bg-slate-100 text-slate-800 border-slate-200';
      }
    }

    window.renderVehiclesList = function() {
      const q = (document.getElementById('veh-search').value || '').toLowerCase();
      const statusF = document.getElementById('veh-status-filter').value;
      const filtered = state.vehicles.filter(v => {
        const matchQ = v.regNo.toLowerCase().includes(q) || v.type.toLowerCase().includes(q) || String(v.year).includes(q);
        const matchS = statusF === 'ALL' || v.status === statusF;
        return matchQ && matchS;
      });

      const grid = document.getElementById('vehicles-grid');
      if (filtered.length === 0) {
        grid.innerHTML = `<div class="col-span-full bg-white p-6 rounded-2xl text-center text-xs text-slate-400">No vehicles matching filter criteria.</div>`;
        return;
      }

      grid.innerHTML = filtered.map(v => `
        <div onclick="openVehicleDetail('${v.id}')" class="bg-white p-4 rounded-2xl shadow-sm border border-slate-200 hover:border-amber-400 cursor-pointer active:scale-[0.99] transition flex items-center justify-between gap-3">
          <div class="min-w-0">
            <div class="flex items-center gap-2">
              <span class="px-2 py-0.5 rounded bg-amber-300 text-slate-950 font-mono text-xs font-black tracking-wide border border-slate-900">${v.regNo}</span>
              <span class="text-[11px] font-bold text-slate-500">Model ${v.year}</span>
            </div>
            <p class="text-sm font-extrabold text-slate-900 mt-1.5 truncate">${v.type}</p>
            <p class="text-[11px] text-slate-500 mt-0.5 truncate">
              ${v.status === 'On Duty / Out' ? `Driver: ${v.currentDriverName}` :
                v.status === 'Off-Road' ? `Defect: ${v.defectReason || 'Workshop Repair'}` :
                v.status === 'Attached' ? `${v.attachDirection}: ${v.attachOffice}` :
                `Odometer: ${v.odometer || 0} KM`}
            </p>
          </div>
          <div class="text-right shrink-0">
            <span class="inline-block px-2.5 py-1 rounded-full text-[10px] font-extrabold border ${getVehicleBadgeClass(v.status)}">
              ${v.status}
            </span>
            <p class="text-[10px] font-bold text-blue-600 mt-2">Details →</p>
          </div>
        </div>
      `).join('');
    };

    window.openVehicleDetail = function(vehId) {
      const v = state.vehicles.find(x => x.id === vehId);
      if (!v) return;
      const vehLogs = state.inoutLogs.filter(l => l.vehicleId === vehId).slice(0, 10);
      const isAdmin = !!currentUser.isAdmin;

      document.getElementById('modal-title').textContent = `VEHICLE PROFILE: ${v.regNo}`;
      document.getElementById('modal-body').innerHTML = `
        <div class="bg-slate-900 text-white p-4 rounded-2xl flex items-center justify-between">
          <div>
            <span class="px-2.5 py-1 rounded bg-amber-400 text-slate-950 font-mono text-sm font-black">${v.regNo}</span>
            <h4 class="text-base font-extrabold mt-2">${v.type}</h4>
            <p class="text-xs text-slate-300">Model Year: ${v.year} • Current KM: ${v.odometer || 0}</p>
          </div>
          <span class="px-3 py-1 rounded-full text-xs font-extrabold border ${getVehicleBadgeClass(v.status)}">${v.status}</span>
        </div>

        <div class="grid grid-cols-2 gap-2.5 text-xs bg-slate-50 p-3.5 rounded-2xl border border-slate-200">
          <div><span class="text-slate-500 block">Inspection Date</span><b>${formatDisplayDate(v.inspectionDate) || 'N/A'}</b></div>
          <div><span class="text-slate-500 block">Assigned / Out Driver</span><b>${v.currentDriverName || 'In MT Park'}</b></div>
          ${v.defectReason ? `<div class="col-span-2 text-rose-700"><span class="text-slate-500 block">Off-Road / CBP Reason</span><b>${v.defectReason}</b></div>` : ''}
          ${v.attachOffice ? `<div class="col-span-2 text-purple-800"><span class="text-slate-500 block">Attachment Details</span><b>${v.attachDirection} — ${v.attachOffice} (${v.attachOrder || ''})</b></div>` : ''}
        </div>

        ${isAdmin ? `
          <form onsubmit="saveVehicleEdits(event, '${v.id}')" class="bg-amber-50/70 border border-amber-200 p-3.5 rounded-2xl space-y-3">
            <h5 class="text-xs font-black uppercase text-amber-900"><i class="fa-solid fa-pen-to-square mr-1"></i> Admin Fleet Control</h5>
            <div class="grid grid-cols-2 gap-2.5">
              <div>
                <label class="block text-[11px] font-bold mb-1">Vehicle Status</label>
                <select id="edit-v-status" class="w-full p-2 rounded-xl border border-slate-300 bg-white text-xs font-bold">
                  <option value="On Road / Available" ${v.status === 'On Road / Available' ? 'selected' : ''}>On Road / Available</option>
                  <option value="Off-Road" ${v.status === 'Off-Road' ? 'selected' : ''}>Off-Road</option>
                  <option value="Under CBP" ${v.status === 'Under CBP' ? 'selected' : ''}>Under CBP</option>
                  <option value="Attached" ${v.status === 'Attached' ? 'selected' : ''}>Attached</option>
                  <option value="On Duty / Out" ${v.status === 'On Duty / Out' ? 'selected' : ''}>On Duty / Out</option>
                </select>
              </div>
              <div>
                <label class="block text-[11px] font-bold mb-1">Odometer (KM)</label>
                <input type="number" id="edit-v-km" value="${v.odometer || 0}" class="w-full p-2 rounded-xl border border-slate-300 bg-white text-xs font-bold" />
              </div>
              <div>
                <label class="block text-[11px] font-bold mb-1">Vehicle Type</label>
                <input type="text" id="edit-v-type" value="${v.type}" class="w-full p-2 rounded-xl border border-slate-300 bg-white text-xs font-bold" />
              </div>
              <div>
                <label class="block text-[11px] font-bold mb-1">Model Year</label>
                <input type="text" id="edit-v-year" value="${v.year}" class="w-full p-2 rounded-xl border border-slate-300 bg-white text-xs font-bold" />
              </div>
              <div class="col-span-2">
                <label class="block text-[11px] font-bold mb-1">Off-Road Defect / CBP / Remarks</label>
                <input type="text" id="edit-v-defect" value="${v.defectReason || ''}" placeholder="Enter defect details if Off-Road or CBP order..." class="w-full p-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold" />
              </div>
            </div>
            <div class="flex gap-2">
              <button type="submit" class="flex-1 py-2.5 rounded-xl bg-slate-900 text-amber-300 text-xs font-extrabold">Save Changes</button>
              <button type="button" onclick="deleteVehicle('${v.id}')" class="px-3.5 py-2.5 rounded-xl bg-rose-600 text-white text-xs font-extrabold"><i class="fa-solid fa-trash"></i></button>
            </div>
          </form>
        ` : ''}

        <div>
          <h5 class="text-xs font-black uppercase text-slate-700 mb-2">Recent IN/OUT Movement History</h5>
          ${vehLogs.length === 0 ? `<p class="text-xs text-slate-400">No movement history logged yet.</p>` :
            `<div class="space-y-2">${vehLogs.map(l => `
              <div class="p-2.5 rounded-xl bg-slate-50 border border-slate-200 text-xs">
                <p class="font-bold">${l.driverRank} ${l.driverName} — ${l.purpose}</p>
                <p class="text-[11px] text-slate-600">OUT: ${formatDisplayDate(l.outDate)} ${l.outTime} (${l.openKm} KM) ${l.inDate ? `| IN: ${formatDisplayDate(l.inDate)} ${l.inTime} (${l.closeKm} KM)` : '| Currently OUT'}</p>
              </div>
            `).join('')}</div>`
          }
        </div>
      `;
      openModal();
    };

    window.saveVehicleEdits = async function(e, vehId) {
      e.preventDefault();
      if (!currentUser.isAdmin) return;
      const v = state.vehicles.find(x => x.id === vehId);
      const status = document.getElementById('edit-v-status').value;
      const odometer = Number(document.getElementById('edit-v-km').value);
      const type = document.getElementById('edit-v-type').value.trim();
      const year = document.getElementById('edit-v-year').value.trim();
      const defectReason = document.getElementById('edit-v-defect').value.trim();

      try {
        await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'vehicles', vehId), {
          status, odometer, type, year, defectReason
        });
        closeModal();
        showToast("Vehicle Updated", `${v.regNo} updated to ${status}`, "success");
        await broadcastActivity("Vehicle Status Updated", `${v.regNo} (${type}) marked as ${status}`);
      } catch (err) {
        showToast("Error", err.message, "error");
      }
    };

    window.deleteVehicle = async function(vehId) {
      if (!currentUser.isAdmin) return;
      const v = state.vehicles.find(x => x.id === vehId);
      try {
        await deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', 'vehicles', vehId));
        closeModal();
        showToast("Vehicle Deleted", `${v.regNo} removed from fleet.`, "info");
        await broadcastActivity("Vehicle Removed", `${v.regNo} deleted from fleet by Admin`);
      } catch (err) {
        showToast("Error", err.message, "error");
      }
    };

    window.openAddVehicleModal = function() {
      if (!currentUser.isAdmin) return;
      document.getElementById('modal-title').textContent = "ADD NEW VEHICLE TO FLEET";
      document.getElementById('modal-body').innerHTML = `
        <form onsubmit="createNewVehicle(event)" class="space-y-3">
          <div>
            <label class="block text-xs font-bold mb-1">Registration Number *</label>
            <input type="text" id="new-v-reg" required placeholder="e.g. TR01 AB 1234" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold uppercase" />
          </div>
          <div>
            <label class="block text-xs font-bold mb-1">Vehicle Type / Make *</label>
            <input type="text" id="new-v-type" required placeholder="e.g. TATA SAFARI / BOLERO" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold uppercase" />
          </div>
          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label class="block text-xs font-bold mb-1">Model Year *</label>
              <input type="text" id="new-v-year" required value="2026" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1">Initial Status</label>
              <select id="new-v-status" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold">
                <option value="On Road / Available">On Road / Available</option>
                <option value="Off-Road">Off-Road</option>
                <option value="Under CBP">Under CBP</option>
              </select>
            </div>
          </div>
          <button type="submit" class="w-full py-3 rounded-xl bg-slate-900 text-amber-300 font-extrabold text-xs">ADD VEHICLE TO LIVE FLEET</button>
        </form>
      `;
      openModal();
    };

    window.createNewVehicle = async function(e) {
      e.preventDefault();
      const regNo = document.getElementById('new-v-reg').value.trim().toUpperCase();
      const type = document.getElementById('new-v-type').value.trim().toUpperCase();
      const year = document.getElementById('new-v-year').value.trim();
      const status = document.getElementById('new-v-status').value;
      const id = regNo.replace(/\s+/g, '_');

      try {
        await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'vehicles', id), {
          id, regNo, type, year, status, odometer: 0, inspectionDate: getTodayStr(),
          defectReason: "", attachDirection: "", attachOffice: "", attachOrder: "", attachDate: "",
          currentOutLogId: "", currentDriverName: "", currentDriverForceNo: ""
        });
        closeModal();
        showToast("Vehicle Added", `${regNo} (${type}) added to fleet.`, "success");
        await broadcastActivity("New Vehicle Added", `${regNo} (${type}) added to GC AGT MT Fleet`);
      } catch (err) {
        showToast("Error", err.message, "error");
      }
    };

    // ==================== 11. PERSONNEL DIRECTORY & DETAIL MODAL ====================
    function getPersonBadgeClass(status) {
      switch (status) {
        case 'Present': return 'bg-emerald-100 text-emerald-800 border-emerald-200';
        case 'On Duty': return 'bg-sky-100 text-sky-800 border-sky-200';
        case 'Leave': return 'bg-amber-100 text-amber-800 border-amber-200';
        case 'Attach Duty': return 'bg-purple-100 text-purple-800 border-purple-200';
        case 'Course': return 'bg-indigo-100 text-indigo-800 border-indigo-200';
        case 'Medical/Rest': return 'bg-rose-100 text-rose-800 border-rose-200';
        default: return 'bg-slate-100 text-slate-800 border-slate-200';
      }
    }

    window.renderPersonnelList = function() {
      const q = (document.getElementById('pers-search').value || '').toLowerCase();
      const statusF = document.getElementById('pers-status-filter').value;

      const filtered = state.personnel.filter(p => {
        const matchQ = p.name.toLowerCase().includes(q) || p.forceNo.includes(q) || p.rank.toLowerCase().includes(q) || (p.mobile && p.mobile.includes(q));
        const matchS = statusF === 'ALL' || p.status === statusF;
        return matchQ && matchS;
      });

      const listEl = document.getElementById('personnel-list');
      if (filtered.length === 0) {
        listEl.innerHTML = `<div class="col-span-full bg-white p-6 rounded-2xl text-center text-xs text-slate-400">No personnel matching search filter.</div>`;
        return;
      }

      listEl.innerHTML = filtered.map(p => `
        <div class="bg-white p-3.5 rounded-2xl shadow-sm border border-slate-200 hover:border-amber-400 transition flex items-center justify-between gap-3">
          <div onclick="openPersonnelDetail('${p.forceNo}')" class="flex items-center gap-3 min-w-0 flex-1 cursor-pointer">
            ${p.photo
              ? `<img src="${p.photo}" alt="${p.name}" class="w-12 h-12 rounded-xl object-cover border border-slate-300 shrink-0" />`
              : `<div class="w-12 h-12 rounded-xl bg-slate-800 text-amber-300 font-black text-sm flex items-center justify-center shrink-0">${p.name.slice(0,2)}</div>`
            }
            <div class="min-w-0">
              <div class="flex items-center gap-1.5">
                <span class="text-[11px] font-extrabold text-emerald-800 bg-emerald-50 px-1.5 py-0.5 rounded">${p.rank}</span>
                <span class="text-[11px] font-mono font-bold text-slate-500">${p.forceNo}</span>
                ${p.isAdmin ? `<span class="text-[9px] font-black bg-amber-400 text-slate-950 px-1.5 py-0.5 rounded">ADMIN</span>` : ''}
              </div>
              <p class="text-sm font-extrabold text-slate-900 truncate mt-0.5 underline decoration-slate-300">${p.name}</p>
              <div class="flex items-center gap-2 mt-1">
                <span class="px-2 py-0.5 rounded-full text-[10px] font-extrabold border ${getPersonBadgeClass(p.status)}">${p.status}</span>
                ${p.licenseNo ? `<span class="text-[10px] font-semibold text-slate-500 truncate">DL: ${p.licenseNo}</span>` : ''}
              </div>
            </div>
          </div>

          <!-- One-tap Call & WhatsApp -->
          <div class="flex flex-col gap-1.5 shrink-0">
            <a href="tel:${p.mobile}" class="w-8 h-8 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 flex items-center justify-center text-xs" title="Call ${p.mobile}">
              <i class="fa-solid fa-phone"></i>
            </a>
            <a href="https://wa.me/91${p.mobile}" target="_blank" class="w-8 h-8 rounded-xl bg-emerald-100 hover:bg-emerald-200 text-emerald-700 flex items-center justify-center text-sm" title="WhatsApp">
              <i class="fa-brands fa-whatsapp"></i>
            </a>
          </div>
        </div>
      `).join('');
    };

    window.openPersonnelDetail = function(forceNo) {
      const p = state.personnel.find(x => x.forceNo === forceNo);
      if (!p) return;
      const isAdmin = !!currentUser.isAdmin;

      document.getElementById('modal-title').textContent = `${p.rank} ${p.name}`;
      document.getElementById('modal-body').innerHTML = `
        <div class="flex items-center gap-4 bg-slate-900 text-white p-4 rounded-2xl">
          ${p.photo
            ? `<img src="${p.photo}" class="w-16 h-16 rounded-2xl object-cover border-2 border-amber-400 shrink-0" />`
            : `<div class="w-16 h-16 rounded-2xl bg-amber-400/20 border-2 border-amber-400 text-amber-300 font-black text-xl flex items-center justify-center shrink-0">${p.name.slice(0,2)}</div>`
          }
          <div class="min-w-0 flex-1">
            <div class="flex items-center gap-2">
              <span class="px-2 py-0.5 rounded bg-amber-400 text-slate-950 text-[10px] font-black">${p.rank}</span>
              <span class="font-mono text-xs text-slate-300">${p.forceNo}</span>
            </div>
            <h4 class="text-base font-extrabold mt-1 truncate">${p.name}</h4>
            <p class="text-xs text-emerald-300 mt-0.5"><i class="fa-solid fa-phone mr-1"></i> ${p.mobile}</p>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-2.5 bg-slate-50 p-3.5 rounded-2xl border border-slate-200 text-xs">
          <div><span class="text-slate-500 block">Parade Status</span><b class="text-slate-900">${p.status}</b></div>
          <div><span class="text-slate-500 block">Section</span><b>${p.section || 'MT'}</b></div>
          <div><span class="text-slate-500 block">Driving License No</span><b>${p.licenseNo || 'Not Uploaded'}</b></div>
          <div><span class="text-slate-500 block">License Valid Upto</span><b>${p.licenseExpiry || 'N/A'}</b></div>
          ${p.attachOffice ? `<div class="col-span-2 text-purple-800"><span class="text-slate-500 block">Attachment Posting</span><b>${p.attachDirection} — ${p.attachOffice} (${p.attachOrder || ''})</b></div>` : ''}
        </div>

        ${p.licenseDoc ? `
          <div class="p-3 rounded-2xl border border-slate-200 bg-white">
            <p class="text-xs font-bold text-slate-700 mb-2"><i class="fa-solid fa-id-card mr-1 text-blue-600"></i> Uploaded Driving License Copy:</p>
            <img src="${p.licenseDoc}" class="w-full max-h-48 object-contain rounded-xl border" />
          </div>
        ` : ''}

        <div class="flex gap-2">
          <a href="tel:${p.mobile}" class="flex-1 py-2.5 rounded-xl bg-slate-800 text-white text-xs font-bold text-center"><i class="fa-solid fa-phone mr-1"></i> Call Now</a>
          <a href="https://wa.me/91${p.mobile}" target="_blank" class="flex-1 py-2.5 rounded-xl bg-emerald-600 text-white text-xs font-bold text-center"><i class="fa-brands fa-whatsapp mr-1"></i> WhatsApp</a>
        </div>

        ${isAdmin ? `
          <form onsubmit="savePersonnelEdits(event, '${p.forceNo}')" class="bg-amber-50/80 border border-amber-200 p-3.5 rounded-2xl space-y-3">
            <h5 class="text-xs font-black uppercase text-amber-900"><i class="fa-solid fa-user-shield mr-1"></i> Admin Personnel Controls</h5>
            <div class="grid grid-cols-2 gap-2.5">
              <div>
                <label class="block text-[11px] font-bold mb-1">Parade Status</label>
                <select id="edit-p-status" class="w-full p-2 rounded-xl border border-slate-300 bg-white text-xs font-bold">
                  <option value="Present" ${p.status === 'Present' ? 'selected' : ''}>Present</option>
                  <option value="On Duty" ${p.status === 'On Duty' ? 'selected' : ''}>On Duty</option>
                  <option value="Leave" ${p.status === 'Leave' ? 'selected' : ''}>Leave</option>
                  <option value="Attach Duty" ${p.status === 'Attach Duty' ? 'selected' : ''}>Attach Duty</option>
                  <option value="Course" ${p.status === 'Course' ? 'selected' : ''}>Course</option>
                  <option value="Medical/Rest" ${p.status === 'Medical/Rest' ? 'selected' : ''}>Medical/Rest</option>
                </select>
              </div>
              <div>
                <label class="block text-[11px] font-bold mb-1">Mobile Number</label>
                <input type="text" id="edit-p-mobile" value="${p.mobile}" class="w-full p-2 rounded-xl border border-slate-300 bg-white text-xs font-bold" />
              </div>
              <div>
                <label class="block text-[11px] font-bold mb-1">License Number</label>
                <input type="text" id="edit-p-dl" value="${p.licenseNo || ''}" placeholder="TR01 20180012345" class="w-full p-2 rounded-xl border border-slate-300 bg-white text-xs font-bold uppercase" />
              </div>
              <div>
                <label class="block text-[11px] font-bold mb-1">License Validity</label>
                <input type="date" id="edit-p-dlexp" value="${p.licenseExpiry || ''}" class="w-full p-2 rounded-xl border border-slate-300 bg-white text-xs font-bold" />
              </div>
              <div>
                <label class="block text-[11px] font-bold mb-1">Upload Profile Photo</label>
                <input type="file" id="edit-p-photo" accept="image/*" class="w-full text-[11px]" />
              </div>
              <div>
                <label class="block text-[11px] font-bold mb-1">Upload License Image</label>
                <input type="file" id="edit-p-dldoc" accept="image/*" class="w-full text-[11px]" />
              </div>
            </div>

            <div class="pt-2 border-t border-amber-200 flex flex-wrap gap-2">
              <button type="submit" class="flex-1 py-2.5 rounded-xl bg-slate-900 text-amber-300 text-xs font-extrabold">Save Profile</button>
              <button type="button" onclick="resetPersonnelPassword('${p.forceNo}')" class="px-3 py-2.5 rounded-xl bg-blue-700 text-white text-xs font-bold">Reset Pwd</button>
              ${!p.isAdmin ? `<button type="button" onclick="transferAdminRole('${p.forceNo}')" class="px-3 py-2.5 rounded-xl bg-purple-700 text-white text-xs font-bold">Make Admin</button>` : ''}
              ${p.forceNo !== '165060166' ? `<button type="button" onclick="deletePersonnel('${p.forceNo}')" class="px-3 py-2.5 rounded-xl bg-rose-600 text-white text-xs font-bold"><i class="fa-solid fa-trash"></i></button>` : ''}
            </div>
          </form>
        ` : ''}
      `;
      openModal();
    };

    // Image compression helper to safely store base64 data URLs in Firestore (< 200KB)
    function compressImageToDataUrl(file, maxWidth = 420) {
      return new Promise((resolve) => {
        if (!file) return resolve(null);
        const reader = new FileReader();
        reader.onload = (ev) => {
          const img = new Image();
          img.onload = () => {
            const canvas = document.createElement('canvas');
            const scale = Math.min(1, maxWidth / img.width);
            canvas.width = img.width * scale;
            canvas.height = img.height * scale;
            const ctx = canvas.getContext('2d');
            ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
            resolve(canvas.toDataURL('image/jpeg', 0.72));
          };
          img.src = ev.target.result;
        };
        reader.readAsDataURL(file);
      });
    }

    window.savePersonnelEdits = async function(e, forceNo) {
      e.preventDefault();
      if (!currentUser.isAdmin) return;
      const p = state.personnel.find(x => x.forceNo === forceNo);
      const status = document.getElementById('edit-p-status').value;
      const mobile = document.getElementById('edit-p-mobile').value.trim();
      const licenseNo = document.getElementById('edit-p-dl').value.trim().toUpperCase();
      const licenseExpiry = document.getElementById('edit-p-dlexp').value;

      const photoFile = document.getElementById('edit-p-photo').files[0];
      const dlFile = document.getElementById('edit-p-dldoc').files[0];

      const updates = { status, mobile, licenseNo, licenseExpiry };
      if (photoFile) updates.photo = await compressImageToDataUrl(photoFile, 320);
      if (dlFile) updates.licenseDoc = await compressImageToDataUrl(dlFile, 540);

      try {
        await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'personnel', forceNo), updates);
        closeModal();
        showToast("Profile Updated", `${p.rank} ${p.name} updated live.`, "success");
        await broadcastActivity("Personnel Updated", `${p.rank} ${p.name} status set to ${status}`);
      } catch (err) {
        showToast("Error", err.message, "error");
      }
    };

    window.resetPersonnelPassword = async function(forceNo) {
      if (!currentUser.isAdmin) return;
      const p = state.personnel.find(x => x.forceNo === forceNo);
      const defaultPwd = `Mt@${forceNo}`;
      try {
        await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'personnel', forceNo), {
          password: defaultPwd
        });
        showToast("Password Reset", `${p.name}'s password reset to ${defaultPwd}`, "success");
      } catch (err) {
        showToast("Error", err.message, "error");
      }
    };

    window.transferAdminRole = async function(targetForceNo) {
      if (!currentUser.isAdmin) return;
      const target = state.personnel.find(x => x.forceNo === targetForceNo);
      if (!target) return;
      try {
        await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'personnel', targetForceNo), {
          isAdmin: true
        });
        closeModal();
        showToast("Admin Rights Granted", `${target.rank} ${target.name} now has Admin privileges.`, "success");
        await broadcastActivity("Admin Role Assigned", `${target.rank} ${target.name} granted Admin privileges`);
      } catch (err) {
        showToast("Error", err.message, "error");
      }
    };

    window.deletePersonnel = async function(forceNo) {
      if (!currentUser.isAdmin) return;
      const p = state.personnel.find(x => x.forceNo === forceNo);
      try {
        await deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', 'personnel', forceNo));
        closeModal();
        showToast("Deleted", `${p.name} removed from Nominal Roll.`, "info");
      } catch (err) {
        showToast("Error", err.message, "error");
      }
    };

    window.openAddPersonnelModal = function() {
      if (!currentUser.isAdmin) return;
      document.getElementById('modal-title').textContent = "ADD PERSONNEL TO NOMINAL ROLL";
      document.getElementById('modal-body').innerHTML = `
        <form onsubmit="createNewPersonnel(event)" class="space-y-3">
          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label class="block text-xs font-bold mb-1">Force Number *</label>
              <input type="text" id="new-p-forceno" required placeholder="e.g. 185091234" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1">Rank *</label>
              <select id="new-p-rank" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold">
                <option value="CT/DVR">CT/DVR</option>
                <option value="HC/DVR">HC/DVR</option>
                <option value="HC/MMV">HC/MMV</option>
                <option value="CT/MMV">CT/MMV</option>
                <option value="ASI/MT">ASI/MT</option>
                <option value="SI/MM">SI/MM</option>
                <option value="INSP/MT">INSP/MT</option>
              </select>
            </div>
          </div>
          <div>
            <label class="block text-xs font-bold mb-1">Full Name *</label>
            <input type="text" id="new-p-name" required placeholder="FULL NAME IN CAPS" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold uppercase" />
          </div>
          <div>
            <label class="block text-xs font-bold mb-1">Mobile Number *</label>
            <input type="tel" id="new-p-mobile" required placeholder="10-digit mobile number" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold" />
          </div>
          <button type="submit" class="w-full py-3 rounded-xl bg-slate-900 text-amber-300 font-extrabold text-xs">ADD PERSONNEL & GENERATE ID/PASSWORD</button>
        </form>
      `;
      openModal();
    };

    window.createNewPersonnel = async function(e) {
      e.preventDefault();
      const forceNo = document.getElementById('new-p-forceno').value.trim();
      const rank = document.getElementById('new-p-rank').value;
      const name = document.getElementById('new-p-name').value.trim().toUpperCase();
      const mobile = document.getElementById('new-p-mobile').value.trim();

      try {
        await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'personnel', forceNo), {
          forceNo, rank, name, mobile,
          section: rank.includes('MMV') ? 'WORKSHOP' : rank,
          password: `Mt@${forceNo}`,
          isAdmin: false,
          status: "Present",
          licenseNo: "", licenseExpiry: "", licenseDoc: "", photo: "",
          attachDirection: "", attachOffice: "", attachOrder: "", attachDate: "", remarks: ""
        });
        closeModal();
        showToast("Personnel Added", `${rank} ${name} added (Pwd: Mt@${forceNo})`, "success");
        await broadcastActivity("New Personnel Added", `${rank} ${name} (${forceNo}) added to MT Nominal Roll`);
      } catch (err) {
        showToast("Error", err.message, "error");
      }
    };

    // ==================== 12. ATTACHMENTS MANAGER (GC AGT <-> OTHER OFFICE) ====================
    function renderAttachmentsTab() {
      const attachedPers = state.personnel.filter(p => p.status === 'Attach Duty' || p.attachOffice);
      const attachedVehs = state.vehicles.filter(v => v.status === 'Attached' || v.attachOffice);

      const pEl = document.getElementById('attached-personnel-list');
      if (attachedPers.length === 0) {
        pEl.innerHTML = `<p class="text-xs text-slate-400 italic">No personnel currently marked on Attachment Duty.</p>`;
      } else {
        pEl.innerHTML = attachedPers.map(p => `
          <div class="p-3 rounded-xl bg-purple-50/70 border border-purple-200 flex items-center justify-between gap-2 text-xs">
            <div>
              <span class="px-2 py-0.5 rounded bg-purple-700 text-white text-[10px] font-bold">${p.attachDirection || 'Attach Duty'}</span>
              <p class="font-extrabold text-slate-900 mt-1">${p.rank} ${p.name} (${p.forceNo})</p>
              <p class="text-slate-700">Office/Unit: <b>${p.attachOffice || 'N/A'}</b> • Order: ${p.attachOrder || 'N/A'} • Date: ${formatDisplayDate(p.attachDate)}</p>
            </div>
            ${currentUser.isAdmin ? `<button onclick="clearPersonnelAttachment('${p.forceNo}')" class="px-2.5 py-1.5 rounded-lg bg-white border border-purple-300 text-purple-800 font-bold text-[11px]">Release</button>` : ''}
          </div>
        `).join('');
      }

      const vEl = document.getElementById('attached-vehicles-list');
      if (attachedVehs.length === 0) {
        vEl.innerHTML = `<p class="text-xs text-slate-400 italic">No vehicles currently marked on Attachment.</p>`;
      } else {
        vEl.innerHTML = attachedVehs.map(v => `
          <div class="p-3 rounded-xl bg-indigo-50/70 border border-indigo-200 flex items-center justify-between gap-2 text-xs">
            <div>
              <span class="px-2 py-0.5 rounded bg-indigo-700 text-white text-[10px] font-bold">${v.attachDirection || 'Attached'}</span>
              <p class="font-extrabold text-slate-900 mt-1">${v.regNo} — ${v.type}</p>
              <p class="text-slate-700">Office/Unit: <b>${v.attachOffice || 'N/A'}</b> • Order: ${v.attachOrder || 'N/A'} • Date: ${formatDisplayDate(v.attachDate)}</p>
            </div>
            ${currentUser.isAdmin ? `<button onclick="clearVehicleAttachment('${v.id}')" class="px-2.5 py-1.5 rounded-lg bg-white border border-indigo-300 text-indigo-800 font-bold text-[11px]">Release</button>` : ''}
          </div>
        `).join('');
      }
    }

    window.openAttachmentModal = function() {
      if (!currentUser.isAdmin) return;
      document.getElementById('modal-title').textContent = "ASSIGN / UPDATE ATTACHMENT";
      document.getElementById('modal-body').innerHTML = `
        <form onsubmit="saveAttachmentEntry(event)" class="space-y-3">
          <div>
            <label class="block text-xs font-bold mb-1">Attachment Entity Type</label>
            <select id="att-entity-type" onchange="toggleAttachmentTargetSelect()" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold">
              <option value="PERSONNEL">Personnel (Staff)</option>
              <option value="VEHICLE">Vehicle (Fleet)</option>
            </select>
          </div>
          <div id="att-pers-wrap">
            <label class="block text-xs font-bold mb-1">Select Personnel *</label>
            <select id="att-pers-select" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold">
              ${state.personnel.map(p => `<option value="${p.forceNo}">${p.rank} ${p.name} (${p.forceNo})</option>`).join('')}
            </select>
          </div>
          <div id="att-veh-wrap" class="hidden">
            <label class="block text-xs font-bold mb-1">Select Vehicle *</label>
            <select id="att-veh-select" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold">
              ${state.vehicles.map(v => `<option value="${v.id}">${v.regNo} — ${v.type}</option>`).join('')}
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold mb-1">Attachment Direction *</label>
            <select id="att-direction" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold">
              <option value="GC Agartala → Other Office">GC Agartala → Other Office (Out)</option>
              <option value="Other Office → GC Agartala">Other Office → GC Agartala (In)</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold mb-1">Office / Unit / Sector Name *</label>
            <input type="text" id="att-office" required placeholder="e.g. IGP Tripura Sector / DIG Range AGT / 71 Bn" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold" />
          </div>
          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label class="block text-xs font-bold mb-1">Order / Signal No.</label>
              <input type="text" id="att-order" placeholder="Signal / Movement Order" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold" />
            </div>
            <div>
              <label class="block text-xs font-bold mb-1">Attachment Date</label>
              <input type="date" id="att-date" value="${getTodayStr()}" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold" />
            </div>
          </div>
          <button type="submit" class="w-full py-3 rounded-xl bg-purple-700 text-white font-extrabold text-xs">SAVE & BROADCAST ATTACHMENT</button>
        </form>
      `;
      openModal();
    };

    window.toggleAttachmentTargetSelect = function() {
      const type = document.getElementById('att-entity-type').value;
      document.getElementById('att-pers-wrap').classList.toggle('hidden', type !== 'PERSONNEL');
      document.getElementById('att-veh-wrap').classList.toggle('hidden', type !== 'VEHICLE');
    };

    window.saveAttachmentEntry = async function(e) {
      e.preventDefault();
      const type = document.getElementById('att-entity-type').value;
      const attachDirection = document.getElementById('att-direction').value;
      const attachOffice = document.getElementById('att-office').value.trim();
      const attachOrder = document.getElementById('att-order').value.trim();
      const attachDate = document.getElementById('att-date').value;

      try {
        if (type === 'PERSONNEL') {
          const forceNo = document.getElementById('att-pers-select').value;
          const p = state.personnel.find(x => x.forceNo === forceNo);
          await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'personnel', forceNo), {
            status: 'Attach Duty', attachDirection, attachOffice, attachOrder, attachDate
          });
          await broadcastActivity("Personnel Attachment", `${p.rank} ${p.name} marked ${attachDirection} (${attachOffice})`);
        } else {
          const vehId = document.getElementById('att-veh-select').value;
          const v = state.vehicles.find(x => x.id === vehId);
          await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'vehicles', vehId), {
            status: 'Attached', attachDirection, attachOffice, attachOrder, attachDate
          });
          await broadcastActivity("Vehicle Attachment", `${v.regNo} marked ${attachDirection} (${attachOffice})`);
        }
        closeModal();
        showToast("Attachment Saved", "Live attachment register updated.", "success");
      } catch (err) {
        showToast("Error", err.message, "error");
      }
    };

    window.clearPersonnelAttachment = async function(forceNo) {
      await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'personnel', forceNo), {
        status: 'Present', attachDirection: '', attachOffice: '', attachOrder: '', attachDate: ''
      });
      showToast("Released", "Personnel returned to Present strength.", "info");
    };

    window.clearVehicleAttachment = async function(vehId) {
      await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'vehicles', vehId), {
        status: 'On Road / Available', attachDirection: '', attachOffice: '', attachOrder: '', attachDate: ''
      });
      showToast("Released", "Vehicle returned to On Road fleet.", "info");
    };

    // ==================== 13. DOCUMENTS & ORDERS UPLOAD ====================
    function renderDocumentsList() {
      const listEl = document.getElementById('documents-list');
      if (state.documents.length === 0) {
        listEl.innerHTML = `<div class="bg-white p-6 rounded-2xl text-center text-xs text-slate-400">No official circulars or documents uploaded yet.</div>`;
        return;
      }

      listEl.innerHTML = state.documents.map(d => `
        <div class="bg-white p-4 rounded-2xl shadow-sm border border-slate-200 space-y-2">
          <div class="flex items-start justify-between gap-2">
            <div>
              <span class="px-2 py-0.5 rounded bg-amber-100 text-amber-900 text-[10px] font-extrabold uppercase">${d.category || 'Order'}</span>
              <span class="text-[11px] font-bold text-slate-400 ml-2">${formatDisplayDate(d.date)}</span>
              <h4 class="text-sm font-extrabold text-slate-900 mt-1">${d.title}</h4>
            </div>
            ${currentUser && currentUser.isAdmin ? `
              <button onclick="deleteDocument('${d.id}')" class="p-2 rounded-lg bg-rose-50 text-rose-600 text-xs"><i class="fa-solid fa-trash"></i></button>
            ` : ''}
          </div>
          <p class="text-xs text-slate-600 leading-relaxed">${d.description || ''}</p>
          ${d.fileData ? `
            <div class="pt-2">
              ${d.fileData.startsWith('data:image')
                ? `<img src="${d.fileData}" class="w-full max-h-60 object-contain rounded-xl border mb-2" />`
                : ''}
              <a href="${d.fileData}" download="${d.fileName || 'GC_AGT_MT_Doc'}" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-slate-900 text-amber-300 text-xs font-bold">
                <i class="fa-solid fa-download"></i> Download Attachment (${d.fileName || 'File'})
              </a>
            </div>
          ` : ''}
          <div class="pt-2 border-t border-slate-100 flex items-center justify-between text-[11px]">
            <span class="text-slate-400">Posted by: ${d.postedBy}</span>
            <a href="https://wa.me/?text=${encodeURIComponent(`*GC AGT MT ORDER*\n*${d.title}*\nDate: ${formatDisplayDate(d.date)}\n${d.description}`)}" target="_blank" class="text-emerald-700 font-bold">
              <i class="fa-brands fa-whatsapp"></i> Share Notice
            </a>
          </div>
        </div>
      `).join('');
    }

    window.openUploadDocModal = function() {
      if (!currentUser.isAdmin) return;
      document.getElementById('modal-title').textContent = "POST OFFICIAL ORDER / UPLOAD DOC";
      document.getElementById('modal-body').innerHTML = `
        <form onsubmit="submitNewDocument(event)" class="space-y-3">
          <div>
            <label class="block text-xs font-bold mb-1">Order / Circular Title *</label>
            <input type="text" id="doc-title" required placeholder="e.g. Monthly MT Vehicle Inspection Order" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold" />
          </div>
          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label class="block text-xs font-bold mb-1">Category</label>
              <select id="doc-cat" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold">
                <option value="Standing Order">Standing Order</option>
                <option value="Daily Detailment">Daily Detailment</option>
                <option value="Vehicle Inspection">Vehicle Inspection</option>
                <option value="Circular / Notice">Circular / Notice</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-bold mb-1">Order Date</label>
              <input type="date" id="doc-date" value="${getTodayStr()}" class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-bold" />
            </div>
          </div>
          <div>
            <label class="block text-xs font-bold mb-1">Message / Order Details *</label>
            <textarea id="doc-desc" rows="3" required placeholder="Write official instructions for all MT personnel..." class="w-full p-2.5 rounded-xl border border-slate-300 text-xs font-semibold"></textarea>
          </div>
          <div>
            <label class="block text-xs font-bold mb-1">Attach Image / Document (Optional)</label>
            <input type="file" id="doc-file" accept="image/*,.pdf" class="w-full text-xs" />
          </div>
          <button type="submit" class="w-full py-3 rounded-xl bg-amber-600 text-white font-extrabold text-xs">PUBLISH & NOTIFY ALL PERSONNEL</button>
        </form>
      `;
      openModal();
    };

    window.submitNewDocument = async function(e) {
      e.preventDefault();
      const title = document.getElementById('doc-title').value.trim();
      const category = document.getElementById('doc-cat').value;
      const date = document.getElementById('doc-date').value;
      const description = document.getElementById('doc-desc').value.trim();
      const fileInp = document.getElementById('doc-file').files[0];

      let fileData = "";
      let fileName = "";
      if (fileInp) {
        fileName = fileInp.name;
        if (fileInp.type.startsWith('image/')) {
          fileData = await compressImageToDataUrl(fileInp, 680);
        } else {
          fileData = await new Promise((res) => {
            const r = new FileReader();
            r.onload = () => res(r.result);
            r.readAsDataURL(fileInp);
          });
        }
      }

      try {
        await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'documents'), {
          title, category, date, description, fileData, fileName,
          postedBy: `${currentUser.rank} ${currentUser.name}`,
          timestamp: Date.now()
        });
        closeModal();
        showToast("Order Published", "Broadcasted live to all MT personnel.", "success");
        await broadcastActivity("New MT Order Posted", title);
      } catch (err) {
        showToast("Upload Error", err.message, "error");
      }
    };

    window.deleteDocument = async function(docId) {
      if (!currentUser.isAdmin) return;
      await deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', 'documents', docId));
      showToast("Deleted", "Document removed.", "info");
    };

    // ==================== 14. ACCOUNT, PASSWORD CHANGE & NOTIFICATIONS MODAL ====================
    window.openAccountModal = function() {
      const p = currentUser;
      document.getElementById('modal-title').textContent = "USER ACCOUNT & SECURITY";
      document.getElementById('modal-body').innerHTML = `
        <div class="bg-slate-900 text-white p-4 rounded-2xl">
          <p class="text-xs text-amber-300 font-bold uppercase">${p.isAdmin ? 'PRIMARY ADMIN ACCOUNT' : 'CRPF PERSONNEL ACCOUNT'}</p>
          <h4 class="text-base font-extrabold mt-0.5">${p.rank} ${p.name}</h4>
          <p class="text-xs text-slate-300 font-mono">Force No: ${p.forceNo} • Mobile: ${p.mobile}</p>
        </div>

        <form onsubmit="changeOwnPassword(event)" class="bg-slate-50 p-3.5 rounded-2xl border border-slate-200 space-y-3">
          <h5 class="text-xs font-black uppercase text-slate-800"><i class="fa-solid fa-key mr-1 text-amber-600"></i> Change Your Login Password</h5>
          <div>
            <label class="block text-[11px] font-bold mb-1">New Password *</label>
            <input type="text" id="self-new-pwd" required minlength="4" placeholder="Enter new password" class="w-full p-2.5 rounded-xl border border-slate-300 bg-white text-xs font-bold" />
          </div>
          <button type="submit" class="w-full py-2.5 rounded-xl bg-slate-900 text-amber-300 font-extrabold text-xs">UPDATE MY PASSWORD</button>
        </form>

        ${p.isAdmin ? `
          <div class="bg-amber-50 border border-amber-200 p-3.5 rounded-2xl space-y-2">
            <h5 class="text-xs font-black uppercase text-amber-900"><i class="fa-solid fa-crown mr-1"></i> Admin Privileges Active</h5>
            <p class="text-xs text-slate-700">You have full authority to manage all 49 personnel, 42 vehicles, duty rosters, attachments, documents, password resets, and role transfers.</p>
          </div>
        ` : ''}

        <button onclick="logoutUser()" class="w-full py-3 rounded-xl bg-rose-600 text-white font-extrabold text-xs flex items-center justify-center gap-2">
          <i class="fa-solid fa-right-from-bracket"></i> LOGOUT FROM DEVICE
        </button>
      `;
      openModal();
    };

    window.changeOwnPassword = async function(e) {
      e.preventDefault();
      const newPwd = document.getElementById('self-new-pwd').value.trim();
      try {
        await updateDoc(doc(db, 'artifacts', appId, 'public', 'data', 'personnel', currentUser.forceNo), {
          password: newPwd
        });
        closeModal();
        showToast("Password Changed", "Your new password is active immediately.", "success");
      } catch (err) {
        showToast("Error", err.message, "error");
      }
    };

    window.openNotificationsModal = function() {
      document.getElementById('modal-title').textContent = "LIVE BROADCAST NOTIFICATIONS";
      document.getElementById('modal-body').innerHTML = state.activities.length === 0
        ? `<p class="text-xs text-slate-400 text-center py-4">No notifications yet.</p>`
        : `<div class="space-y-2.5">${state.activities.slice(0, 25).map(a => `
            <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs">
              <div class="flex justify-between font-bold text-slate-900">
                <span>${a.title}</span>
                <span class="text-[10px] text-slate-500">${a.timeStr || ''}</span>
              </div>
              <p class="text-slate-600 mt-0.5">${a.detail}</p>
              <p class="text-[10px] text-emerald-700 font-semibold mt-0.5">By: ${a.actor}</p>
            </div>
          `).join('')}</div>`;
      openModal();
    };

    window.openModal = function() {
      document.getElementById('modal-backdrop').classList.remove('hidden');
    };
    window.closeModal = function() {
      document.getElementById('modal-backdrop').classList.add('hidden');
    };

    // ==================== 15. CLEAN PDF EXPORT & DIRECT WHATSAPP SHARING ====================
    function createCleanPDF(title, subtitle) {
      const { jsPDF } = window.jspdf;
      const doc = new jsPDF({ orientation: 'portrait', unit: 'mm', format: 'a4' });
      doc.setFont('helvetica', 'bold');
      doc.setFontSize(13);
      doc.text("GROUP CENTRE CRPF AGARTALA (WEST TRIPURA)", 105, 14, { align: 'center' });
      doc.setFontSize(11);
      doc.text(title.toUpperCase(), 105, 21, { align: 'center' });
      if (subtitle) {
        doc.setFont('helvetica', 'normal');
        doc.setFontSize(9);
        doc.text(subtitle, 105, 27, { align: 'center' });
      }
      return doc;
    }

    function openWhatsAppText(text) {
      const url = `https://wa.me/?text=${encodeURIComponent(text)}`;
      window.open(url, '_blank');
    }

    // 1. Parade State PDF & WA
    window.exportParadePDF = function() {
      const P = state.personnel;
      const V = state.vehicles;
      const doc = createCleanPDF("MT PLATOON PARADE & FLEET STATE", `Date: ${formatDisplayDate(getTodayStr())}`);
      doc.autoTable({
        startY: 33,
        head: [['CATEGORY', 'TOTAL', 'PRESENT / ON ROAD', 'ON DUTY / OUT', 'LEAVE / OFF-ROAD', 'ATTACH / CBP / COURSE']],
        body: [
          [
            'MT PERSONNEL',
            P.length,
            P.filter(x => x.status === 'Present').length,
            P.filter(x => x.status === 'On Duty').length,
            P.filter(x => x.status === 'Leave').length,
            `Attach: ${P.filter(x => x.status === 'Attach Duty').length} | Course: ${P.filter(x => x.status === 'Course').length}`
          ],
          [
            'MT FLEET VEHICLES',
            V.length,
            V.filter(x => x.status === 'On Road / Available').length,
            V.filter(x => x.status === 'On Duty / Out').length,
            `Off-Road: ${V.filter(x => x.status === 'Off-Road').length}`,
            `CBP: ${V.filter(x => x.status === 'Under CBP').length} | Attach: ${V.filter(x => x.status === 'Attached').length}`
          ]
        ],
        theme: 'grid',
        styles: { fontSize: 9, halign: 'center' }
      });
      doc.save(`GC_AGT_MT_Parade_${getTodayStr()}.pdf`);
      showToast("PDF Downloaded", "Parade & Fleet State PDF saved.", "success");
    };

    window.shareParadeWhatsApp = function() {
      const P = state.personnel;
      const V = state.vehicles;
      const msg = `*GC CRPF AGARTALA - MT PARADE & FLEET STATE*\nDate: ${formatDisplayDate(getTodayStr())}\n\n` +
        `*PERSONNEL (${P.length}):*\n` +
        `• Present: ${P.filter(x => x.status === 'Present').length}\n` +
        `• On Duty: ${P.filter(x => x.status === 'On Duty').length}\n` +
        `• Leave: ${P.filter(x => x.status === 'Leave').length}\n` +
        `• Attach Duty: ${P.filter(x => x.status === 'Attach Duty').length}\n` +
        `• Course: ${P.filter(x => x.status === 'Course').length}\n\n` +
        `*FLEET VEHICLES (${V.length}):*\n` +
        `• On Road: ${V.filter(x => x.status === 'On Road / Available').length}\n` +
        `• Out on Duty: ${V.filter(x => x.status === 'On Duty / Out').length}\n` +
        `• Off-Road: ${V.filter(x => x.status === 'Off-Road').length}\n` +
        `• Under CBP: ${V.filter(x => x.status === 'Under CBP').length}\n` +
        `• Attached: ${V.filter(x => x.status === 'Attached').length}`;
      openWhatsAppText(msg);
    };

    // 2. Duty Roster PDF & WA
    window.exportDutyPDF = function() {
      const d = currentDutyDraft;
      const nextStr = getNextDayStr(d.date);
      const doc = createCleanPDF(
        "PETROL PUMP GUARD DUTY GC CRPF ADARINI AGARTALA (TRIPURA WEST)",
        `AS ON DATE ${formatDisplayDate(d.date)} TO ${formatDisplayDate(nextStr)}`
      );

      doc.autoTable({
        startY: 33,
        head: [['SR NO.', 'FORCE NO.', 'RANK', 'NAME', 'DUTY']],
        body: d.guardRows.map((r, i) => [`${i + 1}.`, r.forceNo, r.rank, r.name, r.slot]),
        theme: 'grid',
        styles: { fontSize: 9, textColor: 20 },
        headStyles: { fillColor: [230, 230, 230], textColor: 10, fontStyle: 'bold' }
      });

      let y = doc.lastAutoTable.finalY + 7;
      doc.setFont('helvetica', 'bold');
      doc.setFontSize(10);
      doc.text(`TIME - ${d.guardTime}`, 105, y, { align: 'center' });

      y += 9;
      doc.text("MT PARK DUTY", 105, y, { align: 'center' });

      doc.autoTable({
        startY: y + 3,
        head: [['SR. NO.', 'FORCE NO.', 'RANK', 'NAME', 'TIME']],
        body: d.parkRows.map((r, i) => [`${i + 1}.`, r.forceNo, r.rank, r.name, r.time]),
        theme: 'grid',
        styles: { fontSize: 9, textColor: 20 },
        headStyles: { fillColor: [230, 230, 230], textColor: 10, fontStyle: 'bold' }
      });

      y = doc.lastAutoTable.finalY + 18;
      doc.text(d.signatoryRank || "MT/HC", 175, y, { align: 'center' });
      doc.text(d.signatoryName || "DEBASHISH DEB", 175, y + 5, { align: 'center' });

      doc.save(`GC_AGT_MT_Duty_${d.date}.pdf`);
      showToast("Duty PDF Saved", "Clean official Duty Roster PDF downloaded.", "success");
    };

    window.shareDutyWhatsApp = function() {
      const d = currentDutyDraft;
      const nextStr = getNextDayStr(d.date);
      let msg = `*PETROL PUMP GUARD DUTY GC CRPF ADARINI AGARTALA*\n*DATE: ${formatDisplayDate(d.date)} TO ${formatDisplayDate(nextStr)}*\n\n`;
      d.guardRows.forEach((r, i) => {
        msg += `${i + 1}. ${r.forceNo} ${r.rank} ${r.name} — *${r.slot}*\n`;
      });
      msg += `*TIME: ${d.guardTime}*\n\n*MT PARK DUTY:*\n`;
      d.parkRows.forEach((r, i) => {
        msg += `${i + 1}. ${r.forceNo} ${r.rank} ${r.name} (${r.time})\n`;
      });
      msg += `\nSd/-\n*${d.signatoryRank} ${d.signatoryName}*`;
      openWhatsAppText(msg);
    };

    // 3. Vehicle IN/OUT PDF & WA
    window.exportInOutPDF = function() {
      const filterDate = document.getElementById('inout-date-filter').value;
      const logs = filterDate ? state.inoutLogs.filter(l => l.outDate === filterDate || l.inDate === filterDate) : state.inoutLogs;
      const doc = createCleanPDF("VEHICLE GATE IN / OUT MOVEMENT LOG", filterDate ? `Date: ${formatDisplayDate(filterDate)}` : "Complete Movement Register");
      doc.autoTable({
        startY: 33,
        head: [['REG NO', 'TYPE', 'DRIVER', 'PURPOSE', 'OUT TIME', 'IN TIME', 'KM (OPEN/CLOSE)']],
        body: logs.map(l => [
          l.regNo, l.vehicleType, `${l.driverRank} ${l.driverName}`, l.purpose,
          `${formatDisplayDate(l.outDate)} ${l.outTime}`,
          l.inDate ? `${formatDisplayDate(l.inDate)} ${l.inTime}` : 'STILL OUT',
          `${l.openKm} / ${l.closeKm || '-'}`
        ]),
        theme: 'grid',
        styles: { fontSize: 8 }
      });
      doc.save(`GC_AGT_MT_InOut_${filterDate || getTodayStr()}.pdf`);
      showToast("PDF Saved", "Vehicle IN/OUT Log PDF downloaded.", "success");
    };

    window.shareInOutWhatsApp = function() {
      const active = state.inoutLogs.filter(l => l.status === 'OUT');
      let msg = `*GC AGT MT - VEHICLES CURRENTLY OUT (${active.length})*\nDate: ${formatDisplayDate(getTodayStr())}\n\n`;
      if (active.length === 0) msg += "All vehicles are currently IN MT Park.";
      active.forEach((l, i) => {
        msg += `${i + 1}. *${l.regNo}* (${l.vehicleType}) — ${l.driverRank} ${l.driverName} | OUT: ${l.outTime} | ${l.purpose}\n`;
      });
      openWhatsAppText(msg);
    };

    // 4. Vehicles Fleet PDF & WA
    window.exportVehiclesPDF = function() {
      const doc = createCleanPDF("MT PLATOON FLEET INVENTORY (42 VEHICLES)", `As on ${formatDisplayDate(getTodayStr())}`);
      doc.autoTable({
        startY: 33,
        head: [['SL', 'REG NO.', 'TYPE OF VEHICLE', 'MODEL', 'STATUS', 'REMARKS']],
        body: state.vehicles.map((v, i) => [i + 1, v.regNo, v.type, v.year, v.status, v.defectReason || v.attachOffice || '-']),
        theme: 'grid',
        styles: { fontSize: 8 }
      });
      doc.save(`GC_AGT_MT_Fleet_${getTodayStr()}.pdf`);
    };

    window.shareVehiclesWhatsApp = function() {
      const V = state.vehicles;
      let msg = `*GC AGT MT FLEET SUMMARY (${V.length})*\n` +
        `On Road: ${V.filter(x => x.status === 'On Road / Available').length} | Out: ${V.filter(x => x.status === 'On Duty / Out').length} | Off-Road: ${V.filter(x => x.status === 'Off-Road').length} | CBP: ${V.filter(x => x.status === 'Under CBP').length}`;
      openWhatsAppText(msg);
    };

    // 5. Personnel PDF & WA
    window.exportPersonnelPDF = function() {
      const doc = createCleanPDF("NOMINAL ROLL MT PLATOON GC CRPF AGARTALA", `As on ${formatDisplayDate(getTodayStr())}`);
      doc.autoTable({
        startY: 33,
        head: [['SL', 'FORCE NO.', 'RANK', 'NAME', 'MOBILE', 'STATUS']],
        body: state.personnel.map((p, i) => [i + 1, p.forceNo, p.rank, p.name, p.mobile, p.status]),
        theme: 'grid',
        styles: { fontSize: 8 }
      });
      doc.save(`GC_AGT_MT_NominalRoll_${getTodayStr()}.pdf`);
    };

    window.sharePersonnelWhatsApp = function() {
      const P = state.personnel;
      let msg = `*GC AGT MT NOMINAL ROLL (${P.length})*\n` +
        `Present: ${P.filter(x => x.status === 'Present').length} | On Duty: ${P.filter(x => x.status === 'On Duty').length} | Leave: ${P.filter(x => x.status === 'Leave').length} | Attach: ${P.filter(x => x.status === 'Attach Duty').length}`;
      openWhatsAppText(msg);
    };

    // 6. Attachments PDF & WA
    window.exportAttachmentsPDF = function() {
      const ap = state.personnel.filter(p => p.status === 'Attach Duty' || p.attachOffice);
      const av = state.vehicles.filter(v => v.status === 'Attached' || v.attachOffice);
      const doc = createCleanPDF("MT ATTACHMENT RETURN (GC AGARTALA)", `As on ${formatDisplayDate(getTodayStr())}`);
      doc.autoTable({
        startY: 33,
        head: [['CATEGORY', 'PARTICULARS', 'DIRECTION', 'OFFICE / UNIT', 'ORDER / DATE']],
        body: [
          ...ap.map(p => ['PERSONNEL', `${p.forceNo} ${p.rank} ${p.name}`, p.attachDirection, p.attachOffice, `${p.attachOrder} (${formatDisplayDate(p.attachDate)})`]),
          ...av.map(v => ['VEHICLE', `${v.regNo} (${v.type})`, v.attachDirection, v.attachOffice, `${v.attachOrder} (${formatDisplayDate(v.attachDate)})`])
        ],
        theme: 'grid',
        styles: { fontSize: 8 }
      });
      doc.save(`GC_AGT_MT_Attachments_${getTodayStr()}.pdf`);
    };

    window.shareAttachmentsWhatsApp = function() {
      const ap = state.personnel.filter(p => p.status === 'Attach Duty' || p.attachOffice);
      const av = state.vehicles.filter(v => v.status === 'Attached' || v.attachOffice);
      let msg = `*GC AGT MT ATTACHMENT LIST*\n\n*Personnel (${ap.length}):*\n`;
      ap.forEach(p => msg += `• ${p.rank} ${p.name}: ${p.attachDirection} (${p.attachOffice})\n`);
      msg += `\n*Vehicles (${av.length}):*\n`;
      av.forEach(v => msg += `• ${v.regNo}: ${v.attachDirection} (${v.attachOffice})\n`);
      openWhatsAppText(msg);
    };

    // Boot Application
    window.addEventListener('DOMContentLoaded', initApp);
  </script>
</body>
</html>
```
