[index.html](https://github.com/user-attachments/files/36576469/index.html)
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Family Pay</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/lucide@latest"></script>
  <style>
    :root {
      --theme: #e60012;
      --theme-dark: #c4000f;
      --theme-light: #fff1f2;
    }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Hiragino Kaku Gothic ProN", "Hiragino Sans", Meiryo, sans-serif;
      background-color: #f3f4f6;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }
    .theme-bg { background-color: var(--theme); }
    .theme-text { color: var(--theme); }
    .theme-border { border-color: var(--theme); }
    .theme-light-bg { background-color: var(--theme-light); }
    .barcode-bars {
      background: repeating-linear-gradient(
        90deg,
        #111827 0px, #111827 2px,
        transparent 2px, transparent 4px,
        #111827 4px, #111827 5px,
        transparent 5px, transparent 8px,
        #111827 8px, #111827 11px,
        transparent 11px, transparent 13px,
        #111827 13px, #111827 15px,
        transparent 15px, transparent 18px
      );
    }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    @keyframes pop {
      0% { transform: scale(0.92); opacity: 0; }
      100% { transform: scale(1); opacity: 1; }
    }
    .animate-pop { animation: pop 0.2s ease-out; }
  </style>
</head>
<body class="flex justify-center min-h-screen">
  <div id="app" class="w-full max-w-md bg-gray-50 min-h-screen flex flex-col relative shadow-xl pb-20">
    <!-- Header -->
    <header class="theme-bg text-white px-4 py-3 flex items-center justify-between sticky top-0 z-20 shadow-sm">
      <div class="flex items-center gap-2">
        <div class="w-8 h-8 rounded-full bg-white/20 flex items-center justify-center font-bold text-sm">
          F
        </div>
        <div>
          <div class="text-xs opacity-90 leading-tight">Family Pay</div>
          <div id="header-user-name" class="font-bold text-sm leading-tight">マイページ</div>
        </div>
      </div>
      <button onclick="openPinModal('settings')" class="p-2 rounded-full hover:bg-white/20 transition" aria-label="設定">
        <i data-lucide="settings" class="w-5 h-5"></i>
      </button>
    </header>

    <!-- Main Content -->
    <main class="flex-1 p-4 space-y-4 overflow-y-auto no-scrollbar">
      <!-- HOME TAB -->
      <section id="tab-home" class="space-y-4">
        <!-- Balance Card -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs font-bold text-gray-500">ポイント残高</span>
            <span class="text-[11px] font-semibold px-2 py-0.5 rounded-full theme-light-bg theme-text">1pt = 1円</span>
          </div>
          <div class="flex items-baseline gap-1 mb-4">
            <span id="home-balance" class="text-4xl font-extrabold tracking-tight text-gray-900">0</span>
            <span class="text-sm font-bold text-gray-500">pt</span>
          </div>

          <!-- Barcode Card -->
          <div onclick="playScanSound()" class="bg-gray-50 border border-gray-200 rounded-xl p-3 cursor-pointer active:scale-[0.98] transition">
            <div class="barcode-bars h-12 w-full rounded mb-1.5"></div>
            <div class="flex items-center justify-between text-[11px] text-gray-500 font-mono">
              <span>2026 0084 1290 5512</span>
              <span class="flex items-center gap-1 text-gray-600 font-sans font-semibold">
                <i data-lucide="volume-2" class="w-3.5 h-3.5"></i> タップでスキャン
              </span>
            </div>
          </div>
        </div>

        <!-- Quick Actions -->
        <div class="grid grid-cols-4 gap-2">
          <button onclick="switchTab('earn')" class="bg-white rounded-2xl p-3 shadow-sm border border-gray-100 flex flex-col items-center gap-1.5 active:scale-95 transition">
            <div class="w-10 h-10 rounded-full theme-light-bg theme-text flex items-center justify-center">
              <i data-lucide="plus-circle" class="w-5 h-5"></i>
            </div>
            <span class="text-[11px] font-bold text-gray-700">ためる</span>
          </button>
          <button onclick="switchTab('earn', true)" class="bg-white rounded-2xl p-3 shadow-sm border border-gray-100 flex flex-col items-center gap-1.5 active:scale-95 transition">
            <div class="w-10 h-10 rounded-full bg-amber-50 text-amber-600 flex items-center justify-center">
              <i data-lucide="dog" class="w-5 h-5"></i>
            </div>
            <span id="home-kokona-badge" class="text-[11px] font-bold text-gray-700">ここな 0/5</span>
          </button>
          <button onclick="switchTab('spend')" class="bg-white rounded-2xl p-3 shadow-sm border border-gray-100 flex flex-col items-center gap-1.5 active:scale-95 transition">
            <div class="w-10 h-10 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center">
              <i data-lucide="ticket" class="w-5 h-5"></i>
            </div>
            <span class="text-[11px] font-bold text-gray-700">つかう</span>
          </button>
          <button onclick="switchTab('history')" class="bg-white rounded-2xl p-3 shadow-sm border border-gray-100 flex flex-col items-center gap-1.5 active:scale-95 transition">
            <div class="w-10 h-10 rounded-full bg-blue-50 text-blue-600 flex items-center justify-center">
              <i data-lucide="history" class="w-5 h-5"></i>
            </div>
            <span class="text-[11px] font-bold text-gray-700">履歴</span>
          </button>
        </div>

        <!-- Active Tickets Summary -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100">
          <div class="flex items-center justify-between mb-3">
            <h2 class="text-sm font-bold text-gray-800 flex items-center gap-1.5">
              <i data-lucide="wallet" class="w-4 h-4 theme-text"></i> 持っている買い物券
            </h2>
            <button onclick="switchTab('spend')" class="text-xs font-semibold theme-text">すべて見る</button>
          </div>
          <div id="home-tickets-list" class="space-y-2"></div>
        </div>

        <!-- Recent History -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100">
          <div class="flex items-center justify-between mb-3">
            <h2 class="text-sm font-bold text-gray-800">最近の履歴</h2>
            <button onclick="switchTab('history')" class="text-xs font-semibold theme-text">もっと見る</button>
          </div>
          <div id="home-history-list" class="divide-y divide-gray-100"></div>
        </div>
      </section>

      <!-- EARN TAB -->
      <section id="tab-earn" class="hidden space-y-4">
        <!-- Kokona Stamp Card -->
        <div id="kokona-card" class="bg-gradient-to-br from-amber-50 to-orange-50 rounded-2xl p-4 border border-amber-200 shadow-sm">
          <div class="flex items-center justify-between mb-2">
            <div class="flex items-center gap-2">
              <div class="w-9 h-9 rounded-full bg-amber-500 text-white flex items-center justify-center">
                <i data-lucide="dog" class="w-5 h-5"></i>
              </div>
              <div>
                <h2 class="text-sm font-extrabold text-amber-950">ここなのお世話スタンプ</h2>
                <p class="text-[11px] text-amber-800">5回たまったら <span id="kokona-bonus-label" class="font-bold">50pt</span> チャージ！</p>
              </div>
            </div>
            <span id="kokona-count-badge" class="text-xs font-extrabold px-2.5 py-1 rounded-full bg-white text-amber-700 border border-amber-200">0 / 5</span>
          </div>

          <div id="kokona-stamps" class="grid grid-cols-5 gap-2 my-3"></div>

          <div class="grid grid-cols-2 gap-2">
            <button onclick="addKokonaStamp('ごはん')" class="bg-white hover:bg-amber-100/50 border border-amber-200 rounded-xl py-2.5 px-3 text-xs font-bold text-amber-900 flex items-center justify-center gap-1.5 active:scale-95 transition">
              🍚 ごはん
            </button>
            <button onclick="addKokonaStamp('おさんぽ')" class="bg-white hover:bg-amber-100/50 border border-amber-200 rounded-xl py-2.5 px-3 text-xs font-bold text-amber-900 flex items-center justify-center gap-1.5 active:scale-95 transition">
              🐾 おさんぽ
            </button>
            <button onclick="addKokonaStamp('トイレシート交換')" class="bg-white hover:bg-amber-100/50 border border-amber-200 rounded-xl py-2.5 px-3 text-xs font-bold text-amber-900 flex items-center justify-center gap-1.5 active:scale-95 transition">
              🧻 トイレシート
            </button>
            <button onclick="addKokonaStamp('水かえ・ブラッシング')" class="bg-white hover:bg-amber-100/50 border border-amber-200 rounded-xl py-2.5 px-3 text-xs font-bold text-amber-900 flex items-center justify-center gap-1.5 active:scale-95 transition">
              💧 水かえ・ケア
            </button>
          </div>
        </div>

        <!-- Housework -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-3">
          <h2 class="text-sm font-bold text-gray-800 flex items-center gap-1.5">
            <i data-lucide="home" class="w-4 h-4 theme-text"></i> 家事・お手伝い
          </h2>
          <div class="space-y-2">
            <button onclick="requestEarn('皿洗い・片付け', 30)" class="w-full flex items-center justify-between p-3 rounded-xl border border-gray-200 hover:bg-gray-50 active:scale-[0.99] transition">
              <span class="text-sm font-bold text-gray-800">皿洗い・片付け</span>
              <span class="text-sm font-extrabold theme-text">+30 pt</span>
            </button>
            <button onclick="requestEarn('洗濯物たたみ', 10)" class="w-full flex items-center justify-between p-3 rounded-xl border border-gray-200 hover:bg-gray-50 active:scale-[0.99] transition">
              <span class="text-sm font-bold text-gray-800">洗濯物たたみ</span>
              <span class="text-sm font-extrabold theme-text">+10 pt</span>
            </button>
            <button onclick="requestEarn('風呂掃除', 20)" class="w-full flex items-center justify-between p-3 rounded-xl border border-gray-200 hover:bg-gray-50 active:scale-[0.99] transition">
              <span class="text-sm font-bold text-gray-800">風呂掃除</span>
              <span class="text-sm font-extrabold theme-text">+20 pt</span>
            </button>
          </div>
        </div>

        <!-- Study -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-3">
          <h2 class="text-sm font-bold text-gray-800 flex items-center gap-1.5">
            <i data-lucide="book-open" class="w-4 h-4 text-blue-600"></i> テスト・学習
          </h2>
          <div class="space-y-2">
            <button onclick="requestEarn('小テスト 90点以上', 50)" class="w-full flex items-center justify-between p-3 rounded-xl border border-gray-200 hover:bg-gray-50 active:scale-[0.99] transition">
              <span class="text-sm font-bold text-gray-800">小テスト 90点以上</span>
              <span class="text-sm font-extrabold text-blue-600">+50 pt</span>
            </button>
            <button onclick="requestEarn('テスト 満点', 100)" class="w-full flex items-center justify-between p-3 rounded-xl border border-gray-200 hover:bg-gray-50 active:scale-[0.99] transition">
              <span class="text-sm font-bold text-gray-800">テスト 満点</span>
              <span class="text-sm font-extrabold text-blue-600">+100 pt</span>
            </button>
            <button onclick="requestEarn('定期テスト 目標達成', 300)" class="w-full flex items-center justify-between p-3 rounded-xl border border-gray-200 hover:bg-gray-50 active:scale-[0.99] transition">
              <span class="text-sm font-bold text-gray-800">定期テスト 目標達成</span>
              <span class="text-sm font-extrabold text-blue-600">+300 pt</span>
            </button>
          </div>
        </div>

        <!-- Custom Earn -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-3">
          <h2 class="text-sm font-bold text-gray-800">自由入力でチャージ</h2>
          <div class="flex gap-2">
            <input id="custom-earn-title" type="text" placeholder="理由（例：玄関掃除）" class="flex-1 bg-gray-50 border border-gray-200 rounded-xl px-3 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-red-200" />
            <input id="custom-earn-amount" type="number" min="1" placeholder="pt" class="w-24 bg-gray-50 border border-gray-200 rounded-xl px-3 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-red-200" />
          </div>
          <button onclick="submitCustomEarn()" class="w-full theme-bg text-white font-bold py-3 rounded-xl text-sm active:scale-[0.99] transition">
            保護者PINでチャージする
          </button>
        </div>
      </section>

      <!-- SPEND TAB -->
      <section id="tab-spend" class="hidden space-y-4">
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-3">
          <div class="flex items-center justify-between">
            <h2 class="text-sm font-bold text-gray-800 flex items-center gap-1.5">
              <i data-lucide="banknote" class="w-4 h-4 text-emerald-600"></i> おこづかい交換（100円刻み）
            </h2>
            <span class="text-xs text-gray-500">残高: <b id="spend-balance">0</b> pt</span>
          </div>
          <div class="grid grid-cols-2 gap-2">
            <button onclick="issueTicket('おこづかい 100円券', 100)" class="p-3 rounded-xl border border-gray-200 hover:bg-emerald-50 hover:border-emerald-300 text-left transition active:scale-95">
              <div class="text-xs text-gray-500 font-semibold">おこづかい</div>
              <div class="text-base font-extrabold text-gray-900">100円券</div>
              <div class="text-xs font-bold text-emerald-600 mt-1">100 pt</div>
            </button>
            <button onclick="issueTicket('おこづかい 200円券', 200)" class="p-3 rounded-xl border border-gray-200 hover:bg-emerald-50 hover:border-emerald-300 text-left transition active:scale-95">
              <div class="text-xs text-gray-500 font-semibold">おこづかい</div>
              <div class="text-base font-extrabold text-gray-900">200円券</div>
              <div class="text-xs font-bold text-emerald-600 mt-1">200 pt</div>
            </button>
            <button onclick="issueTicket('おこづかい 300円券', 300)" class="p-3 rounded-xl border border-gray-200 hover:bg-emerald-50 hover:border-emerald-300 text-left transition active:scale-95">
              <div class="text-xs text-gray-500 font-semibold">おこづかい</div>
              <div class="text-base font-extrabold text-gray-900">300円券</div>
              <div class="text-xs font-bold text-emerald-600 mt-1">300 pt</div>
            </button>
            <button onclick="issueTicket('おこづかい 500円券', 500)" class="p-3 rounded-xl border border-gray-200 hover:bg-emerald-50 hover:border-emerald-300 text-left transition active:scale-95">
              <div class="text-xs text-gray-500 font-semibold">おこづかい</div>
              <div class="text-base font-extrabold text-gray-900">500円券</div>
              <div class="text-xs font-bold text-emerald-600 mt-1">500 pt</div>
            </button>
            <button onclick="issueTicket('おこづかい 1,000円券', 1000)" class="col-span-2 p-3 rounded-xl border border-gray-200 hover:bg-emerald-50 hover:border-emerald-300 flex items-center justify-between transition active:scale-95">
              <div>
                <div class="text-xs text-gray-500 font-semibold">おこづかい</div>
                <div class="text-base font-extrabold text-gray-900">1,000円券</div>
              </div>
              <div class="text-sm font-bold text-emerald-600">1,000 pt</div>
            </button>
          </div>
        </div>

        <!-- Custom 100pt Ticket -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-3">
          <h2 class="text-sm font-bold text-gray-800">好きな金額で発行（100円単位）</h2>
          <div class="flex items-center gap-2">
            <button onclick="adjustCustomSpend(-100)" class="w-11 h-11 rounded-xl bg-gray-100 font-bold text-gray-700 text-lg active:scale-95">-100</button>
            <input id="custom-spend-amount" type="number" step="100" min="100" value="100" class="flex-1 text-center font-extrabold text-lg bg-gray-50 border border-gray-200 rounded-xl py-2" />
            <button onclick="adjustCustomSpend(100)" class="w-11 h-11 rounded-xl bg-gray-100 font-bold text-gray-700 text-lg active:scale-95">+100</button>
          </div>
          <button onclick="submitCustomSpend()" class="w-full bg-emerald-600 text-white font-bold py-3 rounded-xl text-sm active:scale-[0.99] transition">
            この金額の買い物券を発行する
          </button>
        </div>

        <!-- My Tickets -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-3">
          <h2 class="text-sm font-bold text-gray-800">マイ買い物券</h2>
          <div id="spend-tickets-list" class="space-y-2"></div>
        </div>
      </section>

      <!-- HISTORY TAB -->
      <section id="tab-history" class="hidden space-y-4">
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-gray-100 space-y-3">
          <div class="flex items-center justify-between">
            <h2 class="text-sm font-bold text-gray-800">ポイント履歴</h2>
            <div class="flex gap-1 bg-gray-100 p-1 rounded-lg">
              <button onclick="setHistoryFilter('all')" id="filter-all" class="px-2.5 py-1 rounded-md text-xs font-bold bg-white shadow-sm">すべて</button>
              <button onclick="setHistoryFilter('earn')" id="filter-earn" class="px-2.5 py-1 rounded-md text-xs font-bold text-gray-500">獲得</button>
              <button onclick="setHistoryFilter('spend')" id="filter-spend" class="px-2.5 py-1 rounded-md text-xs font-bold text-gray-500">利用</button>
            </div>
          </div>
          <div id="history-list" class="divide-y divide-gray-100"></div>
        </div>
      </section>
    </main>

    <!-- Bottom Navigation -->
    <nav class="fixed bottom-0 w-full max-w-md bg-white border-t border-gray-200 flex justify-around py-2 px-1 z-20">
      <button onclick="switchTab('home')" id="nav-home" class="flex flex-col items-center gap-0.5 flex-1 theme-text">
        <i data-lucide="home" class="w-5 h-5"></i>
        <span class="text-[10px] font-bold">ホーム</span>
      </button>
      <button onclick="switchTab('earn')" id="nav-earn" class="flex flex-col items-center gap-0.5 flex-1 text-gray-400">
        <i data-lucide="plus-circle" class="w-5 h-5"></i>
        <span class="text-[10px] font-bold">ためる</span>
      </button>
      <button onclick="switchTab('spend')" id="nav-spend" class="flex flex-col items-center gap-0.5 flex-1 text-gray-400">
        <i data-lucide="ticket" class="w-5 h-5"></i>
        <span class="text-[10px] font-bold">つかう</span>
      </button>
      <button onclick="switchTab('history')" id="nav-history" class="flex flex-col items-center gap-0.5 flex-1 text-gray-400">
        <i data-lucide="history" class="w-5 h-5"></i>
        <span class="text-[10px] font-bold">履歴</span>
      </button>
    </nav>

    <!-- PIN Modal -->
    <div id="pin-modal" class="hidden fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4">
      <div class="bg-white rounded-2xl w-full max-w-xs p-5 space-y-4 animate-pop">
        <div class="text-center">
          <h3 class="font-bold text-gray-900">保護者PINを入力</h3>
          <p id="pin-desc" class="text-xs text-gray-500 mt-1">操作を承認するために4桁の暗証番号を入力してください</p>
        </div>
        <input id="pin-input" type="password" inputmode="numeric" maxlength="4" placeholder="••••" class="w-full text-center text-2xl tracking-[0.5em] font-bold bg-gray-100 rounded-xl py-3 focus:outline-none focus:ring-2 focus:ring-red-200" />
        <p id="pin-error" class="text-xs text-red-600 text-center hidden">PINが違います</p>
        <div class="flex gap-2">
          <button onclick="closePinModal()" class="flex-1 py-2.5 rounded-xl bg-gray-100 text-sm font-bold text-gray-700">キャンセル</button>
          <button onclick="confirmPin()" class="flex-1 py-2.5 rounded-xl theme-bg text-sm font-bold text-white">OK</button>
        </div>
      </div>
    </div>

    <!-- Settings Modal -->
    <div id="settings-modal" class="hidden fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4">
      <div class="bg-white rounded-2xl w-full max-w-sm p-5 space-y-4 animate-pop max-h-[85vh] overflow-y-auto">
        <div class="flex items-center justify-between">
          <h3 class="font-bold text-gray-900">設定</h3>
          <button onclick="closeSettingsModal()" class="p-1 text-gray-400"><i data-lucide="x" class="w-5 h-5"></i></button>
        </div>
        <div class="space-y-3">
          <div>
            <label class="text-xs font-bold text-gray-600">ユーザー名</label>
            <input id="set-user-name" type="text" class="w-full mt-1 bg-gray-50 border border-gray-200 rounded-xl px-3 py-2 text-sm" />
          </div>
          <div>
            <label class="text-xs font-bold text-gray-600">テーマカラー</label>
            <div class="flex gap-2 mt-1.5">
              <button onclick="selectTheme('#e60012')" class="w-8 h-8 rounded-full bg-[#e60012] border-2 border-white shadow"></button>
              <button onclick="selectTheme('#0070f3')" class="w-8 h-8 rounded-full bg-[#0070f3] border-2 border-white shadow"></button>
              <button onclick="selectTheme('#7c3aed')" class="w-8 h-8 rounded-full bg-[#7c3aed] border-2 border-white shadow"></button>
              <button onclick="selectTheme('#059669')" class="w-8 h-8 rounded-full bg-[#059669] border-2 border-white shadow"></button>
              <button onclick="selectTheme('#111827')" class="w-8 h-8 rounded-full bg-[#111827] border-2 border-white shadow"></button>
            </div>
          </div>
          <div>
            <label class="text-xs font-bold text-gray-600">ここな5回達成ボーナス (pt)</label>
            <input id="set-kokona-bonus" type="number" min="1" class="w-full mt-1 bg-gray-50 border border-gray-200 rounded-xl px-3 py-2 text-sm" />
          </div>
          <div>
            <label class="text-xs font-bold text-gray-600">保護者PIN（4桁）</label>
            <input id="set-pin" type="text" inputmode="numeric" maxlength="4" class="w-full mt-1 bg-gray-50 border border-gray-200 rounded-xl px-3 py-2 text-sm" />
          </div>
        </div>
        <div class="flex gap-2 pt-2">
          <button onclick="saveSettings()" class="flex-1 py-2.5 rounded-xl theme-bg text-white text-sm font-bold">保存</button>
        </div>
        <hr />
        <button onclick="resetAllData()" class="w-full py-2.5 rounded-xl bg-red-50 text-red-600 text-xs font-bold">
          すべてのデータを初期化する
        </button>
      </div>
    </div>

    <!-- Toast -->
    <div id="toast" class="hidden fixed top-16 left-1/2 -translate-x-1/2 bg-gray-900 text-white text-xs font-bold px-4 py-2.5 rounded-full shadow-lg z-50 whitespace-nowrap"></div>
  </div>

  <script>
    const STORAGE_KEY = 'family_pay_single_v1';
    const DEFAULT_STATE = {
      name: 'マイページ',
      theme: '#e60012',
      pin: '1234',
      balance: 0,
      kokonaStamps: 0,
      kokonaBonus: 50,
      tickets: [],
      history: []
    };

    let state = loadState();
    let currentTab = 'home';
    let historyFilter = 'all';
    let pendingAction = null;
    let tempTheme = state.theme;

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        return raw ? { ...DEFAULT_STATE, ...JSON.parse(raw) } : { ...DEFAULT_STATE };
      } catch {
        return { ...DEFAULT_STATE };
      }
    }

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function applyTheme(color) {
      document.documentElement.style.setProperty('--theme', color);
      const lightMap = {
        '#e60012': '#fff1f2',
        '#0070f3': '#eff6ff',
        '#7c3aed': '#f5f3ff',
        '#059669': '#ecfdf5',
        '#111827': '#f3f4f6'
      };
      document.documentElement.style.setProperty('--theme-light', lightMap[color] || '#fff1f2');
    }

    function playTone(freq, duration = 0.12, type = 'sine') {
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = type;
        osc.frequency.value = freq;
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        gain.gain.exponentialRampToValueAtTime(0.0001, ctx.currentTime + duration);
        osc.stop(ctx.currentTime + duration);
      } catch {}
    }

    function playScanSound() {
      playTone(1320, 0.08, 'square');
      showToast('スキャンしました！');
    }

    function playSuccessSound() {
      playTone(523, 0.1);
      setTimeout(() => playTone(659, 0.1), 90);
      setTimeout(() => playTone(784, 0.18), 180);
    }

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.remove('hidden');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => el.classList.add('hidden'), 2200);
    }

    function nowStr() {
      const d = new Date();
      return `${d.getMonth() + 1}/${d.getDate()} ${String(d.getHours()).padStart(2, '0')}:${String(d.getMinutes()).padStart(2, '0')}`;
    }

    function switchTab(tab, scrollKokona = false) {
      currentTab = tab;
      ['home', 'earn', 'spend', 'history'].forEach(t => {
        document.getElementById(`tab-${t}`).classList.toggle('hidden', t !== tab);
        const nav = document.getElementById(`nav-${t}`);
        if (t === tab) {
          nav.classList.add('theme-text');
          nav.classList.remove('text-gray-400');
        } else {
          nav.classList.remove('theme-text');
          nav.classList.add('text-gray-400');
        }
      });
      if (scrollKokona) {
        setTimeout(() => document.getElementById('kokona-card')?.scrollIntoView({ behavior: 'smooth' }), 50);
      }
      render();
    }

    function addKokonaStamp(task) {
      state.kokonaStamps += 1;
      if (state.kokonaStamps >= 5) {
        state.kokonaStamps = 0;
        const bonus = Number(state.kokonaBonus) || 50;
        state.balance += bonus;
        state.history.unshift({
          id: Date.now(),
          type: 'earn',
          title: `ここなのお世話（5回達成）`,
          amount: bonus,
          date: nowStr()
        });
        playSuccessSound();
        showToast(`ここな5回達成！+${bonus}pt チャージ🎉`);
      } else {
        playTone(660, 0.09);
        showToast(`ここな「${task}」スタンプ ${state.kokonaStamps}/5`);
      }
      saveState();
      render();
    }

    function requestEarn(title, amount) {
      pendingAction = { type: 'earn', title, amount };
      document.getElementById('pin-desc').textContent = `「${title}」+${amount}pt を承認します`;
      openPinModal('action');
    }

    function submitCustomEarn() {
      const title = document.getElementById('custom-earn-title').value.trim();
      const amount = parseInt(document.getElementById('custom-earn-amount').value, 10);
      if (!title || !amount || amount <= 0) {
        showToast('理由とポイントを入力してください');
        return;
      }
      requestEarn(title, amount);
    }

    function issueTicket(title, cost) {
      if (state.balance < cost) {
        showToast('ポイントが足りません');
        return;
      }
      state.balance -= cost;
      state.tickets.unshift({
        id: Date.now(),
        title,
        cost,
        used: false,
        date: nowStr()
      });
      state.history.unshift({
        id: Date.now(),
        type: 'spend',
        title,
        amount: cost,
        date: nowStr()
      });
      playSuccessSound();
      showToast(`${title} を発行しました！`);
      saveState();
      render();
    }

    function adjustCustomSpend(delta) {
      const input = document.getElementById('custom-spend-amount');
      let v = parseInt(input.value, 10) || 100;
      v = Math.max(100, Math.round((v + delta) / 100) * 100);
      input.value = v;
    }

    function submitCustomSpend() {
      const input = document.getElementById('custom-spend-amount');
      let v = parseInt(input.value, 10) || 0;
      if (v < 100 || v % 100 !== 0) {
        showToast('100円単位で入力してください');
        return;
      }
      issueTicket(`おこづかい ${v.toLocaleString()}円券`, v);
    }

    function useTicket(id) {
      const t = state.tickets.find(x => x.id === id);
      if (!t || t.used) return;
      if (!confirm(`「${t.title}」を使用済みにしますか？`)) return;
      t.used = true;
      playTone(880, 0.12);
      showToast('買い物券を使用しました！');
      saveState();
      render();
    }

    function setHistoryFilter(f) {
      historyFilter = f;
      ['all', 'earn', 'spend'].forEach(k => {
        const btn = document.getElementById(`filter-${k}`);
        if (k === f) {
          btn.className = 'px-2.5 py-1 rounded-md text-xs font-bold bg-white shadow-sm text-gray-900';
        } else {
          btn.className = 'px-2.5 py-1 rounded-md text-xs font-bold text-gray-500';
        }
      });
      render();
    }

    function openPinModal(mode) {
      if (mode === 'settings') {
        pendingAction = { type: 'settings' };
        document.getElementById('pin-desc').textContent = '設定を開くため4桁のPINを入力してください';
      }
      document.getElementById('pin-input').value = '';
      document.getElementById('pin-error').classList.add('hidden');
      document.getElementById('pin-modal').classList.remove('hidden');
      setTimeout(() => document.getElementById('pin-input').focus(), 100);
    }

    function closePinModal() {
      document.getElementById('pin-modal').classList.add('hidden');
      pendingAction = null;
    }

    function confirmPin() {
      const entered = document.getElementById('pin-input').value;
      if (entered !== state.pin) {
        document.getElementById('pin-error').classList.remove('hidden');
        return;
      }
      const action = pendingAction;
      closePinModal();
      if (!action) return;
      if (action.type === 'settings') {
        openSettingsModal();
      } else if (action.type === 'earn') {
        state.balance += action.amount;
        state.history.unshift({
          id: Date.now(),
          type: 'earn',
          title: action.title,
          amount: action.amount,
          date: nowStr()
        });
        document.getElementById('custom-earn-title').value = '';
        document.getElementById('custom-earn-amount').value = '';
        playSuccessSound();
        showToast(`+${action.amount}pt チャージしました！`);
        saveState();
        render();
      }
    }

    function openSettingsModal() {
      tempTheme = state.theme;
      document.getElementById('set-user-name').value = state.name;
      document.getElementById('set-kokona-bonus').value = state.kokonaBonus;
      document.getElementById('set-pin').value = state.pin;
      document.getElementById('settings-modal').classList.remove('hidden');
    }

    function closeSettingsModal() {
      document.getElementById('settings-modal').classList.add('hidden');
    }

    function selectTheme(color) {
      tempTheme = color;
      applyTheme(color);
    }

    function saveSettings() {
      const name = document.getElementById('set-user-name').value.trim() || 'マイページ';
      const bonus = parseInt(document.getElementById('set-kokona-bonus').value, 10) || 50;
      const pin = document.getElementById('set-pin').value.trim();
      if (!/^\d{4}$/.test(pin)) {
        showToast('PINは4桁の数字にしてください');
        return;
      }
      state.name = name;
      state.theme = tempTheme;
      state.kokonaBonus = bonus;
      state.pin = pin;
      saveState();
      closeSettingsModal();
      showToast('設定を保存しました');
      render();
    }

    function resetAllData() {
      if (!confirm('残高・履歴・スタンプをすべて初期化しますか？')) return;
      state = { ...DEFAULT_STATE };
      saveState();
      applyTheme(state.theme);
      closeSettingsModal();
      showToast('データを初期化しました');
      render();
    }

    function renderTicketHtml(t) {
      return `
        <div class="flex items-center justify-between p-3 rounded-xl border ${t.used ? 'bg-gray-50 border-gray-200 opacity-60' : 'bg-emerald-50/50 border-emerald-200'}">
          <div>
            <div class="text-sm font-bold text-gray-800">${t.title}</div>
            <div class="text-[11px] text-gray-500">${t.date}</div>
          </div>
          ${t.used
            ? '<span class="text-xs font-bold text-gray-400">使用済み</span>'
            : `<button onclick="useTicket(${t.id})" class="px-3 py-1.5 rounded-lg bg-emerald-600 text-white text-xs font-bold active:scale-95">つかう</button>`
          }
        </div>
      `;
    }

    function renderHistoryHtml(h) {
      const isEarn = h.type === 'earn';
      return `
        <div class="py-2.5 flex items-center justify-between">
          <div>
            <div class="text-sm font-bold text-gray-800">${h.title}</div>
            <div class="text-[11px] text-gray-400">${h.date}</div>
          </div>
          <div class="text-sm font-extrabold ${isEarn ? 'text-blue-600' : 'text-red-500'}">
            ${isEarn ? '+' : '-'}${h.amount.toLocaleString()} pt
          </div>
        </div>
      `;
    }

    function render() {
      applyTheme(state.theme);
      document.getElementById('header-user-name').textContent = state.name;
      document.getElementById('home-balance').textContent = state.balance.toLocaleString();
      document.getElementById('spend-balance').textContent = state.balance.toLocaleString();
      document.getElementById('home-kokona-badge').textContent = `ここな ${state.kokonaStamps}/5`;
      document.getElementById('kokona-count-badge').textContent = `${state.kokonaStamps} / 5`;
      document.getElementById('kokona-bonus-label').textContent = `${state.kokonaBonus}pt`;

      const stampsEl = document.getElementById('kokona-stamps');
      stampsEl.innerHTML = Array.from({ length: 5 }, (_, i) => {
        const filled = i < state.kokonaStamps;
        return `<div class="aspect-square rounded-xl flex items-center justify-center text-lg border ${filled ? 'bg-amber-400 border-amber-500 text-white shadow-sm' : 'bg-white border-amber-200 text-amber-200'}">${filled ? '🐾' : i + 1}</div>`;
      }).join('');

      const activeTickets = state.tickets.filter(t => !t.used);
      document.getElementById('home-tickets-list').innerHTML = activeTickets.length
        ? activeTickets.slice(0, 2).map(renderTicketHtml).join('')
        : '<p class="text-xs text-gray-400 text-center py-2">まだ買い物券はありません</p>';

      document.getElementById('spend-tickets-list').innerHTML = state.tickets.length
        ? state.tickets.map(renderTicketHtml).join('')
        : '<p class="text-xs text-gray-400 text-center py-2">発行した買い物券がここに表示されます</p>';

      document.getElementById('home-history-list').innerHTML = state.history.length
        ? state.history.slice(0, 3).map(renderHistoryHtml).join('')
        : '<p class="text-xs text-gray-400 text-center py-2">まだ履歴はありません</p>';

      const filtered = state.history.filter(h => historyFilter === 'all' || h.type === historyFilter);
      document.getElementById('history-list').innerHTML = filtered.length
        ? filtered.map(renderHistoryHtml).join('')
        : '<p class="text-xs text-gray-400 text-center py-4">該当する履歴はありません</p>';

      lucide.createIcons();
    }

    render();
  </script>
</body>
</html>
