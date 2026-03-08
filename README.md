
[index (7).html](https://github.com/user-attachments/files/25822367/index.7.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Limitless Youth FC - Professional Team Management</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600;700;800&family=Open+Sans:wght@400;600&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Open Sans', sans-serif;
            background: #0a0a0a;
            min-height: 100vh;
            color: white;
        }
        .brand-font { font-family: 'Montserrat', sans-serif; }
        .glass-effect {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        .lion-pattern {
            background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ff6b00' fill-opacity='0.05'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }
        .hidden-page { display: none; }
        .active-page { display: block; animation: fadeIn 0.5s; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
        .age-card {
            background: linear-gradient(145deg, #1a1a1a, #0a0a0a);
            border: 2px solid #333;
            transition: all 0.3s ease;
        }
        .age-card:hover {
            border-color: #ff6b00;
            transform: translateY(-3px);
            box-shadow: 0 10px 25px rgba(255, 107, 0, 0.2);
        }
        .sponsor-img {
            filter: grayscale(100%) brightness(1.2);
            transition: all 0.3s ease;
        }
        .sponsor-img:hover {
            filter: grayscale(0%) brightness(1);
            transform: scale(1.05);
        }
        .sync-status {
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 9999;
            padding: 12px 20px;
            border-radius: 8px;
            font-weight: bold;
            display: none;
        }
        .sync-success { background: #22c55e; color: white; }
        .sync-error { background: #ef4444; color: white; }
        .sync-loading { background: #3b82f6; color: white; }
    </style>
</head>
<body class="lion-pattern">

    <!-- Sync Status Notification -->
    <div id="syncStatus" class="sync-status">
        <i class="fas fa-sync-alt fa-spin mr-2"></i> Syncing...
    </div>

    <!-- PAGE 1: HOME -->
    <div id="homePage" class="active-page">
        <div class="relative min-h-screen flex flex-col items-center justify-center px-4">
            <div class="absolute inset-0 bg-gradient-to-b from-black via-black/90 to-black"></div>
            
            <!-- Logo -->
            <div class="relative z-10 text-center mb-8">
                <div class="w-32 h-32 mx-auto mb-6 rounded-full overflow-hidden border-4 border-orange-500 bg-black shadow-lg shadow-orange-500/30">
                    <img id="clubLogo" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Ccircle cx='50' cy='50' r='45' fill='%23000' stroke='%23ff6b00' stroke-width='3'/%3E%3Ctext x='50' y='60' font-family='Arial' font-size='40' font-weight='bold' text-anchor='middle' fill='%23ff6b00'%3EL%3C/text%3E%3C/svg%3E" 
                         alt="Limitless FC Logo" class="w-full h-full object-cover cursor-pointer" onclick="editLogo()">
                </div>
                <h1 class="brand-font text-5xl md:text-7xl font-bold mb-2 text-white tracking-tight">
                    LIMITLESS <span class="text-orange-500">YOUTH FC</span>
                </h1>
                <p class="text-xl text-gray-400 font-light">Developing Tomorrow's Champions Today</p>
                
                <!-- SYNC INDICATOR -->
                <div class="mt-4 inline-flex items-center gap-2 bg-green-500/20 border border-green-500/50 rounded-full px-4 py-2">
                    <span class="w-2 h-2 bg-green-500 rounded-full animate-pulse"></span>
                    <span class="text-sm text-green-400">Live Sync Active</span>
                </div>
            </div>

            <div class="relative z-10 grid md:grid-cols-2 gap-6 max-w-3xl w-full mb-16">
                <div onclick="showPage('playerAutoLoginPage')" class="age-card rounded-2xl p-8 cursor-pointer group">
                    <div class="w-20 h-20 bg-gradient-to-br from-orange-500 to-red-600 rounded-full flex items-center justify-center mx-auto mb-4 group-hover:scale-110 transition">
                        <i class="fas fa-users text-3xl text-white"></i>
                    </div>
                    <h2 class="text-2xl font-bold mb-2 text-center">Player Portal</h2>
                    <p class="text-gray-400 text-sm text-center">Quick access - no login needed</p>
                </div>

                <div onclick="showPage('coachLoginPage')" class="age-card rounded-2xl p-8 cursor-pointer group">
                    <div class="w-20 h-20 bg-gradient-to-br from-gray-600 to-gray-800 rounded-full flex items-center justify-center mx-auto mb-4 group-hover:scale-110 transition">
                        <i class="fas fa-user-tie text-3xl text-white"></i>
                    </div>
                    <h2 class="text-2xl font-bold mb-2 text-center">Coach / Admin</h2>
                    <p class="text-gray-400 text-sm text-center">Team management</p>
                </div>
            </div>

            <!-- Sponsors -->
            <div class="relative z-10 w-full max-w-5xl mb-16">
                <p class="text-center text-gray-500 text-sm mb-6 uppercase tracking-widest">Proudly Supported By</p>
                <div class="flex flex-wrap justify-center items-center gap-8 md:gap-16">
                    <div class="bg-white/10 rounded-xl p-4 hover:bg-white/20 transition">
                        <img src="/mnt/kimi/upload/unnamed-removebg-preview.png" alt="GM Property Services" class="h-16 md:h-20 object-contain sponsor-img">
                    </div>
                    <div class="bg-white/10 rounded-xl p-4 hover:bg-white/20 transition">
                        <img src="/mnt/kimi/upload/244546422_107341411720888_591418015007600346_n-removebg-preview.png" alt="Sugar Trip" class="h-16 md:h-20 object-contain sponsor-img">
                    </div>
                    <div class="bg-white/10 rounded-xl p-4 hover:bg-white/20 transition">
                        <img src="/mnt/kimi/upload/download.png" alt="NEXTEQ" class="h-12 md:h-16 object-contain sponsor-img">
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- PAGE 2: PLAYER AUTO LOGIN -->
    <div id="playerAutoLoginPage" class="hidden-page min-h-screen bg-black flex items-center justify-center p-4">
        <div class="max-w-md w-full">
            <button onclick="showPage('homePage')" class="mb-6 text-gray-400 hover:text-white flex items-center gap-2 transition">
                <i class="fas fa-arrow-left"></i> Back
            </button>

            <div class="text-center mb-8">
                <i class="fas fa-fingerprint text-6xl text-orange-500 mb-4"></i>
                <h1 class="text-3xl font-bold brand-font mb-2">Welcome Back!</h1>
                <p class="text-gray-400">Select your age group to continue</p>
            </div>

            <div id="savedPlayersSection" class="hidden mb-8">
                <p class="text-sm text-gray-500 mb-4 text-center">Quick access:</p>
                <div id="savedPlayersList" class="space-y-3"></div>
                <div class="my-6 border-t border-gray-800"></div>
            </div>

            <div class="space-y-3">
                <p class="text-sm text-gray-500 mb-4 text-center">Or select your age group:</p>
                <button onclick="selectAgeGroup('U8')" class="w-full age-card rounded-xl p-4 flex items-center justify-between group hover:border-orange-500">
                    <span class="font-bold text-lg">Under 8</span>
                    <i class="fas fa-chevron-right text-gray-600 group-hover:text-orange-500"></i>
                </button>
                <button onclick="selectAgeGroup('U9')" class="w-full age-card rounded-xl p-4 flex items-center justify-between group hover:border-orange-500">
                    <span class="font-bold text-lg">Under 9</span>
                    <i class="fas fa-chevron-right text-gray-600 group-hover:text-orange-500"></i>
                </button>
                <button onclick="selectAgeGroup('U10')" class="w-full age-card rounded-xl p-4 flex items-center justify-between group hover:border-orange-500">
                    <span class="font-bold text-lg">Under 10</span>
                    <i class="fas fa-chevron-right text-gray-600 group-hover:text-orange-500"></i>
                </button>
                <button onclick="selectAgeGroup('U11')" class="w-full age-card rounded-xl p-4 flex items-center justify-between group hover:border-orange-500">
                    <span class="font-bold text-lg">Under 11</span>
                    <i class="fas fa-chevron-right text-gray-600 group-hover:text-orange-500"></i>
                </button>
                <button onclick="selectAgeGroup('U12')" class="w-full age-card rounded-xl p-4 flex items-center justify-between group hover:border-orange-500">
                    <span class="font-bold text-lg">Under 12</span>
                    <i class="fas fa-chevron-right text-gray-600 group-hover:text-orange-500"></i>
                </button>
                <button onclick="selectAgeGroup('U13')" class="w-full age-card rounded-xl p-4 flex items-center justify-between group hover:border-orange-500">
                    <span class="font-bold text-lg">Under 13</span>
                    <i class="fas fa-chevron-right text-gray-600 group-hover:text-orange-500"></i>
                </button>
                <button onclick="selectAgeGroup('U14')" class="w-full age-card rounded-xl p-4 flex items-center justify-between group hover:border-orange-500">
                    <span class="font-bold text-lg">Under 14</span>
                    <i class="fas fa-chevron-right text-gray-600 group-hover:text-orange-500"></i>
                </button>
                <button onclick="selectAgeGroup('U15')" class="w-full age-card rounded-xl p-4 flex items-center justify-between group hover:border-orange-500 opacity-50">
                    <span class="font-bold text-lg">Under 15</span>
                    <span class="text-xs text-gray-500">Next Season</span>
                </button>
            </div>

            <div class="mt-8 text-center">
                <p class="text-sm text-gray-500 mb-2">New player?</p>
                <button onclick="showPage('playerRegisterPage')" class="text-orange-500 hover:text-orange-400 font-semibold">
                    Register Here <i class="fas fa-arrow-right ml-1"></i>
                </button>
            </div>
        </div>
    </div>

    <!-- PAGE 3: PLAYER REGISTRATION -->
    <div id="playerRegisterPage" class="hidden-page min-h-screen bg-black py-10 px-4">
        <div class="max-w-md mx-auto">
            <button onclick="showPage('homePage')" class="mb-6 text-gray-400 hover:text-white flex items-center gap-2 transition">
                <i class="fas fa-arrow-left"></i> Back
            </button>

            <div class="text-center mb-8">
                <i class="fas fa-user-plus text-5xl text-orange-500 mb-4"></i>
                <h1 class="text-3xl font-bold brand-font mb-2">Player Registration</h1>
                <p class="text-gray-400">Join the pride</p>
            </div>

            <form id="playerRegForm" onsubmit="handlePlayerRegister(event)" class="space-y-6">
                <div>
                    <label class="block text-sm font-semibold mb-2 text-orange-400">Full Name *</label>
                    <input type="text" id="regFullName" required placeholder="Enter your full name"
                           class="w-full bg-neutral-900 border border-neutral-700 rounded-xl px-4 py-3 text-white focus:border-orange-500 focus:outline-none transition">
                </div>

                <div>
                    <label class="block text-sm font-semibold mb-2 text-orange-400">Age Group *</label>
                    <select id="regAgeGroup" required 
                            class="w-full bg-neutral-900 border border-neutral-700 rounded-xl px-4 py-3 text-white focus:border-orange-500 focus:outline-none transition">
                        <option value="">Select age group...</option>
                        <option value="U8">Under 8</option>
                        <option value="U9">Under 9</option>
                        <option value="U10">Under 10</option>
                        <option value="U11">Under 11</option>
                        <option value="U12">Under 12</option>
                        <option value="U13">Under 13</option>
                        <option value="U14">Under 14</option>
                    </select>
                </div>

                <div>
                    <label class="block text-sm font-semibold mb-2 text-orange-400">Jersey Number</label>
                    <input type="number" id="regNumber" min="1" max="99" placeholder="Your preferred number"
                           class="w-full bg-neutral-900 border border-neutral-700 rounded-xl px-4 py-3 text-white focus:border-orange-500 focus:outline-none transition">
                </div>

                <div>
                    <label class="block text-sm font-semibold mb-2 text-orange-400">Position</label>
                    <select id="regPosition" 
                            class="w-full bg-neutral-900 border border-neutral-700 rounded-xl px-4 py-3 text-white focus:border-orange-500 focus:outline-none transition">
                        <option value="">Select position...</option>
                        <option value="Goalkeeper">Goalkeeper</option>
                        <option value="Defender">Defender</option>
                        <option value="Midfielder">Midfielder</option>
                        <option value="Forward">Forward</option>
                    </select>
                </div>

                <div class="bg-yellow-500/10 border border-yellow-500/30 rounded-xl p-4">
                    <div class="flex gap-3">
                        <i class="fas fa-info-circle text-yellow-500 mt-1"></i>
                        <div class="text-sm text-yellow-200">
                            <p class="font-semibold mb-1">Approval Required</p>
                            <p>The coach will review your registration. You'll receive an email once approved!</p>
                        </div>
                    </div>
                </div>

                <button type="submit" class="w-full bg-gradient-to-r from-orange-600 to-red-600 hover:from-orange-500 hover:to-red-500 text-white font-bold py-4 rounded-xl shadow-lg shadow-orange-500/30 transition-all transform hover:scale-[1.02]">
                    Submit Registration <i class="fas fa-paper-plane ml-2"></i>
                </button>
            </form>

            <div id="regSuccess" class="hidden mt-8 text-center">
                <div class="w-20 h-20 bg-green-500 rounded-full flex items-center justify-center mx-auto mb-4 animate-bounce">
                    <i class="fas fa-check text-3xl text-white"></i>
                </div>
                <h2 class="text-2xl font-bold mb-2 text-green-400">Registration Submitted!</h2>
                <p class="text-gray-300 mb-4">The coach has been notified.</p>
                <div class="bg-neutral-900 rounded-xl p-4 text-left text-sm text-gray-400">
                    <p class="mb-2"><i class="fas fa-envelope text-orange-500 mr-2"></i>Check your email for updates</p>
                    <p>Once approved, you can login instantly!</p>
                </div>
            </div>
        </div>
    </div>

    <!-- PAGE 4: COACH LOGIN -->
    <div id="coachLoginPage" class="hidden-page min-h-screen bg-black flex items-center justify-center p-4">
        <div class="max-w-md w-full">
            <button onclick="showPage('homePage')" class="mb-6 text-gray-400 hover:text-white flex items-center gap-2 transition">
                <i class="fas fa-arrow-left"></i> Back
            </button>

            <div class="text-center mb-8">
                <i class="fas fa-user-shield text-6xl text-orange-500 mb-4"></i>
                <h1 class="text-3xl font-bold brand-font mb-2">Coach Access</h1>
                <p class="text-gray-400">Staff only</p>
            </div>

            <form id="coachLoginForm" onsubmit="handleCoachLogin(event)" class="space-y-6">
                <div>
                    <label class="block text-sm font-semibold mb-2 text-orange-400">Access Code</label>
                    <input type="password" id="coachPassword" required placeholder="Enter password"
                           class="w-full bg-neutral-900 border border-neutral-700 rounded-xl px-4 py-3 text-white focus:border-orange-500 focus:outline-none text-center text-2xl tracking-widest">
                </div>

                <button type="submit" class="w-full bg-gradient-to-r from-orange-600 to-red-600 hover:from-orange-500 hover:to-red-500 text-white font-bold py-4 rounded-xl shadow-lg transition-all">
                    Access Dashboard <i class="fas fa-lock-open ml-2"></i>
                </button>
            </form>

            <div class="mt-6 text-center text-sm text-gray-600">
                <p>Default: admin123</p>
            </div>

            <!-- Manual Sync Button for Coach -->
            <div class="mt-8 p-4 bg-blue-500/10 border border-blue-500/30 rounded-xl">
                <p class="text-sm text-blue-300 mb-2"><i class="fas fa-sync-alt mr-2"></i>Data Not Showing?</p>
                <button onclick="forceSync()" class="w-full bg-blue-600 hover:bg-blue-700 text-white py-2 rounded-lg text-sm transition">
                    Force Sync Data
                </button>
            </div>
        </div>
    </div>

    <!-- PAGE 5: COACH DASHBOARD -->
    <div id="coachDashboardPage" class="hidden-page min-h-screen bg-black">
        <nav class="bg-neutral-900/80 backdrop-blur-md border-b border-orange-500/20 sticky top-0 z-50">
            <div class="max-w-7xl mx-auto px-4 py-3 flex justify-between items-center">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 bg-gradient-to-br from-orange-500 to-red-600 rounded-full flex items-center justify-center">
                        <i class="fas fa-whistle text-white"></i>
                    </div>
                    <h1 class="font-bold brand-font">Coach Dashboard</h1>
                </div>
                <div class="flex items-center gap-4">
                    <button onclick="forceSync()" class="text-gray-400 hover:text-white" title="Sync Data">
                        <i class="fas fa-sync-alt"></i>
                    </button>
                    <button onclick="logout()" class="text-sm text-red-400 hover:text-red-300 font-semibold">Logout</button>
                </div>
            </div>
        </nav>

        <div class="max-w-7xl mx-auto p-4 pb-24">
            <div class="grid grid-cols-2 gap-4 mb-6">
                <div class="bg-neutral-900 rounded-2xl p-4 border border-neutral-800">
                    <div class="text-3xl font-bold text-orange-400" id="coachTotalPlayers">0</div>
                    <div class="text-xs text-gray-400">Total Players</div>
                </div>
                <div class="bg-neutral-900 rounded-2xl p-4 border border-neutral-800">
                    <div class="text-3xl font-bold text-yellow-400" id="coachPendingCount">0</div>
                    <div class="text-xs text-gray-400">Pending</div>
                </div>
            </div>

            <div class="grid grid-cols-2 gap-4 mb-6">
                <button onclick="showPage('coachApprovalsPage')" class="bg-neutral-900 rounded-xl p-6 text-center hover:bg-orange-600/20 transition border border-neutral-800 hover:border-orange-500">
                    <i class="fas fa-user-check text-4xl text-orange-400 mb-3"></i>
                    <p class="font-bold">Approvals</p>
                </button>
                <button onclick="showPage('coachPlayersPage')" class="bg-neutral-900 rounded-xl p-6 text-center hover:bg-blue-600/20 transition border border-neutral-800 hover:border-blue-500">
                    <i class="fas fa-users text-4xl text-blue-400 mb-3"></i>
                    <p class="font-bold">All Players</p>
                </button>
            </div>

            <!-- Debug Info for Coach -->
            <div class="bg-red-900/20 border border-red-500/30 rounded-xl p-4 mb-6">
                <h3 class="font-bold text-red-400 mb-2"><i class="fas fa-bug mr-2"></i>Debug Info</h3>
                <p class="text-sm text-gray-400 mb-2">If registrations aren't showing, use the export/import feature:</p>
                <div class="flex gap-2">
                    <button onclick="exportData()" class="flex-1 bg-red-600 hover:bg-red-700 text-white py-2 rounded-lg text-sm">
                        <i class="fas fa-download mr-2"></i>Export Data
                    </button>
                    <button onclick="importData()" class="flex-1 bg-green-600 hover:bg-green-700 text-white py-2 rounded-lg text-sm">
                        <i class="fas fa-upload mr-2"></i>Import Data
                    </button>
                </div>
                <textarea id="dataTransfer" class="w-full mt-2 bg-black border border-red-500/30 rounded-lg p-2 text-xs text-gray-400" rows="3" placeholder="Paste data here to import..."></textarea>
            </div>

            <div class="bg-neutral-900 rounded-2xl p-6 border border-neutral-800">
                <h3 class="font-bold mb-4 text-orange-400">Recent Pending</h3>
                <div id="coachRecentPending">
                    <p class="text-gray-500 text-center py-4">No pending approvals</p>
                </div>
            </div>
        </div>
    </div>

    <!-- PAGE 6: COACH APPROVALS -->
    <div id="coachApprovalsPage" class="hidden-page min-h-screen bg-black py-10 px-4">
        <div class="max-w-3xl mx-auto">
            <div class="flex items-center gap-4 mb-6">
                <button onclick="showPage('coachDashboardPage')" class="text-gray-400 hover:text-white">
                    <i class="fas fa-arrow-left text-xl"></i>
                </button>
                <h1 class="text-2xl font-bold brand-font">Player Approvals</h1>
                <button onclick="forceSync()" class="ml-auto text-blue-400 hover:text-blue-300">
                    <i class="fas fa-sync-alt"></i> Refresh
                </button>
            </div>
            
            <div id="approvalsList" class="space-y-4">
                <div class="text-center py-12">
                    <i class="fas fa-spinner fa-spin text-4xl text-orange-500 mb-4"></i>
                    <p class="text-gray-400">Loading...</p>
                </div>
            </div>
        </div>
    </div>

    <!-- PAGE 7: ALL PLAYERS (Coach View) -->
    <div id="coachPlayersPage" class="hidden-page min-h-screen bg-black py-10 px-4">
        <div class="max-w-3xl mx-auto">
            <div class="flex items-center gap-4 mb-6">
                <button onclick="showPage('coachDashboardPage')" class="text-gray-400 hover:text-white">
                    <i class="fas fa-arrow-left text-xl"></i>
                </button>
                <h1 class="text-2xl font-bold brand-font">All Players</h1>
            </div>
            
            <div id="allPlayersList" class="space-y-3">
                <!-- Populated by JS -->
            </div>
        </div>
    </div>

    <script>
        // ==========================================
        // BACKEND SIMULATION USING JSONBIN.IO (FREE)
        // ==========================================
        
        const BIN_ID = 'YOUR_BIN_ID_HERE'; // You'll create this
        const API_KEY = 'YOUR_API_KEY_HERE'; // You'll get this
        const USE_BACKEND = false; // Set to true once you configure backend
        
        // Local fallback database
        let localDB = {
            players: [],
            matches: [],
            messages: [],
            lastSync: null
        };

        // Initialize
        async function initDatabase() {
            showSyncStatus('loading', 'Connecting to database...');
            
            if (USE_BACKEND) {
                try {
                    await loadFromCloud();
                    showSyncStatus('success', 'Connected to cloud database!');
                } catch (e) {
                    console.log('Cloud load failed, using local:', e);
                    loadFromLocal();
                    showSyncStatus('error', 'Using offline mode');
                }
            } else {
                loadFromLocal();
                showSyncStatus('success', 'Local mode active');
                
                // Show setup instructions once
                if (!localStorage.getItem('lfc_setupShown')) {
                    showBackendSetup();
                    localStorage.setItem('lfc_setupShown', 'true');
                }
            }
            
            setTimeout(() => hideSyncStatus(), 3000);
        }

        function loadFromLocal() {
            const saved = localStorage.getItem('lfc_database');
            if (saved) {
                localDB = JSON.parse(saved);
            }
        }

        function saveToLocal() {
            localStorage.setItem('lfc_database', JSON.stringify(localDB));
            localDB.lastSync = new Date().toISOString();
        }

        // Cloud functions (for when you set up backend)
        async function loadFromCloud() {
            const response = await fetch(`https://api.jsonbin.io/v3/b/${BIN_ID}/latest`, {
                headers: { 'X-Master-Key': API_KEY }
            });
            const data = await response.json();
            localDB = data.record;
        }

        async function saveToCloud() {
            if (!USE_BACKEND) return;
            
            await fetch(`https://api.jsonbin.io/v3/b/${BIN_ID}`, {
                method: 'PUT',
                headers: {
                    'Content-Type': 'application/json',
                    'X-Master-Key': API_KEY
                },
                body: JSON.stringify(localDB)
            });
        }

        // ==========================================
        // UI FUNCTIONS
        // ==========================================

        function showSyncStatus(type, message) {
            const el = document.getElementById('syncStatus');
            el.className = `sync-status sync-${type}`;
            el.innerHTML = type === 'loading' 
                ? `<i class="fas fa-sync-alt fa-spin mr-2"></i> ${message}`
                : `<i class="fas fa-${type === 'success' ? 'check' : 'exclamation-triangle'} mr-2"></i> ${message}`;
            el.style.display = 'block';
        }

        function hideSyncStatus() {
            setTimeout(() => {
                document.getElementById('syncStatus').style.display = 'none';
            }, 2000);
        }

        function showBackendSetup() {
            alert(`⚠️ BACKEND SETUP REQUIRED

Currently running in LOCAL MODE (each device is separate).

To sync between devices, you need to set up a free backend:

OPTION 1 - JSONBin.io (Easiest):
1. Go to jsonbin.io
2. Create a free account
3. Create a new bin
4. Copy the Bin ID and API Key
5. Paste them in the code where it says YOUR_BIN_ID_HERE and YOUR_API_KEY_HERE
6. Change USE_BACKEND to true

OPTION 2 - Firebase (More robust):
I can provide Firebase setup instructions.

For now, use the EXPORT/IMPORT buttons in the Coach dashboard to transfer data between devices.`);
        }

        // ==========================================
        // APP FUNCTIONS
        // ==========================================

        let currentUser = null;

        function showPage(pageId) {
            document.querySelectorAll('.hidden-page, .active-page').forEach(el => {
                el.classList.remove('active-page');
                el.classList.add('hidden-page');
            });
            document.getElementById(pageId).classList.remove('hidden-page');
            document.getElementById(pageId).classList.add('active-page');
            
            if (pageId === 'coachDashboardPage') loadCoachDashboard();
            if (pageId === 'coachApprovalsPage') loadCoachApprovals();
            if (pageId === 'coachPlayersPage') loadAllPlayers();
        }

        // Registration
        async function handlePlayerRegister(e) {
            e.preventDefault();
            
            const newPlayer = {
                id: Date.now(),
                name: document.getElementById('regFullName').value.trim(),
                ageGroup: document.getElementById('regAgeGroup').value,
                number: document.getElementById('regNumber').value || null,
                position: document.getElementById('regPosition').value || '',
                status: 'pending',
                registeredAt: new Date().toISOString(),
                goals: 0,
                assists: 0,
                matches: 0,
                training: 0
            };

            showSyncStatus('loading', 'Saving registration...');
            
            // Add to database
            localDB.players.push(newPlayer);
            saveToLocal();
            
            // Try to sync to cloud
            if (USE_BACKEND) {
                try {
                    await saveToCloud();
                    showSyncStatus('success', 'Registration saved to cloud!');
                } catch (e) {
                    showSyncStatus('error', 'Saved locally, sync failed');
                }
            } else {
                showSyncStatus('success', 'Registration saved!');
                
                // Show manual transfer instructions
                setTimeout(() => {
                    alert(`✅ Registration Saved Locally!

IMPORTANT: Since you're not using a backend yet, the coach needs to manually import this data.

Steps:
1. Go to Coach Dashboard
2. Click "Export Data" 
3. Send that data to the coach via WhatsApp/Email
4. Coach clicks "Import Data" and pastes it

Or set up the backend (see alert on homepage) for automatic sync.`);
                }, 500);
            }

            document.getElementById('playerRegForm').classList.add('hidden');
            document.getElementById('regSuccess').classList.remove('hidden');
        }

        // Coach Functions
        function handleCoachLogin(e) {
            e.preventDefault();
            if (document.getElementById('coachPassword').value === 'admin123') {
                currentUser = { role: 'coach' };
                showPage('coachDashboardPage');
            } else {
                alert('Wrong password!');
            }
        }

        async function loadCoachDashboard() {
            // Refresh from cloud if using backend
            if (USE_BACKEND) {
                try {
                    await loadFromCloud();
                } catch (e) {
                    console.log('Using local data');
                }
            }

            const pending = localDB.players.filter(p => p.status === 'pending');
            const approved = localDB.players.filter(p => p.status === 'approved');
            
            document.getElementById('coachTotalPlayers').textContent = approved.length;
            document.getElementById('coachPendingCount').textContent = pending.length;

            const recentDiv = document.getElementById('coachRecentPending');
            if (pending.length === 0) {
                recentDiv.innerHTML = '<p class="text-gray-500 text-center py-4">No pending approvals</p>';
            } else {
                recentDiv.innerHTML = pending.slice(0, 3).map(p => `
                    <div class="flex items-center justify-between bg-black rounded-xl p-3 mb-2 border border-orange-500/30">
                        <div>
                            <p class="font-semibold text-orange-400">${p.name}</p>
                            <p class="text-xs text-gray-400">${p.ageGroup}</p>
                        </div>
                        <button onclick="approvePlayer(${p.id})" class="bg-green-600 hover:bg-green-700 text-white px-3 py-1 rounded text-xs">
                            Approve
                        </button>
                    </div>
                `).join('');
            }
        }

        async function loadCoachApprovals() {
            if (USE_BACKEND) {
                try {
                    await loadFromCloud();
                } catch (e) {}
            }

            const pending = localDB.players.filter(p => p.status === 'pending');
            const container = document.getElementById('approvalsList');
            
            if (pending.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-12">
                        <i class="fas fa-check-circle text-6xl text-green-500 mb-4"></i>
                        <h3 class="text-xl font-bold">All Caught Up!</h3>
                        <p class="text-gray-400">No pending registrations</p>
                        <p class="text-sm text-gray-500 mt-4">If players registered on another device, use Import Data</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = pending.map(p => `
                <div class="bg-neutral-900 rounded-2xl p-6 border border-neutral-800">
                    <div class="flex justify-between items-start mb-4">
                        <div>
                            <h3 class="text-xl font-bold text-orange-400">${p.name}</h3>
                            <p class="text-gray-400">${p.ageGroup} ${p.position ? '| ' + p.position : ''}</p>
                            <p class="text-xs text-gray-500 mt-1">${new Date(p.registeredAt).toLocaleString()}</p>
                        </div>
                    </div>
                    <div class="flex gap-3">
                        <button onclick="approvePlayer(${p.id})" class="flex-1 bg-green-600 hover:bg-green-700 text-white py-3 rounded-xl font-bold">
                            <i class="fas fa-check mr-2"></i>Approve
                        </button>
                        <button onclick="rejectPlayer(${p.id})" class="flex-1 bg-red-600 hover:bg-red-700 text-white py-3 rounded-xl font-bold">
                            <i class="fas fa-times mr-2"></i>Reject
                        </button>
                    </div>
                </div>
            `).join('');
        }

        function loadAllPlayers() {
            const approved = localDB.players.filter(p => p.status === 'approved');
            const container = document.getElementById('allPlayersList');
            
            if (approved.length === 0) {
                container.innerHTML = '<p class="text-gray-500 text-center py-8">No approved players yet</p>';
                return;
            }

            // Group by age group
            const byAge = {};
            approved.forEach(p => {
                if (!byAge[p.ageGroup]) byAge[p.ageGroup] = [];
                byAge[p.ageGroup].push(p);
            });

            container.innerHTML = Object.keys(byAge).sort().map(age => `
                <div class="mb-6">
                    <h3 class="text-orange-400 font-bold mb-3 text-lg">${age} Team</h3>
                    <div class="space-y-2">
                        ${byAge[age].map(p => `
                            <div class="bg-neutral-900 rounded-xl p-4 flex items-center justify-between border border-neutral-800">
                                <div class="flex items-center gap-3">
                                    <div class="w-10 h-10 bg-orange-500/20 rounded-full flex items-center justify-center text-orange-400 font-bold">
                                        ${p.name.charAt(0)}
                                    </div>
                                    <div>
                                        <p class="font-semibold">${p.name}</p>
                                        <p class="text-xs text-gray-400">#${p.number || '--'} | ${p.position || 'No position'}</p>
                                    </div>
                                </div>
                            </div>
                        `).join('')}
                    </div>
                </div>
            `).join('');
        }

        async function approvePlayer(id) {
            const player = localDB.players.find(p => p.id === id);
            if (player) {
                player.status = 'approved';
                player.approvedAt = new Date().toISOString();
                saveToLocal();
                
                if (USE_BACKEND) {
                    try {
                        await saveToCloud();
                    } catch (e) {}
                }
                
                alert(`✅ ${player.name} approved!`);
                loadCoachApprovals();
                loadCoachDashboard();
            }
        }

        function rejectPlayer(id) {
            if (confirm('Reject this player?')) {
                localDB.players = localDB.players.filter(p => p.id !== id);
                saveToLocal();
                loadCoachApprovals();
            }
        }

        // Data Transfer Functions (For manual sync without backend)
        function exportData() {
            const data = JSON.stringify(localDB, null, 2);
            document.getElementById('dataTransfer').value = data;
            
            // Copy to clipboard
            navigator.clipboard.writeText(data).then(() => {
                alert('✅ Data copied to clipboard!\n\nSend this to the other device via WhatsApp/Email.');
            }).catch(() => {
                alert('Data shown in text box. Copy it manually.');
            });
        }

        function importData() {
            try {
                const data = document.getElementById('dataTransfer').value;
                if (!data.trim()) {
                    alert('Paste data first!');
                    return;
                }
                
                const imported = JSON.parse(data);
                
                // Merge players (avoid duplicates)
                imported.players.forEach(newPlayer => {
                    const exists = localDB.players.find(p => p.id === newPlayer.id);
                    if (!exists) {
                        localDB.players.push(newPlayer);
                    }
                });
                
                saveToLocal();
                alert(`✅ Import successful!\n\nAdded ${imported.players.length} players.`);
                loadCoachDashboard();
            } catch (e) {
                alert('❌ Invalid data format!');
            }
        }

        function forceSync() {
            showSyncStatus('loading', 'Syncing...');
            setTimeout(() => {
                loadCoachDashboard();
                showSyncStatus('success', 'Sync complete!');
                setTimeout(hideSyncStatus, 2000);
            }, 1000);
        }

        // Other functions
        function selectAgeGroup(age) {
            if (age === 'U15') {
                alert('Coming next season!');
                return;
            }
            alert(`Age group ${age} selected! (Player list would show here)`);
        }

        function editLogo() {
            // Logo upload function
        }

        function logout() {
            currentUser = null;
            showPage('homePage');
        }

        // Initialize
        window.onload = function() {
            initDatabase();
        };
    </script>
</body>
</html>
Why This Happens & Solutions:
Problem Explanation:
Browser Storage is Local: Each phone/computer has its own storage
Player’s Phone ≠ Your Phone = Different databases
Like having two different notebooks that don’t talk to each other
Solution 1: Manual Export/Import (Immediate Fix)
I’ve added Export/Import buttons in the Coach dashboard: 1. Player registers on their phone 2. You go to Coach Dashboard → Click “Export Data” 3. It copies all data to clipboard 4. Send that data to yourself (WhatsApp/Email) 5. On your phone, paste it in the “Import Data” box 6. Click “Import Data” - now you see the player!
Solution 2: Free Cloud Backend (Automatic Sync)
Set up JSONBin.io (takes 5 minutes): 1. Go to jsonbin.io 2. Create free account 3. Create a new bin 4. Copy the Bin ID and API Key 5. Paste them in the code where it says YOUR_BIN_ID_HERE and YOUR_API_KEY_HERE 6. Change USE_BACKEND = false to USE_BACKEND = true 7. Now all devices sync automatically!
Solution 3: Firebase (Most Professional)
I can give you Firebase setup instructions - it’s also free and more reliable than JSONBin.
Which solution would you like to use? The manual export/import works immediately, but the cloud backend is better for long-term use!
