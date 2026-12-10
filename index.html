<!DOCTYPE html>
<html lang="kk">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>UstazHub 130 — Мұғалімнің виртуалды кабинеті / Виртуальный кабинет учителя</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
          colors: {
            brand: { 50: '#eef2ff', 100: '#e0e7ff', 500: '#4f46e5', 600: '#4338ca', 700: '#3730a3', 900: '#1e1b4b' }
          }
        }
      }
    };
  </script>
  <style>
    body { font-family: 'Inter', system-ui, sans-serif; }
    .card-hover { transition: transform .15s ease, box-shadow .15s ease; }
    .card-hover:hover { transform: translateY(-2px); box-shadow: 0 10px 25px -5px rgba(15, 23, 42, .08); }
    @media print {
      .no-print { display: none !important; }
      body { background: #fff !important; }
    }
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 9999px; }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 min-h-screen antialiased">

<div id="toast-container" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 max-w-sm no-print"></div>

<div id="modal-overlay" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-40 hidden items-center justify-center p-4 no-print">
  <div id="modal-box" class="bg-white rounded-2xl shadow-2xl max-w-3xl w-full max-h-[90vh] overflow-y-auto p-6 relative"></div>
</div>

<!-- LOGIN VIEW -->
<div id="login-view" class="min-h-screen flex items-center justify-center p-4 bg-gradient-to-br from-indigo-950 via-slate-900 to-emerald-950">
  <div class="max-w-4xl w-full grid md:grid-cols-2 bg-white rounded-3xl shadow-2xl overflow-hidden">
    <div class="p-8 md:p-10 bg-gradient-to-br from-indigo-600 to-indigo-800 text-white flex flex-col justify-between">
      <div>
        <div class="flex items-center justify-between mb-6">
          <span class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/15 text-xs font-semibold tracking-wide">
            <i data-lucide="graduation-cap" class="w-4 h-4"></i> 1–11 СЫНЫП / КЛАССЫ
          </span>
          <div class="flex gap-1 bg-white/15 p-1 rounded-lg">
            <button type="button" onclick="setLang('kz')" class="lang-btn-kz px-2.5 py-1 rounded text-xs font-bold">ҚАЗ</button>
            <button type="button" onclick="setLang('ru')" class="lang-btn-ru px-2.5 py-1 rounded text-xs font-bold">РУС</button>
          </div>
        </div>
        <h1 class="text-3xl font-extrabold tracking-tight mb-3" data-i18n="appTitle">UstazHub 130</h1>
        <p class="text-indigo-100 text-sm leading-relaxed mb-6" data-i18n="loginHeroDesc">
          1–11 сынып мұғалімдеріне арналған бірыңғай виртуалды кабинет: 10 000+ ойын, 10 000+ әдіс-тәсіл, 10 000+ көрнекілік, виртуалды зертхана, №130 бұйрық ҚМЖ және Ұстаз портфолиосы.
        </p>
      </div>
      <div class="space-y-2.5 text-xs text-indigo-100 bg-white/10 rounded-2xl p-4">
        <div class="font-bold text-white uppercase tracking-wider mb-1" data-i18n="demoAccountsTitle">Жылдам кіру / Быстрый вход:</div>
        <div class="flex flex-wrap gap-2">
          <button type="button" onclick="fillLogin('admin','admin130')" class="px-3 py-1.5 rounded-lg bg-amber-400 text-slate-900 font-semibold hover:bg-amber-300 transition">
            Директор / Завуч (admin)
          </button>
          <button type="button" onclick="fillLogin('aigul','1234')" class="px-3 py-1.5 rounded-lg bg-white/20 hover:bg-white/30 font-semibold transition">
            Мұғалім Айгүл (aigul)
          </button>
          <button type="button" onclick="fillLogin('serik','1234')" class="px-3 py-1.5 rounded-lg bg-white/20 hover:bg-white/30 font-semibold transition">
            Мұғалім Серік (serik)
          </button>
        </div>
      </div>
    </div>

    <div class="p-8 md:p-10 flex flex-col justify-center">
      <h2 class="text-2xl font-bold text-slate-900 mb-1" data-i18n="loginTitle">Кабинетке кіру</h2>
      <p class="text-sm text-slate-500 mb-6" data-i18n="loginSubtitle">Ұйымдастырушы берген логин мен құпиясөзді енгізіңіз</p>
      <form id="login-form" class="space-y-4">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1.5" data-i18n="loginLabel">Логин</label>
          <input id="login-username" type="text" required placeholder="aigul" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none text-sm" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1.5" data-i18n="passwordLabel">Құпиясөз / Пароль</label>
          <input id="login-password" type="password" required placeholder="••••" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 outline-none text-sm" />
        </div>
        <div id="login-error" class="hidden text-xs text-rose-600 font-medium bg-rose-50 px-3 py-2 rounded-lg"></div>
        <button type="submit" class="w-full py-3 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-semibold text-sm shadow-lg shadow-indigo-600/25 transition flex items-center justify-center gap-2">
          <i data-lucide="log-in" class="w-4 h-4"></i>
          <span data-i18n="loginBtn">Кіру / Войти</span>
        </button>
      </form>
      <p class="mt-6 text-xs text-slate-400 text-center" data-i18n="loginFooterNote">
        Барлық деректер, ойындар, ҚМЖ және портфолио браузерде сақталады.
      </p>
    </div>
  </div>
</div>

<!-- MAIN APP SHELL -->
<div id="app-shell" class="hidden min-h-screen flex flex-col lg:flex-row">
  <header class="lg:hidden bg-white border-b border-slate-200 px-4 py-3 flex items-center justify-between sticky top-0 z-30 no-print">
    <div class="flex items-center gap-2.5">
      <button type="button" onclick="toggleMobileMenu()" class="p-2 rounded-lg bg-slate-100 text-slate-700">
        <i data-lucide="menu" class="w-5 h-5"></i>
      </button>
      <span class="font-extrabold text-indigo-700 text-lg">UstazHub 130</span>
    </div>
    <div class="flex items-center gap-2">
      <button type="button" onclick="setLang(state.lang === 'kz' ? 'ru' : 'kz')" class="px-2.5 py-1 rounded-lg bg-slate-100 text-xs font-bold text-slate-700">
        ҚАЗ / РУС
      </button>
      <button type="button" onclick="logout()" class="p-2 rounded-lg bg-rose-50 text-rose-600">
        <i data-lucide="log-out" class="w-4 h-4"></i>
      </button>
    </div>
  </header>

  <aside id="sidebar" class="hidden lg:flex flex-col w-72 bg-slate-900 text-slate-100 shrink-0 lg:sticky lg:top-0 lg:h-screen no-print z-30">
    <div class="p-5 border-b border-slate-800 flex items-center justify-between">
      <div class="flex items-center gap-2.5">
        <div class="w-9 h-9 rounded-xl bg-indigo-500 flex items-center justify-center font-extrabold text-white shadow-lg">U</div>
        <div>
          <div class="font-extrabold text-base leading-tight">UstazHub 130</div>
          <div class="text-[11px] text-slate-400" data-i18n="sidebarSub">Виртуалды кабинет 1–11</div>
        </div>
      </div>
      <div class="flex gap-1 bg-slate-800 p-1 rounded-lg">
        <button type="button" onclick="setLang('kz')" class="lang-btn-kz px-2 py-0.5 rounded text-[11px] font-bold">ҚАЗ</button>
        <button type="button" onclick="setLang('ru')" class="lang-btn-ru px-2 py-0.5 rounded text-[11px] font-bold">РУС</button>
      </div>
    </div>

    <div class="p-4 border-b border-slate-800 bg-slate-800/40">
      <div class="flex items-center gap-3">
        <div id="user-avatar" class="w-10 h-10 rounded-full bg-indigo-600 flex items-center justify-center font-bold text-sm shrink-0">А</div>
        <div class="min-w-0">
          <div id="user-fullname" class="font-semibold text-sm truncate">Мұғалім</div>
          <div id="user-role-badge" class="text-xs text-emerald-400 truncate">Пән мұғалімі</div>
        </div>
      </div>
    </div>

    <nav id="sidebar-nav" class="flex-1 overflow-y-auto p-3 space-y-1 text-sm"></nav>

    <div class="p-3 border-t border-slate-800 space-y-2">
      <button type="button" onclick="openAddResourceModal()" class="w-full py-2.5 px-3 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-semibold text-xs flex items-center justify-center gap-2 transition">
        <i data-lucide="plus-circle" class="w-4 h-4"></i>
        <span data-i18n="addOwnBtn">+ Ойын / Әдіс / Медиа қосу</span>
      </button>
      <div class="flex gap-2">
        <button type="button" onclick="exportBackup()" class="flex-1 py-2 px-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs text-slate-300 flex items-center justify-center gap-1" title="Export JSON">
          <i data-lucide="download" class="w-3.5 h-3.5"></i> Backup
        </button>
        <label class="flex-1 py-2 px-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-xs text-slate-300 flex items-center justify-center gap-1 cursor-pointer" title="Import JSON">
          <i data-lucide="upload" class="w-3.5 h-3.5"></i> Restore
          <input type="file" accept=".json" onchange="importBackup(event)" class="hidden" />
        </label>
        <button type="button" onclick="logout()" class="py-2 px-3 rounded-lg bg-rose-950/60 hover:bg-rose-900 text-rose-300 text-xs flex items-center justify-center" title="Logout">
          <i data-lucide="log-out" class="w-3.5 h-3.5"></i>
        </button>
      </div>
    </div>
  </aside>

  <main id="main-content" class="flex-1 p-4 md:p-6 lg:p-8 max-w-7xl w-full mx-auto overflow-x-hidden"></main>
</div>

<script>
const I18N = {
  kz: {
    appTitle: "UstazHub 130",
    sidebarSub: "Виртуалды кабинет 1–11",
    loginHeroDesc: "1–11 сынып мұғалімдеріне арналған бірыңғай виртуалды кабинет: 10 000+ ойын, 10 000+ әдіс-тәсіл, 10 000+ көрнекілік, виртуалды зертхана, №130 бұйрық ҚМЖ және Ұстаз портфолиосы.",
    demoAccountsTitle: "Жылдам кіру (Демо):",
    loginTitle: "Кабинетке кіру",
    loginSubtitle: "Ұйымдастырушы берген логин мен құпиясөзді енгізіңіз",
    loginLabel: "Логин",
    passwordLabel: "Құпиясөз",
    loginBtn: "Кіру",
    loginFooterNote: "Барлық деректер, ойындар, ҚМЖ және портфолио сақталады.",
    addOwnBtn: "+ Ойын / Әдіс / Медиа қосу",
    navDashboard: "Басты бет",
    navGames: "Ойындар (10 000+)",
    navGrouping: "Топқа бөлу & Ойын студиясы",
    navMethods: "Әдіс-тәсілдер (10 000+)",
    navVisuals: "Көрнекіліктер & Медиа (10 000+)",
    navLabs: "Виртуалды зертхана",
    navWeeks: "Пәндік апталықтар",
    navKmzh: "ҚМЖ (№130 бұйрық)",
    navPortfolio: "Ұстаз портфолиосы",
    navAdmin: "Ұйымдастырушы панелі",
    allSubjects: "Барлық пәндер",
    allGrades: "Барлық сынып (1–11)",
    allModes: "Барлық формат",
    modeIndividual: "Жеке (1 оқушы)",
    modePair: "Жұптық",
    modeGroup: "Топтық",
    modeClass: "Сыныппен",
    searchPlaceholder: "Іздеу (атауы, тақырып, платформа)...",
    onlyMine: "Тек мен қосқандар",
    onlyCustom: "Мұғалімдер қосқандары",
    launchGame: "Ойнату / Ашу",
    addToKmzh: "ҚМЖ-ға қосу",
    viewDetails: "Толығырақ",
    prevPage: "Алдыңғы",
    nextPage: "Келесі",
    saveSuccess: "Сәтті сақталды!",
    loginError: "Логин немесе құпиясөз қате, не аккаунт бұғатталған.",
    roleOrganizer: "Ұйымдастырушы (Директор/Завуч)",
    roleTeacher: "Пән мұғалімі"
  },
  ru: {
    appTitle: "UstazHub 130",
    sidebarSub: "Виртуальный кабинет 1–11",
    loginHeroDesc: "Единый виртуальный кабинет для учителей 1–11 классов: 10 000+ игр, 10 000+ методов, 10 000+ наглядных пособий, виртуальная лаборатория, КСП по приказу №130 и Портфолио учителя.",
    demoAccountsTitle: "Быстрый вход (Демо):",
    loginTitle: "Вход в кабинет",
    loginSubtitle: "Введите логин и пароль, выданные организатором",
    loginLabel: "Логин",
    passwordLabel: "Пароль",
    loginBtn: "Войти",
    loginFooterNote: "Все данные, игры, КСП и портфолио сохраняются автоматически.",
    addOwnBtn: "+ Добавить игру / метод / медиа",
    navDashboard: "Главная панель",
    navGames: "Игры (10 000+)",
    navGrouping: "Деление на группы & Игры",
    navMethods: "Методы и приёмы (10 000+)",
    navVisuals: "Наглядность и Медиа (10 000+)",
    navLabs: "Виртуальная лаборатория",
    navWeeks: "Предметные недели",
    navKmzh: "КСП / ҚМЖ (Приказ №130)",
    navPortfolio: "Портфолио учителя",
    navAdmin: "Панель организатора",
    allSubjects: "Все предметы",
    allGrades: "Все классы (1–11)",
    allModes: "Любой формат",
    modeIndividual: "Индивидуально",
    modePair: "В парах",
    modeGroup: "В группах",
    modeClass: "Весь класс",
    searchPlaceholder: "Поиск (название, тема, платформа)...",
    onlyMine: "Только мои",
    onlyCustom: "Добавленные учителями",
    launchGame: "Запустить",
    addToKmzh: "В КСП",
    viewDetails: "Подробнее",
    prevPage: "Назад",
    nextPage: "Вперёд",
    saveSuccess: "Успешно сохранено!",
    loginError: "Неверный логин или пароль, либо аккаунт заблокирован.",
    roleOrganizer: "Организатор (Директор/Завуч)",
    roleTeacher: "Учитель-предметник"
  }
};

const SUBJECTS = [
  { id: 'math', kz: 'Математика / Алгебра / Геометрия', ru: 'Математика / Алгебра / Геометрия' },
  { id: 'kazakh', kz: 'Қазақ тілі мен әдебиеті', ru: 'Казахский язык и литература' },
  { id: 'russian', kz: 'Орыс тілі мен әдебиеті', ru: 'Русский язык и литература' },
  { id: 'english', kz: 'Ағылшын тілі', ru: 'Английский язык' },
  { id: 'physics', kz: 'Физика', ru: 'Физика' },
  { id: 'chemistry', kz: 'Химия', ru: 'Химия' },
  { id: 'biology', kz: 'Биология / Жаратылыстану', ru: 'Биология / Естествознание' },
  { id: 'informatics', kz: 'Информатика / Цифрлық сауаттылық', ru: 'Информатика / Цифровая грамотность' },
  { id: 'history', kz: 'Қазақстан тарихы / Дүниежүзі тарихы', ru: 'История Казахстана / Всемирная история' },
  { id: 'geography', kz: 'География', ru: 'География' },
  { id: 'primary', kz: 'Бастауыш сынып (Әліппе, Дүниетану)', ru: 'Начальные классы (Обучение грамоте, Познание мира)' },
  { id: 'arts', kz: 'Көркем еңбек / Музыка / Дене шынықтыру', ru: 'Худ. труд / Музыка / Физкультура' }
];

const PLATFORMS = ['Kahoot-стиль', 'Wordwall', 'Quizizz', 'Jeopardy / Своя игра', 'Memory Match', 'Spin Wheel', 'Escape Quest', 'Flashcards', 'Sorting / Кластер', 'Roleplay / Дебат'];
const STORAGE_KEY = 'ustazhub130_v1';

const DEFAULT_DATA = {
  users: [
    { id: 'u_admin', username: 'admin', password: 'admin130', fullName: 'Директор / Завуч (Ұйымдастырушы)', subject: 'Әкімшілік / Администрация', role: 'organizer', active: true, createdAt: '2026-09-01' },
    { id: 'u_aigul', username: 'aigul', password: '1234', fullName: 'Сәтбаева Айгүл Нұрланқызы', subject: 'Математика / Алгебра / Геометрия', role: 'teacher', active: true, createdAt: '2026-09-02' },
    { id: 'u_serik', username: 'serik', password: '1234', fullName: 'Ахметов Серік Болатұлы', subject: 'Физика', role: 'teacher', active: true, createdAt: '2026-09-03' }
  ],
  customItems: [
    {
      id: 'c_1', type: 'game', authorId: 'u_aigul', authorName: 'Сәтбаева Айгүл Нұрланқызы',
      titleKz: '«Бөлшектер әлемі» командалық викторинасы', titleRu: 'Командная викторина «Мир дробей»',
      subject: 'math', grade: 5, mode: 'group', platform: 'Kahoot-стиль',
      descKz: '5-сыныпқа арналған бөлшектерді қосу мен азайту бойынша жылдамдыққа ойнайтын ойын.',
      descRu: 'Скоростная игра на сложение и вычитание дробей для 5 класса.',
      link: '', mediaData: '', createdAt: '2026-11-10'
    },
    {
      id: 'c_2', type: 'method', authorId: 'u_serik', authorName: 'Ахметов Серік Болатұлы',
      titleKz: '«Физикалық эстафета» белсенді әдісі', titleRu: 'Активный метод «Физическая эстафета»',
      subject: 'physics', grade: 8, mode: 'group', platform: 'Топтық',
      descKz: 'Оқушылар 3 топқа бөлініп, формулаларды тізбектеп шешеді. Әр дұрыс қадам келесі оқушыға беріледі.',
      descRu: 'Ученики делятся на 3 группы и по цепочке решают задачи с формулами.',
      link: '', mediaData: '', createdAt: '2026-11-12'
    }
  ],
  savedKmzh: [],
  portfolios: {}
};

function loadStore() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) return JSON.parse(JSON.stringify(DEFAULT_DATA));
    const parsed = JSON.parse(raw);
    return {
      users: parsed.users || DEFAULT_DATA.users,
      customItems: parsed.customItems || [],
      savedKmzh: parsed.savedKmzh || [],
      portfolios: parsed.portfolios || {}
    };
  } catch (e) {
    return JSON.parse(JSON.stringify(DEFAULT_DATA));
  }
}

function saveStore() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(store));
  } catch (e) {
    showToast(state.lang === 'kz' ? 'Жад толды, кейбір суреттерді кішірейтіңіз.' : 'Память заполнена, уменьшите размер файлов.', 'error');
  }
}

let store = loadStore();
let state = {
  lang: 'kz',
  currentUser: null,
  activeTab: 'dashboard',
  filters: {
    game: { q: '', subject: 'all', grade: 'all', mode: 'all', scope: 'all', page: 1 },
    method: { q: '', subject: 'all', grade: 'all', mode: 'all', scope: 'all', page: 1 },
    visual: { q: '', subject: 'all', grade: 'all', mode: 'all', scope: 'all', page: 1 }
  },
  studioMode: 'wheel',
  labMode: 'ohm',
  soundMuted: false,
  kmzhDraft: null,
  kmzhAttachments: []
};

try {
  const savedLang = localStorage.getItem('ustazhub_lang');
  if (savedLang === 'kz' || savedLang === 'ru') state.lang = savedLang;
  const savedUid = localStorage.getItem('ustazhub_uid');
  if (savedUid) {
    const u = store.users.find(x => x.id === savedUid && x.active);
    if (u) state.currentUser = u;
  }
} catch (e) {}

const GAME_ROOTS_KZ = ['Блиц-турнир', 'Сәттілік дөңгелегі', 'Миллион кімге бұйырады?', 'Жұпты тап', 'Кім жылдам?', 'Сөзжұмбақ шебері', 'Ғажайып алаң', 'Құпия сандық', 'Адасқан әріптер', 'Формулалар шайқасы', 'Тарихи квест', 'Білім бәйгесі', 'Зерттеуші лабиринті', 'Сәйкестендіру марафоны', 'Баспалдақ ойыны', 'Эстафета', 'Логикалық калейдоскоп', 'Карталар дуэлі', 'Кроссенс-жұмбақ', 'Миға шабуыл'];
const GAME_ROOTS_RU = ['Блиц-турнир', 'Колесо фортуны', 'Кто хочет стать миллионером?', 'Найди пару', 'Кто быстрее?', 'Мастер кроссворда', 'Поле чудес', 'Секретный сундук', 'Перепутанные буквы', 'Битва формул', 'Исторический квест', 'Байга знаний', 'Лабиринт исследователя', 'Марафон соответствий', 'Лесенка знаний', 'Эстафета', 'Логический калейдоскоп', 'Дуэль карточек', 'Кроссенс-загадка', 'Мозговой штурм'];
const METHOD_ROOTS_KZ = ['«Джигсо» (Jigsaw)', '«INSERT» түртіп алу', '«Блум түймедағы»', '«ФИШБОУН» (Балық қаңқасы)', '«Синквейн» бес жолды өлең', '«Кластер» құрастыру', '«ПОПС формуласы»', '«Ыстық орындық»', '«Қар кесегі»', '«Айналмалы бекеттер»', '«6 қалпақ» (Э. де Боно)', '«Венн диаграммасы»', '«SWOT-талдау»', '«Ашық микрофон»', '«Серпілген сауал»', '«Конверттегі сұрақ»', '«Микрафон» әдісі', '«Кубизм» стратегиясы', '«РАФТ» рөлдік әдісі', '«БББ кестесі» (ЗХУ)'];
const METHOD_ROOTS_RU = ['«Джигсо» (Jigsaw)', 'Приём «INSERT»', '«Ромашка Блума»', '«Фишбоун» (Рыбья кость)', '«Синквейн»', '«Кластер»', '«ПОПС-формула»', '«Горячий стул»', '«Снежный ком»', '«Станции по кругу»', '«Шесть шляп мышления»', '«Диаграмма Венна»', '«SWOT-анализ»', '«Открытый микрофон»', '«Перекрёстный опрос»', '«Вопрос в конверте»', '«Микрофон»', '«Кубизм»', '«РАФТ»', 'Таблица «ЗХУ»'];
const VISUAL_ROOTS_KZ = ['Интерактивті сызба-плакат', 'Тірек конспект карточкасы', '3D-құрылым диаграммасы', 'Таймлайн (Уақыт сызығы)', 'Салыстырмалы инфографика', 'Флеш-карточкалар жинағы', 'Кесте-анықтамалық', 'Алгоритм блок-сызбасы', 'Сөздік-иллюстрация', 'Зертханалық нұсқаулық постері'];
const VISUAL_ROOTS_RU = ['Интерактивный плакат-схема', 'Карточка опорного конспекта', 'Диаграмма структуры', 'Лента времени (Таймлайн)', 'Сравнительная инфографика', 'Набор флеш-карточек', 'Таблица-справочник', 'Блок-схема алгоритма', 'Иллюстрированный словарь', 'Постер-инструкция к практикуму'];
const STAGES_KZ = ['Сабақтың басы (Қызығушылықты ояту)', 'Сабақтың ортасы (Мағынаны ашу)', 'Бекіту кезеңі', 'Сабақтың соңы (Рефлексия)', 'Саралау тапсырмасы'];
const STAGES_RU = ['Начало урока (Вызов)', 'Середина урока (Осмысление)', 'Закрепление', 'Конец урока (Рефлексия)', 'Дифференциация'];

function getCatalogItem(type, index1Based) {
  const subj = SUBJECTS[(index1Based * 7) % SUBJECTS.length];
  const grade = ((index1Based * 3) % 11) + 1;
  const modes = ['individual', 'pair', 'group', 'class'];
  const mode = modes[index1Based % modes.length];
  const platform = PLATFORMS[(index1Based * 5) % PLATFORMS.length];
  const stageIdx = index1Based % STAGES_KZ.length;

  if (type === 'game') {
    const rIdx = index1Based % GAME_ROOTS_KZ.length;
    const num = Math.floor(index1Based / GAME_ROOTS_KZ.length) + 1;
    return {
      id: `sys_game_${index1Based}`, type: 'game', isSystem: true,
      titleKz: `${GAME_ROOTS_KZ[rIdx]}: ${subj.kz.split('/')[0].trim()} (${grade}-сынып, №${num})`,
      titleRu: `${GAME_ROOTS_RU[rIdx]}: ${subj.ru.split('/')[0].trim()} (${grade} класс, №${num})`,
      subject: subj.id, grade, mode, platform,
      descKz: `${grade}-сынып «${subj.kz.split('/')[0].trim()}» пәніне арналған ${platform} форматындағы интерактивті ойын. Оқушылардың қызығушылығын арттырып, тақырыпты бекітуге арналған.`,
      descRu: `Интерактивная игра в формате ${platform} по предмету «${subj.ru.split('/')[0].trim()}» для ${grade} класса. Развивает вовлечённость и закрепляет материал.`
    };
  }
  if (type === 'method') {
    const rIdx = index1Based % METHOD_ROOTS_KZ.length;
    const num = Math.floor(index1Based / METHOD_ROOTS_KZ.length) + 1;
    return {
      id: `sys_method_${index1Based}`, type: 'method', isSystem: true,
      titleKz: `${METHOD_ROOTS_KZ[rIdx]} — ${STAGES_KZ[stageIdx]} (${grade}-сынып, #${num})`,
      titleRu: `${METHOD_ROOTS_RU[rIdx]} — ${STAGES_RU[stageIdx]} (${grade} класс, #${num})`,
      subject: subj.id, grade, mode, platform: STAGES_KZ[stageIdx],
      descKz: `№130 бұйрық бойынша ҚМЖ-ның «${STAGES_KZ[stageIdx]}» кезеңінде қолданылатын тиімді педагогикалық әдіс. Сыни ойлау мен функционалдық сауаттылықты дамытады.`,
      descRu: `Эффективный педагогический приём для этапа «${STAGES_RU[stageIdx]}» КСП по приказу №130. Развивает критическое мышление и функциональную грамотность.`
    };
  }
  const rIdx = index1Based % VISUAL_ROOTS_KZ.length;
  const num = Math.floor(index1Based / VISUAL_ROOTS_KZ.length) + 1;
  return {
    id: `sys_visual_${index1Based}`, type: 'visual', isSystem: true,
    titleKz: `${VISUAL_ROOTS_KZ[rIdx]}: ${subj.kz.split('/')[0].trim()} (${grade}-сынып, #${num})`,
    titleRu: `${VISUAL_ROOTS_RU[rIdx]}: ${subj.ru.split('/')[0].trim()} (${grade} класс, #${num})`,
    subject: subj.id, grade, mode, platform: 'SVG / Print',
    descKz: `${grade}-сынып сабақтарында және пәндік апталықтарда көрнекі құрал ретінде қолдануға дайын безендірілген материал.`,
    descRu: `Готовый наглядный материал для уроков в ${grade} классе и оформления предметных недель.`
  };
}

function queryCatalog(type, filter) {
  const custom = store.customItems.filter(x => x.type === type);
  const results = [];
  const q = (filter.q || '').trim().toLowerCase();
  const matches = (item) => {
    if (filter.subject !== 'all' && item.subject !== filter.subject) return false;
    if (filter.grade !== 'all' && String(item.grade) !== String(filter.grade)) return false;
    if (filter.mode !== 'all' && item.mode !== filter.mode) return false;
    if (q) {
      const hay = `${item.titleKz} ${item.titleRu} ${item.descKz} ${item.descRu} ${item.platform}`.toLowerCase();
      if (!hay.includes(q)) return false;
    }
    return true;
  };

  for (const item of custom) {
    if (filter.scope === 'mine' && item.authorId !== state.currentUser?.id) continue;
    if (matches(item)) results.push(item);
  }

  const pageSize = 24;
  const startIdx = (filter.page - 1) * pageSize;

  if (filter.scope === 'all') {
    if (filter.subject === 'all' && filter.grade === 'all' && filter.mode === 'all' && !q) {
      const pageItems = [...results.slice(startIdx, startIdx + pageSize)];
      const procStart = Math.max(1, startIdx - results.length + 1);
      for (let i = procStart; i <= 10000 && pageItems.length < pageSize; i++) {
        pageItems.push(getCatalogItem(type, i));
      }
      return { items: pageItems, total: results.length + 10000 };
    } else {
      const allProcMatches = [];
      for (let i = 1; i <= 10000; i++) {
        const it = getCatalogItem(type, i);
        if (matches(it)) allProcMatches.push(it);
      }
      const combined = [...results, ...allProcMatches];
      return { items: combined.slice(startIdx, startIdx + pageSize), total: combined.length };
    }
  }
  return { items: results.slice(startIdx, startIdx + pageSize), total: results.length };
}

function t(key) { return (I18N[state.lang] && I18N[state.lang][key]) || key; }

function showToast(msg, type = 'success') {
  const c = document.getElementById('toast-container');
  const el = document.createElement('div');
  const bg = type === 'error' ? 'bg-rose-600' : type === 'info' ? 'bg-indigo-600' : 'bg-emerald-600';
  el.className = `${bg} text-white px-4 py-3 rounded-xl shadow-lg text-sm font-medium flex items-center gap-2 transition-all`;
  el.textContent = msg;
  c.appendChild(el);
  setTimeout(() => { el.remove(); }, 3500);
}

function openModal(html) {
  const ov = document.getElementById('modal-overlay');
  document.getElementById('modal-box').innerHTML = html;
  ov.classList.remove('hidden');
  ov.classList.add('flex');
  if (window.lucide) lucide.createIcons();
}

function closeModal() {
  const ov = document.getElementById('modal-overlay');
  ov.classList.add('hidden');
  ov.classList.remove('flex');
}

document.getElementById('modal-overlay').addEventListener('click', (e) => {
  if (e.target.id === 'modal-overlay') closeModal();
});

function playTone(freq = 520, duration = 0.08) {
  if (state.soundMuted) return;
  try {
    const ctx = new (window.AudioContext || window.webkitAudioContext)();
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    osc.type = 'sine';
    osc.frequency.value = freq;
    gain.gain.setValueAtTime(0.08, ctx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + duration);
    osc.connect(gain);
    gain.connect(ctx.destination);
    osc.start();
    osc.stop(ctx.currentTime + duration);
  } catch (e) {}
}

function setLang(lang) {
  state.lang = lang;
  try { localStorage.setItem('ustazhub_lang', lang); } catch (e) {}
  document.querySelectorAll('.lang-btn-kz').forEach(b => {
    b.className = `lang-btn-kz px-2.5 py-1 rounded text-xs font-bold ${lang === 'kz' ? 'bg-white text-indigo-700 shadow' : 'text-white/80 hover:text-white'}`;
  });
  document.querySelectorAll('.lang-btn-ru').forEach(b => {
    b.className = `lang-btn-ru px-2.5 py-1 rounded text-xs font-bold ${lang === 'ru' ? 'bg-white text-indigo-700 shadow' : 'text-white/80 hover:text-white'}`;
  });
  document.querySelectorAll('[data-i18n]').forEach(el => {
    const k = el.getAttribute('data-i18n');
    if (I18N[lang][k]) el.textContent = I18N[lang][k];
  });
  if (state.currentUser) { renderSidebar(); renderMain(); }
}

function fillLogin(u, p) {
  document.getElementById('login-username').value = u;
  document.getElementById('login-password').value = p;
}

document.getElementById('login-form').addEventListener('submit', (e) => {
  e.preventDefault();
  const u = document.getElementById('login-username').value.trim();
  const p = document.getElementById('login-password').value;
  const user = store.users.find(x => x.username.toLowerCase() === u.toLowerCase() && x.password === p);
  const errEl = document.getElementById('login-error');
  if (!user || !user.active) {
    errEl.textContent = t('loginError');
    errEl.classList.remove('hidden');
    return;
  }
  errEl.classList.add('hidden');
  state.currentUser = user;
  try { localStorage.setItem('ustazhub_uid', user.id); } catch (e) {}
  enterApp();
});

function enterApp() {
  document.getElementById('login-view').classList.add('hidden');
  document.getElementById('app-shell').classList.remove('hidden');
  renderSidebar();
  renderMain();
}

function logout() {
  state.currentUser = null;
  try { localStorage.removeItem('ustazhub_uid'); } catch (e) {}
  document.getElementById('app-shell').classList.add('hidden');
  document.getElementById('login-view').classList.remove('hidden');
}

function toggleMobileMenu() {
  const sb = document.getElementById('sidebar');
  sb.classList.toggle('hidden');
  sb.classList.toggle('fixed');
  sb.classList.toggle('inset-y-0');
  sb.classList.toggle('left-0');
}

function switchTab(tab) {
  state.activeTab = tab;
  const sb = document.getElementById('sidebar');
  if (window.innerWidth < 1024 && !sb.classList.contains('hidden')) toggleMobileMenu();
  renderSidebar();
  renderMain();
}

function renderSidebar() {
  const u = state.currentUser;
  if (!u) return;
  document.getElementById('user-avatar').textContent = (u.fullName || 'U')[0].toUpperCase();
  document.getElementById('user-fullname').textContent = u.fullName;
  document.getElementById('user-role-badge').textContent = u.role === 'organizer' ? t('roleOrganizer') : u.subject;

  const navItems = [
    { id: 'dashboard', icon: 'layout-dashboard', label: t('navDashboard') },
    { id: 'games', icon: 'gamepad-2', label: t('navGames') },
    { id: 'grouping', icon: 'users', label: t('navGrouping') },
    { id: 'methods', icon: 'sparkles', label: t('navMethods') },
    { id: 'visuals', icon: 'image', label: t('navVisuals') },
    { id: 'labs', icon: 'flask-conical', label: t('navLabs') },
    { id: 'weeks', icon: 'calendar-days', label: t('navWeeks') },
    { id: 'kmzh', icon: 'file-text', label: t('navKmzh') },
    { id: 'portfolio', icon: 'award', label: t('navPortfolio') }
  ];
  if (u.role === 'organizer') navItems.push({ id: 'admin', icon: 'shield-check', label: t('navAdmin') });

  document.getElementById('sidebar-nav').innerHTML = navItems.map(n => `
    <button type="button" onclick="switchTab('${n.id}')" class="w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl font-medium transition ${state.activeTab === n.id ? 'bg-indigo-600 text-white shadow-md shadow-indigo-600/30' : 'text-slate-300 hover:bg-slate-800 hover:text-white'}">
      <i data-lucide="${n.icon}" class="w-4 h-4 shrink-0"></i>
      <span class="truncate">${n.label}</span>
    </button>
  `).join('');
  if (window.lucide) lucide.createIcons();
}

function renderMain() {
  const mc = document.getElementById('main-content');
  switch (state.activeTab) {
    case 'dashboard': mc.innerHTML = renderDashboard(); break;
    case 'games': mc.innerHTML = renderCatalogView('game'); break;
    case 'methods': mc.innerHTML = renderCatalogView('method'); break;
    case 'visuals': mc.innerHTML = renderCatalogView('visual'); break;
    case 'grouping': mc.innerHTML = renderStudioView(); initStudioAfterRender(); break;
    case 'labs': mc.innerHTML = renderLabsView(); initLabAfterRender(); break;
    case 'weeks': mc.innerHTML = renderWeeksView(); break;
    case 'kmzh': mc.innerHTML = renderKmzhView(); break;
    case 'portfolio': mc.innerHTML = renderPortfolioView(); break;
    case 'admin': mc.innerHTML = renderAdminView(); break;
    default: mc.innerHTML = renderDashboard();
  }
  if (window.lucide) lucide.createIcons();
}

function renderDashboard() {
  const kz = state.lang === 'kz';
  const myItems = store.customItems.filter(x => x.authorId === state.currentUser.id).length;
  const myKmzh = store.savedKmzh.filter(x => x.authorId === state.currentUser.id).length;
  const totalTeachers = store.users.filter(x => x.role === 'teacher').length;

  return `
    <div class="space-y-6">
      <div class="bg-gradient-to-r from-indigo-600 via-indigo-700 to-purple-700 rounded-3xl p-6 md:p-8 text-white shadow-xl">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div>
            <div class="text-xs font-semibold uppercase tracking-wider text-indigo-200 mb-1">${kz ? 'Қош келдіңіз, мұғалім!' : 'Добро пожаловать в кабинет!'}</div>
            <h1 class="text-2xl md:text-3xl font-extrabold">${state.currentUser.fullName}</h1>
            <p class="text-indigo-100 text-sm mt-1">${kz ? '1–11 сыныптарға арналған барлық оқу ойындары, әдістер, зертхана, ҚМЖ №130 және портфолио бір жерде.' : 'Все учебные игры, методы, лаборатория, КСП №130 и портфолио для 1–11 классов в одном месте.'}</p>
          </div>
          <div class="flex flex-wrap gap-2">
            <button type="button" onclick="switchTab('kmzh')" class="px-4 py-2.5 rounded-xl bg-white text-indigo-700 font-bold text-sm hover:bg-indigo-50 transition shadow">${kz ? '№130 ҚМЖ жасау' : 'Создать КСП №130'}</button>
            <button type="button" onclick="openAddResourceModal()" class="px-4 py-2.5 rounded-xl bg-emerald-500 text-white font-bold text-sm hover:bg-emerald-400 transition shadow">${kz ? '+ Материал қосу' : '+ Добавить материал'}</button>
          </div>
        </div>
      </div>

      <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
        <div onclick="switchTab('games')" class="cursor-pointer bg-white p-5 rounded-2xl border border-slate-200 card-hover">
          <div class="w-10 h-10 rounded-xl bg-indigo-50 text-indigo-600 flex items-center justify-center mb-3"><i data-lucide="gamepad-2" class="w-5 h-5"></i></div>
          <div class="text-2xl font-extrabold text-slate-900">10 000+</div>
          <div class="text-xs text-slate-500 font-medium mt-0.5">${kz ? 'Ойындар базасы' : 'База игр (все виды)'}</div>
        </div>
        <div onclick="switchTab('methods')" class="cursor-pointer bg-white p-5 rounded-2xl border border-slate-200 card-hover">
          <div class="w-10 h-10 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center mb-3"><i data-lucide="sparkles" class="w-5 h-5"></i></div>
          <div class="text-2xl font-extrabold text-slate-900">10 000+</div>
          <div class="text-xs text-slate-500 font-medium mt-0.5">${kz ? 'Әдіс-тәсілдер' : 'Методы и приёмы'}</div>
        </div>
        <div onclick="switchTab('visuals')" class="cursor-pointer bg-white p-5 rounded-2xl border border-slate-200 card-hover">
          <div class="w-10 h-10 rounded-xl bg-amber-50 text-amber-600 flex items-center justify-center mb-3"><i data-lucide="image" class="w-5 h-5"></i></div>
          <div class="text-2xl font-extrabold text-slate-900">10 000+</div>
          <div class="text-xs text-slate-500 font-medium mt-0.5">${kz ? 'Көрнекіліктер & Медиа' : 'Наглядность и Медиа'}</div>
        </div>
        <div class="bg-white p-5 rounded-2xl border border-slate-200">
          <div class="w-10 h-10 rounded-xl bg-purple-50 text-purple-600 flex items-center justify-center mb-3"><i data-lucide="bookmark-check" class="w-5 h-5"></i></div>
          <div class="text-2xl font-extrabold text-slate-900">${myItems} / ${myKmzh}</div>
          <div class="text-xs text-slate-500 font-medium mt-0.5">${kz ? 'Менің материалдарым / ҚМЖ' : 'Мои материалы / КСП'}</div>
        </div>
      </div>

      <div class="grid md:grid-cols-3 gap-4">
        <div onclick="switchTab('labs')" class="cursor-pointer bg-white p-5 rounded-2xl border border-slate-200 card-hover flex items-start gap-4">
          <div class="w-12 h-12 rounded-2xl bg-cyan-50 text-cyan-600 flex items-center justify-center shrink-0"><i data-lucide="flask-conical" class="w-6 h-6"></i></div>
          <div>
            <h3 class="font-bold text-slate-900">${kz ? 'Виртуалды зертхана' : 'Виртуальная лаборатория'}</h3>
            <p class="text-xs text-slate-500 mt-1">${kz ? 'Физика, Химия, Биология, Математика интерактивті симуляторлары.' : 'Интерактивные симуляторы по физике, химии, биологии и математике.'}</p>
          </div>
        </div>
        <div onclick="switchTab('grouping')" class="cursor-pointer bg-white p-5 rounded-2xl border border-slate-200 card-hover flex items-start gap-4">
          <div class="w-12 h-12 rounded-2xl bg-rose-50 text-rose-600 flex items-center justify-center shrink-0"><i data-lucide="users" class="w-6 h-6"></i></div>
          <div>
            <h3 class="font-bold text-slate-900">${kz ? 'Топқа бөлу & Ойнату' : 'Деление на группы и Игры'}</h3>
            <p class="text-xs text-slate-500 mt-1">${kz ? 'Сәттілік дөңгелегі, Викторина, Своя игра және топқа бөлу әдістері.' : 'Колесо фортуны, Викторина, Своя игра и генератор групп.'}</p>
          </div>
        </div>
        <div onclick="switchTab('weeks')" class="cursor-pointer bg-white p-5 rounded-2xl border border-slate-200 card-hover flex items-start gap-4">
          <div class="w-12 h-12 rounded-2xl bg-amber-50 text-amber-600 flex items-center justify-center shrink-0"><i data-lucide="calendar-days" class="w-6 h-6"></i></div>
          <div>
            <h3 class="font-bold text-slate-900">${kz ? 'Пәндік апталықтар' : 'Предметные недели'}</h3>
            <p class="text-xs text-slate-500 mt-1">${kz ? 'Барлық пәнге 5 күндік жоспар және Мадақтама/Диплом генераторы.' : '5-дневные планы для всех предметов и генератор грамот.'}</p>
          </div>
        </div>
      </div>

      <div class="bg-white rounded-2xl border border-slate-200 p-5">
        <div class="flex items-center justify-between mb-3">
          <h3 class="font-bold text-slate-900">${kz ? 'Мұғалімдер қосқан соңғы материалдар' : 'Недавно добавлено учителями'}</h3>
          <span class="text-xs text-slate-500">${kz ? 'Белсенді мұғалімдер:' : 'Активных учителей:'} ${totalTeachers + 1}</span>
        </div>
        <div class="grid md:grid-cols-2 gap-3">
          ${store.customItems.slice(0, 4).map(it => `
            <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 flex items-start justify-between gap-3">
              <div>
                <div class="text-xs font-bold text-indigo-600 uppercase">${it.type} • ${it.grade}-${kz ? 'сынып' : 'кл'}</div>
                <div class="font-semibold text-sm text-slate-900 mt-0.5">${kz ? it.titleKz : it.titleRu}</div>
                <div class="text-xs text-slate-500 mt-0.5">${it.authorName}</div>
              </div>
              <button type="button" onclick="openItemModal('${it.id}', '${it.type}', true)" class="px-3 py-1.5 rounded-lg bg-white border border-slate-200 text-xs font-semibold hover:bg-indigo-50 text-indigo-700 shrink-0">${t('viewDetails')}</button>
            </div>
          `).join('')}
        </div>
      </div>
    </div>
  `;
}

function renderCatalogView(type) {
  const f = state.filters[type];
  const { items, total } = queryCatalog(type, f);
  const kz = state.lang === 'kz';
  const totalPages = Math.max(1, Math.ceil(total / 24));
  const titleMap = {
    game: kz ? 'Ойындар каталогы (10 000+)' : 'Каталог игр (10 000+)',
    method: kz ? 'Әдіс-тәсілдер банкі (10 000+)' : 'Банк методов и приёмов (10 000+)',
    visual: kz ? 'Көрнекіліктер мен медиа (10 000+)' : 'Наглядные пособия и медиа (10 000+)'
  };

  return `
    <div class="space-y-5">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div>
          <h1 class="text-2xl font-extrabold text-slate-900">${titleMap[type]}</h1>
          <p class="text-xs text-slate-500 mt-0.5">${kz ? `Табылды: ${total.toLocaleString()} материал` : `Найдено: ${total.toLocaleString()} материалов`}</p>
        </div>
        <button type="button" onclick="openAddResourceModal('${type}')" class="px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold flex items-center gap-2 self-start">
          <i data-lucide="plus" class="w-4 h-4"></i> ${t('addOwnBtn')}
        </button>
      </div>

      <div class="bg-white p-4 rounded-2xl border border-slate-200 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3">
        <input type="text" value="${f.q}" oninput="updateCatalogFilter('${type}','q',this.value)" placeholder="${t('searchPlaceholder')}" class="px-3.5 py-2 rounded-xl border border-slate-200 text-sm focus:ring-2 focus:ring-indigo-500 outline-none" />
        <select onchange="updateCatalogFilter('${type}','subject',this.value)" class="px-3 py-2 rounded-xl border border-slate-200 text-sm bg-white">
          <option value="all">${t('allSubjects')}</option>
          ${SUBJECTS.map(s => `<option value="${s.id}" ${f.subject === s.id ? 'selected' : ''}>${kz ? s.kz : s.ru}</option>`).join('')}
        </select>
        <select onchange="updateCatalogFilter('${type}','grade',this.value)" class="px-3 py-2 rounded-xl border border-slate-200 text-sm bg-white">
          <option value="all">${t('allGrades')}</option>
          ${Array.from({ length: 11 }, (_, i) => i + 1).map(g => `<option value="${g}" ${String(f.grade) === String(g) ? 'selected' : ''}>${g} ${kz ? 'сынып' : 'класс'}</option>`).join('')}
        </select>
        <select onchange="updateCatalogFilter('${type}','mode',this.value)" class="px-3 py-2 rounded-xl border border-slate-200 text-sm bg-white">
          <option value="all">${t('allModes')}</option>
          <option value="individual" ${f.mode === 'individual' ? 'selected' : ''}>${t('modeIndividual')}</option>
          <option value="pair" ${f.mode === 'pair' ? 'selected' : ''}>${t('modePair')}</option>
          <option value="group" ${f.mode === 'group' ? 'selected' : ''}>${t('modeGroup')}</option>
          <option value="class" ${f.mode === 'class' ? 'selected' : ''}>${t('modeClass')}</option>
        </select>
        <select onchange="updateCatalogFilter('${type}','scope',this.value)" class="px-3 py-2 rounded-xl border border-slate-200 text-sm bg-white">
          <option value="all" ${f.scope === 'all' ? 'selected' : ''}>${kz ? 'Барлығы (10 000+)' : 'Все (10 000+)'}</option>
          <option value="custom" ${f.scope === 'custom' ? 'selected' : ''}>${t('onlyCustom')}</option>
          <option value="mine" ${f.scope === 'mine' ? 'selected' : ''}>${t('onlyMine')}</option>
        </select>
      </div>

      <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-4">
        ${items.length === 0 ? `<div class="col-span-full bg-white p-10 rounded-2xl text-center text-slate-400 text-sm">${kz ? 'Ештеңе табылмады' : 'Ничего не найдено'}</div>` : items.map(it => {
          const title = kz ? it.titleKz : it.titleRu;
          const desc = kz ? it.descKz : it.descRu;
          const modeLabel = it.mode === 'individual' ? t('modeIndividual') : it.mode === 'pair' ? t('modePair') : it.mode === 'group' ? t('modeGroup') : t('modeClass');
          return `
            <div class="bg-white rounded-2xl border border-slate-200 p-4 flex flex-col justify-between card-hover">
              <div>
                <div class="flex items-center justify-between gap-2 mb-2">
                  <span class="px-2.5 py-0.5 rounded-full text-[11px] font-bold ${it.isSystem ? 'bg-indigo-50 text-indigo-700' : 'bg-emerald-50 text-emerald-700'}">
                    ${it.platform || (kz ? 'Мұғалім' : 'Учитель')}
                  </span>
                  <span class="text-[11px] font-semibold text-slate-400">${it.grade} ${kz ? 'сынып' : 'кл'} • ${modeLabel}</span>
                </div>
                ${it.mediaData && it.mediaData.startsWith('data:image') ? `<img src="${it.mediaData}" class="w-full h-32 object-cover rounded-xl mb-2.5 border border-slate-100" />` : ''}
                <h3 class="font-bold text-slate-900 text-sm leading-snug mb-1.5">${title}</h3>
                <p class="text-xs text-slate-500 line-clamp-3">${desc}</p>
              </div>
              <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between gap-2">
                <button type="button" onclick="openItemModal('${it.id}', '${type}', ${!it.isSystem})" class="text-xs font-semibold text-indigo-600 hover:text-indigo-800">
                  ${type === 'game' ? t('launchGame') : t('viewDetails')} →
                </button>
                <button type="button" onclick="attachToKmzh('${encodeURIComponent(title)}')" class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-indigo-100 text-slate-700 hover:text-indigo-700 text-[11px] font-semibold transition">
                  + ${t('addToKmzh')}
                </button>
              </div>
            </div>
          `;
        }).join('')}
      </div>

      <div class="flex items-center justify-between bg-white px-4 py-3 rounded-2xl border border-slate-200 text-xs font-semibold">
        <button type="button" ${f.page <= 1 ? 'disabled' : ''} onclick="updateCatalogPage('${type}', ${f.page - 1})" class="px-3 py-1.5 rounded-lg bg-slate-100 disabled:opacity-40 hover:bg-slate-200">${t('prevPage')}</button>
        <span>${f.page} / ${totalPages}</span>
        <button type="button" ${f.page >= totalPages ? 'disabled' : ''} onclick="updateCatalogPage('${type}', ${f.page + 1})" class="px-3 py-1.5 rounded-lg bg-slate-100 disabled:opacity-40 hover:bg-slate-200">${t('nextPage')}</button>
      </div>
    </div>
  `;
}

function updateCatalogFilter(type, key, val) {
  state.filters[type][key] = val;
  state.filters[type].page = 1;
  renderMain();
}
function updateCatalogPage(type, page) {
  state.filters[type].page = Math.max(1, page);
  renderMain();
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function attachToKmzh(encodedTitle) {
  const title = decodeURIComponent(encodedTitle);
  if (!state.kmzhAttachments.includes(title)) state.kmzhAttachments.push(title);
  showToast((state.lang === 'kz' ? 'ҚМЖ ресурстарына қосылды: ' : 'Добавлено в КСП: ') + title);
}

function openItemModal(id, type, isCustom) {
  let item = isCustom ? store.customItems.find(x => x.id === id) : getCatalogItem(type, parseInt(id.split('_').pop(), 10) || 1);
  if (!item) return;
  const kz = state.lang === 'kz';
  const title = kz ? item.titleKz : item.titleRu;
  const desc = kz ? item.descKz : item.descRu;

  openModal(`
    <div class="space-y-4">
      <div class="flex items-start justify-between gap-4">
        <div>
          <span class="px-2.5 py-1 rounded-full bg-indigo-50 text-indigo-700 text-xs font-bold">${item.platform || item.type} • ${item.grade} ${kz ? 'сынып' : 'класс'}</span>
          <h2 class="text-xl font-extrabold text-slate-900 mt-2">${title}</h2>
          ${item.authorName ? `<div class="text-xs text-slate-500 mt-1">${kz ? 'Авторы:' : 'Автор:'} ${item.authorName}</div>` : ''}
        </div>
        <button type="button" onclick="closeModal()" class="p-2 rounded-lg bg-slate-100 hover:bg-slate-200"><i data-lucide="x" class="w-4 h-4"></i></button>
      </div>
      <p class="text-sm text-slate-700 leading-relaxed">${desc}</p>
      ${item.mediaData && item.mediaData.startsWith('data:image') ? `<img src="${item.mediaData}" class="max-h-64 rounded-xl border border-slate-200 mx-auto" />` : ''}
      ${item.mediaData && !item.mediaData.startsWith('data:image') ? `<a href="${item.mediaData}" download="material" class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-slate-100 text-sm font-semibold text-indigo-700"><i data-lucide="download" class="w-4 h-4"></i> ${kz ? 'Құжатты жүктеу' : 'Скачать документ'}</a>` : ''}
      ${item.link ? `<div><a href="${item.link}" target="_blank" rel="noopener" class="inline-flex items-center gap-2 text-sm font-semibold text-indigo-600 underline"><i data-lucide="external-link" class="w-4 h-4"></i> ${item.link}</a></div>` : ''}
      ${type === 'visual' ? `
        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-5 text-center">
          <div class="text-xs font-bold text-slate-400 uppercase mb-2">${kz ? 'Интерактивті көрнекілік үлгісі' : 'Предпросмотр наглядного пособия'}</div>
          <svg viewBox="0 0 400 140" class="w-full max-w-md mx-auto bg-white rounded-xl border border-slate-200 p-2">
            <rect x="15" y="15" width="110" height="110" rx="14" fill="#eef2ff" stroke="#4f46e5" stroke-width="2"/>
            <text x="70" y="65" text-anchor="middle" font-size="13" font-weight="bold" fill="#3730a3">${kz ? '1-бөлім' : 'Блок 1'}</text>
            <text x="70" y="85" text-anchor="middle" font-size="10" fill="#4f46e5">${item.grade}-${kz ? 'сынып' : 'кл'}</text>
            <line x1="125" y1="70" x2="155" y2="70" stroke="#94a3b8" stroke-width="2"/>
            <rect x="155" y="15" width="110" height="110" rx="14" fill="#ecfdf5" stroke="#10b981" stroke-width="2"/>
            <text x="210" y="65" text-anchor="middle" font-size="13" font-weight="bold" fill="#065f46">${kz ? 'Негізгі идея' : 'Ключ. идея'}</text>
            <text x="210" y="85" text-anchor="middle" font-size="10" fill="#059669">№130 ҚМЖ</text>
            <line x1="265" y1="70" x2="295" y2="70" stroke="#94a3b8" stroke-width="2"/>
            <rect x="295" y="15" width="90" height="110" rx="14" fill="#fffbeb" stroke="#f59e0b" stroke-width="2"/>
            <text x="340" y="72" text-anchor="middle" font-size="12" font-weight="bold" fill="#92400e">${kz ? 'Нәтиже' : 'Итог'}</text>
          </svg>
        </div>
      ` : ''}
      <div class="flex flex-wrap gap-2 pt-3 border-t border-slate-100">
        ${type === 'game' ? `<button type="button" onclick="closeModal(); switchTab('grouping');" class="px-4 py-2 rounded-xl bg-indigo-600 text-white text-xs font-bold hover:bg-indigo-700">${kz ? 'Ойын студиясында ойнату' : 'Запустить в Игровой студии'}</button>` : ''}
        <button type="button" onclick="attachToKmzh('${encodeURIComponent(title)}'); closeModal();" class="px-4 py-2 rounded-xl bg-emerald-600 text-white text-xs font-bold hover:bg-emerald-700">+ ${t('addToKmzh')}</button>
        <button type="button" onclick="window.print()" class="px-4 py-2 rounded-xl bg-slate-100 text-slate-700 text-xs font-bold hover:bg-slate-200">${kz ? 'Басып шығару' : 'Печать'}</button>
      </div>
    </div>
  `);
}

function openAddResourceModal(defaultType = 'game') {
  const kz = state.lang === 'kz';
  openModal(`
    <div class="space-y-4">
      <div class="flex items-center justify-between">
        <h2 class="text-lg font-extrabold text-slate-900">${kz ? 'Өз материалыңызды қосу' : 'Добавить свой материал'}</h2>
        <button type="button" onclick="closeModal()" class="p-2 rounded-lg bg-slate-100"><i data-lucide="x" class="w-4 h-4"></i></button>
      </div>
      <form id="add-resource-form" class="space-y-3 text-sm">
        <div class="grid sm:grid-cols-3 gap-3">
          <div>
            <label class="block text-xs font-semibold mb-1">${kz ? 'Түрі' : 'Тип'}</label>
            <select id="res-type" class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-white">
              <option value="game" ${defaultType === 'game' ? 'selected' : ''}>${kz ? 'Ойын' : 'Игра'}</option>
              <option value="method" ${defaultType === 'method' ? 'selected' : ''}>${kz ? 'Әдіс-тәсіл' : 'Метод/приём'}</option>
              <option value="visual" ${defaultType === 'visual' ? 'selected' : ''}>${kz ? 'Көрнекілік / Фото / Құжат' : 'Наглядность / Фото / Документ'}</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-semibold mb-1">${kz ? 'Пән' : 'Предмет'}</label>
            <select id="res-subject" class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-white">
              ${SUBJECTS.map(s => `<option value="${s.id}">${kz ? s.kz : s.ru}</option>`).join('')}
            </select>
          </div>
          <div>
            <label class="block text-xs font-semibold mb-1">${kz ? 'Сынып' : 'Класс'}</label>
            <select id="res-grade" class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-white">
              ${Array.from({ length: 11 }, (_, i) => i + 1).map(g => `<option value="${g}">${g}</option>`).join('')}
            </select>
          </div>
        </div>
        <div class="grid sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold mb-1">${kz ? 'Атауы' : 'Название'} *</label>
            <input id="res-title" type="text" required placeholder="${kz ? 'Мысалы: Жылдам есептеу ойыны' : 'Например: Быстрый счёт'}" class="w-full px-3 py-2 rounded-xl border border-slate-200" />
          </div>
          <div>
            <label class="block text-xs font-semibold mb-1">${kz ? 'Формат' : 'Формат'}</label>
            <select id="res-mode" class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-white">
              <option value="individual">${t('modeIndividual')}</option>
              <option value="pair">${t('modePair')}</option>
              <option value="group">${t('modeGroup')}</option>
              <option value="class">${t('modeClass')}</option>
            </select>
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold mb-1">${kz ? 'Сипаттамасы / Шарты' : 'Описание / Инструкция'}</label>
          <textarea id="res-desc" rows="3" required class="w-full px-3 py-2 rounded-xl border border-slate-200"></textarea>
        </div>
        <div class="grid sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold mb-1">${kz ? 'Сілтеме (міндетті емес)' : 'Ссылка (необязательно)'}</label>
            <input id="res-link" type="url" placeholder="https://..." class="w-full px-3 py-2 rounded-xl border border-slate-200" />
          </div>
          <div>
            <label class="block text-xs font-semibold mb-1">${kz ? 'Фото немесе құжат жүктеу' : 'Загрузить фото или документ'}</label>
            <input id="res-file" type="file" accept="image/*,.pdf,.doc,.docx,.ppt,.pptx" class="w-full text-xs text-slate-500 file:mr-2 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:bg-indigo-50 file:text-indigo-700 file:font-semibold" />
          </div>
        </div>
        <button type="submit" class="w-full py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold">
          ${kz ? 'Сақтау және жариялау' : 'Сохранить и опубликовать'}
        </button>
      </form>
    </div>
  `);

  document.getElementById('add-resource-form').addEventListener('submit', (e) => {
    e.preventDefault();
    const fileInput = document.getElementById('res-file');
    const saveItem = (mediaData) => {
      const title = document.getElementById('res-title').value.trim();
      const desc = document.getElementById('res-desc').value.trim();
      store.customItems.unshift({
        id: 'c_' + Date.now(),
        type: document.getElementById('res-type').value,
        authorId: state.currentUser.id,
        authorName: state.currentUser.fullName,
        titleKz: title, titleRu: title,
        subject: document.getElementById('res-subject').value,
        grade: parseInt(document.getElementById('res-grade').value, 10),
        mode: document.getElementById('res-mode').value,
        platform: state.lang === 'kz' ? 'Мұғалім материалы' : 'Материал учителя',
        descKz: desc, descRu: desc,
        link: document.getElementById('res-link').value.trim(),
        mediaData: mediaData || '',
        createdAt: new Date().toISOString().slice(0, 10)
      });
      saveStore();
      closeModal();
      showToast(t('saveSuccess'));
      renderMain();
    };
    if (fileInput.files && fileInput.files[0]) {
      const reader = new FileReader();
      reader.onload = () => saveItem(reader.result);
      reader.readAsDataURL(fileInput.files[0]);
    } else saveItem('');
  });
}

function renderStudioView() {
  const kz = state.lang === 'kz';
  const m = state.studioMode;
  return `
    <div class="space-y-5">
      <div class="flex flex-wrap items-center justify-between gap-3">
        <h1 class="text-2xl font-extrabold text-slate-900">${t('navGrouping')}</h1>
        <button type="button" onclick="state.soundMuted = !state.soundMuted; renderMain();" class="px-3 py-1.5 rounded-xl bg-white border border-slate-200 text-xs font-semibold flex items-center gap-1.5">
          <i data-lucide="${state.soundMuted ? 'volume-x' : 'volume-2'}" class="w-4 h-4"></i>
          ${state.soundMuted ? (kz ? 'Дыбыс өшірулі' : 'Без звука') : (kz ? 'Дыбыс қосулы' : 'Звук вкл')}
        </button>
      </div>
      <div class="flex flex-wrap gap-2">
        ${[
          { id: 'wheel', kz: 'Сәттілік дөңгелегі', ru: 'Колесо фортуны' },
          { id: 'grouping', kz: 'Топқа бөлу әдістері', ru: 'Деление на группы' },
          { id: 'quiz', kz: 'Блиц-Викторина', ru: 'Блиц-Викторина' },
          { id: 'jeopardy', kz: 'Своя игра (4×4)', ru: 'Своя игра (4×4)' }
        ].map(tab => `
          <button type="button" onclick="state.studioMode='${tab.id}'; renderMain();" class="px-4 py-2 rounded-xl text-xs font-bold transition ${m === tab.id ? 'bg-indigo-600 text-white shadow' : 'bg-white border border-slate-200 text-slate-700 hover:bg-slate-50'}">
            ${kz ? tab.kz : tab.ru}
          </button>
        `).join('')}
      </div>
      <div id="studio-stage" class="bg-white rounded-3xl border border-slate-200 p-5 md:p-6"></div>
    </div>
  `;
}

let wheelAngle = 0, wheelSpinning = false;
function initStudioAfterRender() {
  const stage = document.getElementById('studio-stage');
  if (!stage) return;
  const kz = state.lang === 'kz';

  if (state.studioMode === 'wheel') {
    stage.innerHTML = `
      <div class="grid md:grid-cols-2 gap-6 items-center">
        <div class="flex flex-col items-center">
          <div class="relative">
            <div class="w-0 h-0 border-l-[12px] border-l-transparent border-r-[12px] border-r-transparent border-t-[20px] border-t-rose-600 mx-auto mb-1"></div>
            <canvas id="wheel-canvas" width="320" height="320" class="max-w-full h-auto"></canvas>
          </div>
          <button type="button" onclick="spinWheel()" class="mt-4 px-8 py-3 rounded-2xl bg-indigo-600 hover:bg-indigo-700 text-white font-extrabold text-sm shadow-lg">${kz ? 'Дөңгелекті айналдыру!' : 'Крутить колесо!'}</button>
          <div id="wheel-winner" class="mt-3 text-lg font-extrabold text-emerald-600 min-h-[28px]"></div>
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-2">${kz ? 'Оқушылар немесе сұрақтар тізімі (әр жолда біреуден):' : 'Список учеников или вопросов (по одному в строке):'}</label>
          <textarea id="wheel-items" rows="10" oninput="drawWheel()" class="w-full p-3 rounded-xl border border-slate-200 text-sm font-medium">Әлихан\nАружан\nНұрсұлтан\nМәдина\nЕрасыл\nАйша\nБекзат\nДана</textarea>
        </div>
      </div>
    `;
    drawWheel();
  } else if (state.studioMode === 'grouping') {
    stage.innerHTML = `
      <div class="grid md:grid-cols-3 gap-6">
        <div class="space-y-3">
          <label class="block text-xs font-bold text-slate-700">${kz ? 'Сынып тізімі:' : 'Список класса:'}</label>
          <textarea id="grp-names" rows="10" class="w-full p-3 rounded-xl border border-slate-200 text-sm">Әлихан\nАружан\nНұрсұлтан\nМәдина\nЕрасыл\nАйша\nБекзат\nДана\nСанжар\nКәусар\nДиас\nЖансая</textarea>
          <div class="grid grid-cols-2 gap-2">
            <div><label class="block text-[11px] font-semibold mb-1">${kz ? 'Топ саны' : 'Кол-во групп'}</label><input id="grp-count" type="number" min="2" max="8" value="4" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm" /></div>
            <div><label class="block text-[11px] font-semibold mb-1">${kz ? 'Бөлу әдісі' : 'Метод деления'}</label>
              <select id="grp-method" class="w-full px-2 py-2 rounded-xl border border-slate-200 text-xs bg-white">
                <option value="colors">${kz ? 'Түрлі-түсті карточкалар' : 'Цветные карточки'}</option>
                <option value="animals">${kz ? 'Жануарлар / Стихиялар' : 'Животные / Стихии'}</option>
                <option value="mosaic">${kz ? 'Мозаика / Пазл' : 'Мозаика / Пазл'}</option>
                <option value="leaders">${kz ? 'Топ басшысы таңдауы' : 'Лидеры команд'}</option>
              </select>
            </div>
          </div>
          <button type="button" onclick="generateGroups()" class="w-full py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm">${kz ? 'Топқа бөлу!' : 'Разделить на группы!'}</button>
        </div>
        <div id="grp-output" class="md:col-span-2 grid sm:grid-cols-2 gap-3 content-start">
          <div class="col-span-full text-sm text-slate-400 p-8 text-center border-2 border-dashed border-slate-200 rounded-2xl">${kz ? 'Оқушыларды бөлу үшін «Топқа бөлу!» батырмасын басыңыз.' : 'Нажмите «Разделить на группы!» для распределения.'}</div>
        </div>
      </div>
    `;
  } else if (state.studioMode === 'quiz') renderMiniQuiz(stage);
  else if (state.studioMode === 'jeopardy') renderJeopardy(stage);
}

function drawWheel() {
  const canvas = document.getElementById('wheel-canvas');
  const txt = document.getElementById('wheel-items');
  if (!canvas || !txt) return;
  const items = txt.value.split('\n').map(s => s.trim()).filter(Boolean);
  const ctx = canvas.getContext('2d');
  const cx = canvas.width / 2, cy = canvas.height / 2, r = 148;
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  if (!items.length) return;
  const colors = ['#4f46e5', '#10b981', '#f59e0b', '#ec4899', '#06b6d4', '#8b5cf6', '#ef4444', '#14b8a6'];
  const arc = (2 * Math.PI) / items.length;
  items.forEach((label, i) => {
    const start = wheelAngle + i * arc;
    ctx.beginPath(); ctx.moveTo(cx, cy); ctx.arc(cx, cy, r, start, start + arc);
    ctx.fillStyle = colors[i % colors.length]; ctx.fill();
    ctx.strokeStyle = '#ffffff'; ctx.lineWidth = 2; ctx.stroke();
    ctx.save(); ctx.translate(cx, cy); ctx.rotate(start + arc / 2);
    ctx.textAlign = 'right'; ctx.fillStyle = '#ffffff'; ctx.font = 'bold 13px Inter, sans-serif';
    ctx.fillText(label.slice(0, 14), r - 14, 5); ctx.restore();
  });
}

function spinWheel() {
  if (wheelSpinning) return;
  const items = document.getElementById('wheel-items').value.split('\n').map(s => s.trim()).filter(Boolean);
  if (!items.length) return;
  wheelSpinning = true;
  let velocity = 0.35 + Math.random() * 0.25;
  const step = () => {
    wheelAngle += velocity; velocity *= 0.975; drawWheel();
    if (velocity > 0.004) {
      if (Math.random() < 0.25) playTone(440 + velocity * 500, 0.03);
      requestAnimationFrame(step);
    } else {
      wheelSpinning = false;
      const arc = (2 * Math.PI) / items.length;
      const norm = ((1.5 * Math.PI - wheelAngle) % (2 * Math.PI) + 2 * Math.PI) % (2 * Math.PI);
      const idx = Math.floor(norm / arc) % items.length;
      document.getElementById('wheel-winner').textContent = '🎉 ' + items[idx];
      playTone(780, 0.2);
    }
  };
  requestAnimationFrame(step);
}

function generateGroups() {
  const names = document.getElementById('grp-names').value.split('\n').map(s => s.trim()).filter(Boolean);
  const count = Math.min(8, Math.max(2, parseInt(document.getElementById('grp-count').value, 10) || 4));
  const method = document.getElementById('grp-method').value;
  const shuffled = [...names].sort(() => Math.random() - 0.5);
  const groups = Array.from({ length: count }, () => []);
  shuffled.forEach((n, i) => groups[i % count].push(n));
  const themes = {
    colors: ['Көк / Синие', 'Жасыл / Зелёные', 'Сары / Жёлтые', 'Қызыл / Красные', 'Күлгін / Фиолетовые', 'Қызғылт / Розовые', 'Ақ / Белые', 'Қоңыр / Коричневые'],
    animals: ['Бүркіт / Беркут', 'Барыс / Барс', 'Тұлпар / Тулпар', 'Сұңқар / Сокол', 'Арыстан / Лев', 'Қасқыр / Волк', 'Аққу / Лебедь', 'Бөрі / Бёри'],
    mosaic: ['Пазл №1', 'Пазл №2', 'Пазл №3', 'Пазл №4', 'Пазл №5', 'Пазл №6', 'Пазл №7', 'Пазл №8'],
    leaders: ['1-топ', '2-топ', '3-топ', '4-топ', '5-топ', '6-топ', '7-топ', '8-топ']
  };
  const colors = ['border-indigo-300 bg-indigo-50/50', 'border-emerald-300 bg-emerald-50/50', 'border-amber-300 bg-amber-50/50', 'border-rose-300 bg-rose-50/50', 'border-purple-300 bg-purple-50/50', 'border-cyan-300 bg-cyan-50/50', 'border-teal-300 bg-teal-50/50', 'border-orange-300 bg-orange-50/50'];
  document.getElementById('grp-output').innerHTML = groups.map((g, idx) => `
    <div class="p-4 rounded-2xl border-2 ${colors[idx % colors.length]}">
      <div class="font-extrabold text-sm text-slate-900 mb-2">${themes[method][idx]} (${g.length})</div>
      <ul class="space-y-1 text-xs font-medium text-slate-700">${g.map((m, mi) => `<li>${mi === 0 && method === 'leaders' ? '👑 ' : '• '}${m}</li>`).join('')}</ul>
    </div>
  `).join('');
  playTone(620, 0.12);
}

let quizIdx = 0, quizScore = 0;
const QUIZ_BANK = [
  { qKz: 'Қазақстанда ҚМЖ қай бұйрыққа сәйкес жасалады?', qRu: 'По какому приказу в РК составляется КСП?', opts: ['№130 бұйрық', '№100 бұйрық', '№55 бұйрық', '№200 бұйрық'], a: 0 },
  { qKz: 'Ом заңының формуласы қандай?', qRu: 'Какова формула закона Ома?', opts: ['I = U / R', 'F = m · a', 'E = m · c²', 'P = U · I'], a: 0 },
  { qKz: 'Судың химиялық формуласы?', qRu: 'Химическая формула воды?', opts: ['CO₂', 'H₂O', 'NaCl', 'O₂'], a: 1 },
  { qKz: 'Үшбұрыштың ішкі бұрыштарының қосындысы?', qRu: 'Сумма внутренних углов треугольника?', opts: ['90°', '360°', '180°', '270°'], a: 2 }
];
function renderMiniQuiz(stage) {
  const kz = state.lang === 'kz';
  if (quizIdx >= QUIZ_BANK.length) {
    stage.innerHTML = `
      <div class="text-center py-8 space-y-3">
        <div class="text-4xl">🏆</div>
        <h3 class="text-xl font-extrabold">${kz ? 'Викторина аяқталды!' : 'Викторина завершена!'}</h3>
        <p class="text-sm text-slate-600">${kz ? 'Нәтиже:' : 'Результат:'} <strong>${quizScore} / ${QUIZ_BANK.length}</strong></p>
        <button type="button" onclick="quizIdx=0; quizScore=0; initStudioAfterRender();" class="px-5 py-2.5 rounded-xl bg-indigo-600 text-white text-xs font-bold">${kz ? 'Қайта бастау' : 'Начать заново'}</button>
      </div>
    `;
    return;
  }
  const q = QUIZ_BANK[quizIdx];
  stage.innerHTML = `
    <div class="max-w-xl mx-auto space-y-4">
      <div class="flex justify-between text-xs font-bold text-slate-400"><span>${kz ? 'Сұрақ' : 'Вопрос'} ${quizIdx + 1} / ${QUIZ_BANK.length}</span><span>${kz ? 'Ұпай:' : 'Баллы:'} ${quizScore}</span></div>
      <h3 class="text-lg font-extrabold text-slate-900">${kz ? q.qKz : q.qRu}</h3>
      <div class="grid sm:grid-cols-2 gap-3">
        ${q.opts.map((o, i) => `<button type="button" onclick="answerQuiz(${i})" class="p-4 rounded-2xl border-2 border-slate-200 hover:border-indigo-500 hover:bg-indigo-50 text-left font-bold text-sm transition">${o}</button>`).join('')}
      </div>
    </div>
  `;
}
function answerQuiz(i) {
  if (i === QUIZ_BANK[quizIdx].a) { quizScore++; playTone(740, 0.12); showToast('+1!'); } else playTone(240, 0.15);
  quizIdx++; initStudioAfterRender();
}

let jepScore = 0, jepUsed = {};
function renderJeopardy(stage) {
  const kz = state.lang === 'kz';
  const cats = ['Математика', 'Физика', 'Тарих', 'Логика'];
  const pts = [100, 200, 300, 400];
  stage.innerHTML = `
    <div class="space-y-4">
      <div class="flex items-center justify-between">
        <div class="text-sm font-extrabold text-indigo-700">${kz ? 'Жалпы ұпай:' : 'Общий счёт:'} ${jepScore}</div>
        <button type="button" onclick="jepScore=0; jepUsed={}; initStudioAfterRender();" class="px-3 py-1.5 rounded-lg bg-slate-100 text-xs font-semibold">${kz ? 'Қайта бастау' : 'Сбросить'}</button>
      </div>
      <div class="grid grid-cols-4 gap-2.5">
        ${cats.map(c => `<div class="p-2.5 rounded-xl bg-slate-900 text-white text-center text-xs font-bold">${c}</div>`).join('')}
        ${pts.map((p, r) => cats.map((c, ci) => {
          const key = `${r}_${ci}`, used = jepUsed[key];
          return `<button type="button" ${used ? 'disabled' : ''} onclick="playJeopardy('${key}', '${c}', ${p})" class="p-4 rounded-xl font-extrabold text-base transition ${used ? 'bg-slate-100 text-slate-300' : 'bg-indigo-600 hover:bg-indigo-500 text-white shadow'}">${used ? '✓' : p}</button>`;
        }).join('')).join('')}
      </div>
    </div>
  `;
}
function playJeopardy(key, cat, pts) {
  jepUsed[key] = true;
  const kz = state.lang === 'kz';
  openModal(`
    <div class="space-y-4 text-center">
      <div class="text-xs font-bold text-indigo-600 uppercase">${cat} • ${pts} ${kz ? 'ұпай' : 'баллов'}</div>
      <h3 class="text-lg font-extrabold text-slate-900">${kz ? `${cat} пәні бойынша ${pts} ұпайлық тапсырманы орындаңыз!` : `Выполните задание по предмету «${cat}» на ${pts} баллов!`}</h3>
      <div class="flex justify-center gap-3 pt-2">
        <button type="button" onclick="jepScore+=${pts}; closeModal(); initStudioAfterRender(); playTone(780,0.15);" class="px-5 py-2.5 rounded-xl bg-emerald-600 text-white text-xs font-bold">+${pts} (${kz ? 'Дұрыс' : 'Верно'})</button>
        <button type="button" onclick="closeModal(); initStudioAfterRender();" class="px-5 py-2.5 rounded-xl bg-rose-100 text-rose-700 text-xs font-bold">0 (${kz ? 'Қате' : 'Неверно'})</button>
      </div>
    </div>
  `);
}

function renderLabsView() {
  const kz = state.lang === 'kz', m = state.labMode;
  return `
    <div class="space-y-5">
      <div>
        <h1 class="text-2xl font-extrabold text-slate-900">${t('navLabs')}</h1>
        <p class="text-xs text-slate-500 mt-0.5">${kz ? 'Физика, Химия, Биология және Математика пәндерінен интерактивті тәжірибелер' : 'Интерактивные опыты по физике, химии, биологии и математике'}</p>
      </div>
      <div class="flex flex-wrap gap-2">
        ${[
          { id: 'ohm', kz: 'Физика: Ом заңы', ru: 'Физика: Закон Ома' },
          { id: 'ph', kz: 'Химия: pH Индикатор', ru: 'Химия: pH Индикатор' },
          { id: 'micro', kz: 'Биология: Микроскоп', ru: 'Биология: Микроскоп' },
          { id: 'graph', kz: 'Математика: Графиктер', ru: 'Математика: Графики' }
        ].map(tb => `<button type="button" onclick="state.labMode='${tb.id}'; renderMain();" class="px-4 py-2 rounded-xl text-xs font-bold ${m === tb.id ? 'bg-cyan-600 text-white shadow' : 'bg-white border border-slate-200 text-slate-700'}">${kz ? tb.kz : tb.ru}</button>`).join('')}
      </div>
      <div id="lab-stage" class="bg-white rounded-3xl border border-slate-200 p-5 md:p-6"></div>
    </div>
  `;
}

function initLabAfterRender() {
  const stage = document.getElementById('lab-stage');
  if (!stage) return;
  const kz = state.lang === 'kz';
  if (state.labMode === 'ohm') {
    stage.innerHTML = `
      <div class="grid md:grid-cols-2 gap-6 items-center">
        <canvas id="lab-canvas" width="420" height="260" class="w-full bg-slate-950 rounded-2xl border border-slate-800"></canvas>
        <div class="space-y-4">
          <h3 class="font-extrabold text-lg">I = U / R</h3>
          <div><label class="flex justify-between text-xs font-bold mb-1"><span>${kz ? 'Кернеу (U)' : 'Напряжение (U)'}</span><span id="ohm-u-val">12 V</span></label><input id="ohm-u" type="range" min="1" max="24" value="12" oninput="drawOhmLab()" class="w-full accent-cyan-600" /></div>
          <div><label class="flex justify-between text-xs font-bold mb-1"><span>${kz ? 'Кедергі (R)' : 'Сопротивление (R)'}</span><span id="ohm-r-val">6 Ω</span></label><input id="ohm-r" type="range" min="1" max="20" value="6" oninput="drawOhmLab()" class="w-full accent-cyan-600" /></div>
          <div class="p-4 rounded-2xl bg-cyan-50 border border-cyan-200 text-center"><div class="text-xs text-cyan-700 font-semibold">${kz ? 'Ток күші (I)' : 'Сила тока (I)'}</div><div id="ohm-i-val" class="text-3xl font-extrabold text-cyan-900 mt-1">2.00 A</div></div>
        </div>
      </div>
    `;
    drawOhmLab();
  } else if (state.labMode === 'ph') {
    stage.innerHTML = `
      <div class="grid md:grid-cols-2 gap-6 items-center">
        <div class="flex flex-col items-center"><div class="w-40 h-48 rounded-b-3xl border-4 border-slate-300 border-t-0 flex items-end overflow-hidden bg-slate-50 shadow-inner"><div id="ph-liquid" class="w-full h-3/4 transition-colors duration-300 flex items-center justify-center text-white font-extrabold text-xl">pH 7.0</div></div></div>
        <div class="space-y-4">
          <h3 class="font-extrabold text-lg">${kz ? 'Қышқылдық-сілтілік шкала (pH 0–14)' : 'Шкала кислотности (pH 0–14)'}</h3>
          <input id="ph-slider" type="range" min="0" max="14" step="0.5" value="7" oninput="updatePhLab()" class="w-full accent-indigo-600" />
          <div id="ph-label" class="p-4 rounded-2xl bg-emerald-50 border border-emerald-200 text-sm font-bold text-emerald-800"></div>
        </div>
      </div>
    `;
    updatePhLab();
  } else if (state.labMode === 'micro') {
    stage.innerHTML = `
      <div class="grid md:grid-cols-2 gap-6 items-center">
        <div class="flex justify-center"><canvas id="micro-canvas" width="280" height="280" class="rounded-full border-8 border-slate-800 bg-slate-950 shadow-xl"></canvas></div>
        <div class="space-y-4">
          <div><label class="block text-xs font-bold mb-1">${kz ? 'Препаратты таңдау' : 'Выбор препарата'}</label>
            <select id="micro-spec" onchange="drawMicroLab()" class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-white text-sm">
              <option value="onion">${kz ? 'Пияз қабығының жасушасы' : 'Клетка кожицы лука'}</option>
              <option value="blood">${kz ? 'Эритроциттер (Қан жасушасы)' : 'Эритроциты (Клетки крови)'}</option>
              <option value="amoeba">${kz ? 'Кәдімгі амёба' : 'Амёба обыкновенная'}</option>
            </select>
          </div>
          <div><label class="flex justify-between text-xs font-bold mb-1"><span>${kz ? 'Үлкейту (Zoom)' : 'Увеличение (Zoom)'}</span><span id="micro-zoom-val">100x</span></label><input id="micro-zoom" type="range" min="40" max="400" step="20" value="100" oninput="drawMicroLab()" class="w-full accent-emerald-600" /></div>
        </div>
      </div>
    `;
    drawMicroLab();
  } else if (state.labMode === 'graph') {
    stage.innerHTML = `
      <div class="grid md:grid-cols-2 gap-6 items-center">
        <canvas id="graph-canvas" width="400" height="280" class="w-full bg-white rounded-2xl border border-slate-200"></canvas>
        <div class="space-y-4">
          <h3 class="font-extrabold text-lg">y = a·x² + b·x + c</h3>
          <div><label class="text-xs font-bold">a = <span id="ga-v">1</span></label><input id="ga" type="range" min="-3" max="3" step="0.5" value="1" oninput="drawGraphLab()" class="w-full" /></div>
          <div><label class="text-xs font-bold">b = <span id="gb-v">0</span></label><input id="gb" type="range" min="-5" max="5" step="0.5" value="0" oninput="drawGraphLab()" class="w-full" /></div>
          <div><label class="text-xs font-bold">c = <span id="gc-v">0</span></label><input id="gc" type="range" min="-5" max="5" step="0.5" value="0" oninput="drawGraphLab()" class="w-full" /></div>
        </div>
      </div>
    `;
    drawGraphLab();
  }
}

function drawOhmLab() {
  const u = parseFloat(document.getElementById('ohm-u').value), r = parseFloat(document.getElementById('ohm-r').value), i = u / r;
  document.getElementById('ohm-u-val').textContent = u + ' V';
  document.getElementById('ohm-r-val').textContent = r + ' Ω';
  document.getElementById('ohm-i-val').textContent = i.toFixed(2) + ' A';
  const c = document.getElementById('lab-canvas'), ctx = c.getContext('2d');
  ctx.clearRect(0, 0, c.width, c.height);
  ctx.strokeStyle = '#38bdf8'; ctx.lineWidth = 4; ctx.strokeRect(50, 40, 320, 180);
  const glow = Math.min(1, i / 4);
  ctx.beginPath(); ctx.arc(210, 40, 22, 0, Math.PI * 2);
  ctx.fillStyle = `rgba(250, 204, 21, ${0.2 + glow * 0.8})`; ctx.fill();
  ctx.strokeStyle = '#facc15'; ctx.stroke();
  ctx.fillStyle = '#ffffff'; ctx.font = 'bold 13px Inter, sans-serif';
  ctx.fillText(`U = ${u}V`, 185, 240); ctx.fillText(`R = ${r}Ω`, 185, 135);
}

function updatePhLab() {
  const ph = parseFloat(document.getElementById('ph-slider').value), liq = document.getElementById('ph-liquid'), lbl = document.getElementById('ph-label'), kz = state.lang === 'kz';
  liq.textContent = `pH ${ph}`;
  if (ph < 6.5) { liq.style.backgroundColor = ph < 3 ? '#dc2626' : '#f97316'; lbl.textContent = kz ? 'Қышқылды орта (Лакмус қызарады)' : 'Кислая среда (Лакмус краснеет)'; }
  else if (ph > 7.5) { liq.style.backgroundColor = ph > 11 ? '#4f46e5' : '#0ea5e9'; lbl.textContent = kz ? 'Сілтілі орта (Лакмус көгереді)' : 'Щелочная среда (Лакмус синеет)'; }
  else { liq.style.backgroundColor = '#10b981'; lbl.textContent = kz ? 'Бейтарап орта (Таза су)' : 'Нейтральная среда (Чистая вода)'; }
}

function drawMicroLab() {
  const spec = document.getElementById('micro-spec').value, zoom = parseInt(document.getElementById('micro-zoom').value, 10);
  document.getElementById('micro-zoom-val').textContent = zoom + 'x';
  const c = document.getElementById('micro-canvas'), ctx = c.getContext('2d');
  ctx.clearRect(0, 0, c.width, c.height);
  const scale = zoom / 100; ctx.save(); ctx.translate(140, 140); ctx.scale(scale, scale);
  if (spec === 'onion') {
    ctx.strokeStyle = '#4ade80';
    for (let x = -120; x < 120; x += 40) for (let y = -120; y < 120; y += 25) {
      ctx.strokeRect(x, y, 38, 23); ctx.beginPath(); ctx.arc(x + 19, y + 11, 4, 0, Math.PI * 2); ctx.fillStyle = '#22c55e'; ctx.fill();
    }
  } else if (spec === 'blood') {
    for (let k = 0; k < 22; k++) {
      const x = Math.sin(k * 7) * 90, y = Math.cos(k * 11) * 90;
      ctx.beginPath(); ctx.arc(x, y, 11, 0, Math.PI * 2); ctx.fillStyle = '#ef4444'; ctx.fill();
      ctx.beginPath(); ctx.arc(x, y, 4, 0, Math.PI * 2); ctx.fillStyle = '#991b1b'; ctx.fill();
    }
  } else {
    ctx.beginPath(); ctx.moveTo(0, -40); ctx.bezierCurveTo(50, -50, 60, 20, 20, 45); ctx.bezierCurveTo(-30, 60, -60, 10, -35, -30); ctx.closePath();
    ctx.fillStyle = 'rgba(56, 189, 248, 0.45)'; ctx.fill(); ctx.strokeStyle = '#38bdf8'; ctx.stroke();
    ctx.beginPath(); ctx.arc(5, 5, 8, 0, Math.PI * 2); ctx.fillStyle = '#0284c7'; ctx.fill();
  }
  ctx.restore();
}

function drawGraphLab() {
  const a = parseFloat(document.getElementById('ga').value), b = parseFloat(document.getElementById('gb').value), cVal = parseFloat(document.getElementById('gc').value);
  document.getElementById('ga-v').textContent = a; document.getElementById('gb-v').textContent = b; document.getElementById('gc-v').textContent = cVal;
  const c = document.getElementById('graph-canvas'), ctx = c.getContext('2d');
  ctx.clearRect(0, 0, c.width, c.height);
  const ox = c.width / 2, oy = c.height / 2, s = 22;
  ctx.strokeStyle = '#e2e8f0'; ctx.lineWidth = 1;
  for (let i = -10; i <= 10; i++) {
    ctx.beginPath(); ctx.moveTo(ox + i * s, 0); ctx.lineTo(ox + i * s, c.height); ctx.stroke();
    ctx.beginPath(); ctx.moveTo(0, oy + i * s); ctx.lineTo(c.width, oy + i * s); ctx.stroke();
  }
  ctx.strokeStyle = '#64748b'; ctx.lineWidth = 1.5;
  ctx.beginPath(); ctx.moveTo(ox, 0); ctx.lineTo(ox, c.height); ctx.stroke();
  ctx.beginPath(); ctx.moveTo(0, oy); ctx.lineTo(c.width, oy); ctx.stroke();
  ctx.strokeStyle = '#4f46e5'; ctx.lineWidth = 2.5; ctx.beginPath();
  for (let px = 0; px <= c.width; px++) {
    const x = (px - ox) / s, y = a * x * x + b * x + cVal, py = oy - y * s;
    if (px === 0) ctx.moveTo(px, py); else ctx.lineTo(px, py);
  }
  ctx.stroke();
}

function renderWeeksView() {
  const kz = state.lang === 'kz';
  return `
    <div class="space-y-6">
      <div>
        <h1 class="text-2xl font-extrabold text-slate-900">${t('navWeeks')}</h1>
        <p class="text-xs text-slate-500 mt-0.5">${kz ? 'Барлық пәндер бойынша 5 күндік апталық сценарийі және Мадақтама генераторы' : '5-дневные планы предметных недель для всех предметов и генератор грамот'}</p>
      </div>
      <div class="bg-white rounded-3xl border border-slate-200 p-6 space-y-4">
        <div class="grid sm:grid-cols-2 gap-3">
          <div><label class="block text-xs font-bold mb-1">${kz ? 'Пәнді таңдаңыз' : 'Выберите предмет'}</label>
            <select id="week-subj" class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-white text-sm">${SUBJECTS.map(s => `<option value="${s.id}">${kz ? s.kz : s.ru}</option>`).join('')}</select>
          </div>
          <div><label class="block text-xs font-bold mb-1">${kz ? 'Апталық тақырыбы' : 'Девиз / Тема недели'}</label><input id="week-theme" type="text" value="${kz ? 'Білім мен ғылым — болашақ кілті' : 'Знания и наука — ключ к будущему'}" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm" /></div>
        </div>
        <div class="grid md:grid-cols-5 gap-3 pt-2">
          ${[
            { d: kz ? 'Дүйсенбі' : 'Понедельник', t: kz ? 'Ашылу салтанаты, Флешмоб, Стенгазета' : 'Открытие, Флешмоб, Стенгазета' },
            { d: kz ? 'Сейсенбі' : 'Вторник', t: kz ? 'Интеллектуалды марафон & Квест' : 'Интеллектуальный марафон и Квест' },
            { d: kz ? 'Сәрсенбі' : 'Среда', t: kz ? 'Ашық сабақтар & Зертхана күні' : 'Открытые уроки и День лаборатории' },
            { d: kz ? 'Бейсенбі' : 'Четверг', t: kz ? 'Жобалар жәрмеңкесі & Дебат' : 'Ярмарка проектов и Дебаты' },
            { d: kz ? 'Жұма' : 'Пятница', t: kz ? 'Қорытынды, Марапаттау, Гала-концерт' : 'Закрытие, Награждение, Гала-концерт' }
          ].map((x, idx) => `<div class="p-4 rounded-2xl bg-indigo-50/60 border border-indigo-100"><div class="text-xs font-extrabold text-indigo-700">${idx + 1}-күн • ${x.d}</div><div class="text-xs text-slate-700 mt-1.5 font-medium">${x.t}</div></div>`).join('')}
        </div>
      </div>

      <div class="bg-white rounded-3xl border border-slate-200 p-6 grid md:grid-cols-2 gap-6 items-center">
        <div class="space-y-3 no-print">
          <h3 class="font-extrabold text-lg">${kz ? 'Мадақтама / Сертификат генераторы' : 'Генератор Грамот / Сертификатов'}</h3>
          <input id="cert-school" type="text" value="${kz ? '№1 жалпы орта білім беретін мектебі' : 'Средняя общеобразовательная школа №1'}" oninput="updateCert()" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm" />
          <input id="cert-name" type="text" value="Аружан Серікқызы" oninput="updateCert()" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm" />
          <input id="cert-nom" type="text" value="${kz ? 'Пәндік апталықта үздік нәтиже көрсеткені үшін' : 'За отличные результаты в предметной неделе'}" oninput="updateCert()" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-sm" />
          <button type="button" onclick="window.print()" class="px-5 py-2.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-white font-bold text-xs">${kz ? 'Басып шығару / PDF сақтау' : 'Печать / Сохранить PDF'}</button>
        </div>
        <div class="border-8 border-double border-amber-500 rounded-2xl p-6 text-center bg-gradient-to-br from-amber-50 to-white shadow-inner">
          <div class="text-[11px] font-bold uppercase tracking-widest text-amber-700" id="cp-school">№1 жалпы орта білім беретін мектебі</div>
          <div class="text-2xl font-extrabold text-slate-900 mt-3 tracking-wide">${kz ? 'МАДАҚТАМА' : 'ГРАМОТА'}</div>
          <div class="text-xs text-slate-500 mt-2">${kz ? 'Марапатталады:' : 'Награждается:'}</div>
          <div class="text-xl font-extrabold text-indigo-700 mt-1" id="cp-name">Аружан Серікқызы</div>
          <div class="text-xs text-slate-700 mt-3 max-w-xs mx-auto" id="cp-nom">${kz ? 'Пәндік апталықта үздік нәтиже көрсеткені үшін' : 'За отличные результаты в предметной неделе'}</div>
          <div class="mt-5 text-[10px] text-slate-400">2026</div>
        </div>
      </div>
    </div>
  `;
}

function updateCert() {
  document.getElementById('cp-school').textContent = document.getElementById('cert-school').value;
  document.getElementById('cp-name').textContent = document.getElementById('cert-name').value;
  document.getElementById('cp-nom').textContent = document.getElementById('cert-nom').value;
}

function renderKmzhView() {
  const kz = state.lang === 'kz';
  const myPlans = store.savedKmzh.filter(x => x.authorId === state.currentUser.id);
  return `
    <div class="space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 no-print">
        <div>
          <h1 class="text-2xl font-extrabold text-slate-900">${t('navKmzh')}</h1>
          <p class="text-xs text-slate-500 mt-0.5">${kz ? 'ҚР Оқу-ағарту министрлігінің №130 бұйрығына толық сәйкес бірегей ҚМЖ' : 'Уникальный КСП в строгом соответствии с Приказом №130 МП РК'}</p>
        </div>
        ${state.kmzhDraft ? `
          <div class="flex flex-wrap gap-2">
            <button type="button" onclick="saveCurrentKmzh()" class="px-4 py-2 rounded-xl bg-emerald-600 text-white text-xs font-bold">💾 ${kz ? 'Сақтау' : 'Сохранить'}</button>
            <button type="button" onclick="exportKmzhWord()" class="px-4 py-2 rounded-xl bg-indigo-600 text-white text-xs font-bold">📄 Word (.doc)</button>
            <button type="button" onclick="window.print()" class="px-4 py-2 rounded-xl bg-slate-800 text-white text-xs font-bold">🖨️ PDF / ${kz ? 'Басып шығару' : 'Печать'}</button>
          </div>
        ` : ''}
      </div>

      <div class="bg-white rounded-3xl border border-slate-200 p-5 md:p-6 space-y-4 no-print">
        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-3">
          <div><label class="block text-xs font-bold mb-1">${kz ? 'Білім беру ұйымы' : 'Организация образования'}</label><input id="k-school" type="text" value="${kz ? '«№1 жалпы орта білім беретін мектебі» КММ' : 'КГУ «Средняя общеобразовательная школа №1»'}" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-xs" /></div>
          <div><label class="block text-xs font-bold mb-1">${kz ? 'Пән' : 'Предмет'}</label><select id="k-subject" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-xs bg-white">${SUBJECTS.map(s => `<option value="${s.id}">${kz ? s.kz : s.ru}</option>`).join('')}</select></div>
          <div><label class="block text-xs font-bold mb-1">${kz ? 'Сынып' : 'Класс'}</label><select id="k-grade" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-xs bg-white">${Array.from({ length: 11 }, (_, i) => i + 1).map(g => `<option value="${g}" ${g === 7 ? 'selected' : ''}>${g}</option>`).join('')}</select></div>
          <div><label class="block text-xs font-bold mb-1">${kz ? 'Күні' : 'Дата'}</label><input id="k-date" type="date" value="2026-12-10" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-xs" /></div>
        </div>
        <div class="grid sm:grid-cols-3 gap-3">
          <div><label class="block text-xs font-bold mb-1">${kz ? 'Бөлім' : 'Раздел'}</label><input id="k-section" type="text" placeholder="${kz ? 'Мысалы: Жай бөлшектер' : 'Например: Обыкновенные дроби'}" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-xs" /></div>
          <div class="sm:col-span-2"><label class="block text-xs font-bold mb-1">${kz ? 'Сабақтың тақырыбы' : 'Тема урока'} *</label><input id="k-topic" type="text" placeholder="${kz ? 'Сабақ тақырыбын жазыңыз...' : 'Введите тему урока...'}" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-xs" /></div>
        </div>
        <div class="grid sm:grid-cols-2 gap-3">
          <div><label class="block text-xs font-bold mb-1">${kz ? 'Оқу бағдарламасына сәйкес оқыту мақсаттары' : 'Цели обучения (по программе)'}</label><input id="k-goals" type="text" placeholder="7.1.2.1 ..." class="w-full px-3 py-2 rounded-xl border border-slate-200 text-xs" /></div>
          <div><label class="block text-xs font-bold mb-1">${kz ? 'Құндылықтар (Біртұтас тәрбие)' : 'Ценности (Единое воспитание)'}</label><input id="k-values" type="text" value="${kz ? 'Әділдік және жауапкершілік, еңбекқорлық' : 'Справедливость и ответственность, трудолюбие'}" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-xs" /></div>
        </div>
        ${state.kmzhAttachments.length ? `
          <div class="text-xs bg-indigo-50 p-3 rounded-xl flex flex-wrap items-center gap-2">
            <span class="font-bold text-indigo-800">${kz ? 'Қосылған ресурстар:' : 'Прикреплённые ресурсы:'}</span>
            ${state.kmzhAttachments.map(a => `<span class="px-2 py-0.5 rounded bg-white border border-indigo-200 text-indigo-700">${a}</span>`).join('')}
            <button type="button" onclick="state.kmzhAttachments=[]; renderMain();" class="text-rose-600 font-bold ml-auto">${kz ? 'Тазалау' : 'Очистить'}</button>
          </div>
        ` : ''}
        <button type="button" onclick="generateUniqueKmzh()" class="px-6 py-3 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-extrabold text-sm shadow-lg">✨ ${kz ? 'Бірегей ҚМЖ құрастыру (№130 бұйрық)' : 'Сгенерировать уникальный КСП (Приказ №130)'}</button>
      </div>

      ${state.kmzhDraft ? renderKmzhDocument(state.kmzhDraft) : ''}

      ${myPlans.length ? `
        <div class="bg-white rounded-3xl border border-slate-200 p-5 no-print">
          <h3 class="font-bold text-sm mb-3">${kz ? 'Сақталған ҚМЖ жоспарларым' : 'Мои сохранённые КСП'} (${myPlans.length})</h3>
          <div class="space-y-2">${myPlans.map(p => `<div class="flex items-center justify-between p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs"><div><strong>${p.topic}</strong> — ${p.grade} ${kz ? 'сынып' : 'кл'} (${p.date})</div><button type="button" onclick="loadSavedKmzh('${p.id}')" class="px-3 py-1 rounded-lg bg-indigo-600 text-white font-bold">${kz ? 'Ашу' : 'Открыть'}</button></div>`).join('')}</div>
        </div>
      ` : ''}
    </div>
  `;
}

function generateUniqueKmzh() {
  const kz = state.lang === 'kz';
  const subjId = document.getElementById('k-subject').value;
  const subjObj = SUBJECTS.find(s => s.id === subjId);
  const subjName = kz ? subjObj.kz : subjObj.ru;
  const grade = document.getElementById('k-grade').value;
  const topic = document.getElementById('k-topic').value.trim() || (kz ? `${subjName} бойынша жаңа тақырып` : `Новая тема по предмету ${subjName}`);
  const section = document.getElementById('k-section').value.trim() || (kz ? 'Негізгі бөлім' : 'Основной раздел');
  const progGoals = document.getElementById('k-goals').value.trim() || `${grade}.1.1.1 — ${topic}`;
  const values = document.getElementById('k-values').value.trim();

  const seed = Math.floor(Math.random() * 9000) + 1;
  const m1 = getCatalogItem('method', seed), m2 = getCatalogItem('method', (seed + 37) % 10000 + 1), m3 = getCatalogItem('method', (seed + 113) % 10000 + 1);
  const g1 = getCatalogItem('game', (seed + 53) % 10000 + 1), v1 = getCatalogItem('visual', (seed + 71) % 10000 + 1);
  const extraRes = state.kmzhAttachments.length ? state.kmzhAttachments.join(', ') : '';

  state.kmzhDraft = {
    id: 'kmzh_' + Date.now(), authorId: state.currentUser.id,
    school: document.getElementById('k-school').value, subject: subjName, section,
    teacher: state.currentUser.fullName, date: document.getElementById('k-date').value, grade, topic, progGoals,
    lessonGoals: kz
      ? `Барлық оқушылар: «${topic}» тақырыбының негізгі ұғымдарын түсінеді; Көпшілігі: практикалық тапсырмаларда қолданады; Кейбірі: талдау жасап, қорытынды шығарады.`
      : `Все ученики: понимают ключевые понятия темы «${topic}»; Большинство: применяют на практике; Некоторые: анализируют и делают выводы.`,
    values,
    rows: kz ? [
      { stage: 'Сабақтың басы\nҰйымдастыру, топқа бөлу\n(5 мин)', teacher: `Сәлемдесу, жағымды ахуал орнату. Оқушыларды «Түрлі-түсті карточкалар» арқылы топқа бөледі. «${m1.titleKz.split('—')[0]}» әдісімен өткен тақырыпты пысықтап, сабақ мақсатын анықтайды.`, student: `Амандасады, топтарға бірігеді. Өткен тақырып бойынша сұрақтарға жауап беріп, сабақтың мақсатын болжайды.`, assess: `ҚБ: Мадақтау, «Бас бармақ» әдісі. Дескриптор: сұрақтарға нақты жауап береді (1 балл).`, resources: `Топқа бөлу карточкалары, интербелсенді тақта, ${v1.titleKz}` },
      { stage: 'Сабақтың ортасы\nЖаңа сабақты меңгеру\n(15 мин)', teacher: `Жаңа тақырыпты «${m2.titleKz.split('—')[0]}» әдісі арқылы түсіндіреді. Әр топқа зерттеу тапсырмасын ұсынады.`, student: `Мәтінмен және көрнекілікпен танысады, топта талқылап, постер немесе сызба қорғайды.`, assess: `ҚБ: «Екі жұлдыз, бір тілек». Дескриптор: негізгі фактілерді анықтайды (3 балл), мысал келтіреді (2 балл).`, resources: `${v1.titleKz}, оқулық, маркерлер ${extraRes ? ', ' + extraRes : ''}` },
      { stage: 'Бекіту және ойын\n(Саралау тапсырмасы)\n(18 мин)', teacher: `Тақырыпты бекіту үшін «${g1.titleKz}» ойынын ұйымдастырады. Ерекше білім беруді қажет ететін оқушыларға қолдау карточкасын береді.`, student: `Ойын ережесі бойынша жеке және топтық тапсырмаларды орындайды, өз шешімін дәлелдейді.`, assess: `Дескриптор: есеп/тапсырма алгоритмін дұрыс қолданады (3 балл). Баллдық жүйе (1–10 балл).`, resources: `UstazHub ойын модулі, деңгейлік карточкалар` },
      { stage: 'Сабақтың соңы\nРефлексия\n(7 мин)', teacher: `«${m3.titleKz.split('—')[0]}» әдісімен сабақты қорытындылайды. Үй тапсырмасын түсіндіреді.`, student: `Сабақтағы жетістігі мен қиындығын стикерге жазып, кері байланыс береді.`, assess: `Мұғалімнің қорытынды кері байланысы, 10 балдық шкала бойынша бағалау.`, resources: `Рефлексия парағы, стикерлер` }
    ] : [
      { stage: 'Начало урока\nОрг. момент, деление на группы\n(5 мин)', teacher: `Приветствие, создание коллаборативной среды. Делит класс на группы методом «Цветные карточки». Приёмом «${m1.titleRu.split('—')[0]}» актуализирует знания и выводит тему урока.`, student: `Приветствуют учителя, объединяются в группы, отвечают на вопросы и формулируют цель урока.`, assess: `ФО: Словесная похвала, «Большой палец». Дескриптор: отвечает на вводные вопросы (1 балл).`, resources: `Карточки для деления, интерактивная доска, ${v1.titleRu}` },
      { stage: 'Середина урока\nИзучение нового материала\n(15 мин)', teacher: `Организует освоение темы «${topic}» через приём «${m2.titleRu.split('—')[0]}». Направляет групповую работу.`, student: `Изучают материал и наглядность, обсуждают в группе, оформляют и защищают мини-проект.`, assess: `ФО: «Две звезды, одно пожелание». Дескриптор: выделяет ключевые факты (3 балла), приводит примеры (2 балла).`, resources: `${v1.titleRu}, учебник, постеры ${extraRes ? ', ' + extraRes : ''}` },
      { stage: 'Закрепление и игра\n(Дифференциация)\n(18 мин)', teacher: `Проводит учебную игру «${g1.titleRu}». Предоставляет карточки поддержки для дифференцированной работы.`, student: `Выполняют индивидуальные и групповые игровые задания, аргументируют ответы.`, assess: `Дескриптор: верно применяет алгоритм (3 балла). Итоговое оценивание по 10-балльной шкале.`, resources: `Игровой модуль UstazHub, разноуровневые карточки` },
      { stage: 'Конец урока\nРефлексия\n(7 мин)', teacher: `Подводит итоги методом «${m3.titleRu.split('—')[0]}». Задаёт дифференцированное домашнее задание.`, student: `Оценивают свою работу на уроке, оставляют обратную связь.`, assess: `Итоговая обратная связь учителя и выставление баллов.`, resources: `Лист рефлексии, стикеры` }
    ]
  };
  renderMain();
  showToast(kz ? 'Бірегей ҚМЖ дайын!' : 'Уникальный КСП готов!');
}

function renderKmzhDocument(d) {
  const kz = state.lang === 'kz';
  return `
    <div id="kmzh-print-area" class="bg-white rounded-3xl border border-slate-200 p-6 md:p-8 shadow-sm space-y-4">
      <div class="text-center border-b border-slate-200 pb-4">
        <div class="text-xs font-bold text-slate-500 uppercase">${d.school}</div>
        <h2 class="text-lg font-extrabold text-slate-900 mt-1">${kz ? 'Қысқа мерзімді (сабақ) жоспары (№130 бұйрық)' : 'Краткосрочный (поурочный) план (Приказ №130)'}</h2>
      </div>
      <table class="w-full text-xs border-collapse border border-slate-300">
        <tr><td class="border border-slate-300 p-2 font-bold bg-slate-50 w-1/3">${kz ? 'Бөлім' : 'Раздел'}</td><td class="border border-slate-300 p-2" contenteditable="true">${d.section}</td></tr>
        <tr><td class="border border-slate-300 p-2 font-bold bg-slate-50">${kz ? 'Педагогтің аты-жөні' : 'ФИО педагога'}</td><td class="border border-slate-300 p-2" contenteditable="true">${d.teacher}</td></tr>
        <tr><td class="border border-slate-300 p-2 font-bold bg-slate-50">${kz ? 'Күні' : 'Дата'}</td><td class="border border-slate-300 p-2" contenteditable="true">${d.date}</td></tr>
        <tr><td class="border border-slate-300 p-2 font-bold bg-slate-50">${kz ? 'Сынып / Қатысушылар / Қатыспағандар' : 'Класс / Присутствующие / Отсутствующие'}</td><td class="border border-slate-300 p-2" contenteditable="true">${d.grade} | ${kz ? 'Қатысқаны: ___  Қатыспағаны: ___' : 'Присутствует: ___  Отсутствует: ___'}</td></tr>
        <tr><td class="border border-slate-300 p-2 font-bold bg-slate-50">${kz ? 'Сабақтың тақырыбы' : 'Тема урока'}</td><td class="border border-slate-300 p-2 font-semibold" contenteditable="true">${d.topic}</td></tr>
        <tr><td class="border border-slate-300 p-2 font-bold bg-slate-50">${kz ? 'Оқу бағдарламасына сәйкес оқыту мақсаттары' : 'Цели обучения в соответствии с учебной программой'}</td><td class="border border-slate-300 p-2" contenteditable="true">${d.progGoals}</td></tr>
        <tr><td class="border border-slate-300 p-2 font-bold bg-slate-50">${kz ? 'Сабақтың мақсаты' : 'Цели урока'}</td><td class="border border-slate-300 p-2" contenteditable="true">${d.lessonGoals}</td></tr>
        <tr><td class="border border-slate-300 p-2 font-bold bg-slate-50">${kz ? 'Құндылықтарды дарыту' : 'Привитие ценностей'}</td><td class="border border-slate-300 p-2" contenteditable="true">${d.values}</td></tr>
      </table>
      <div class="font-bold text-sm text-slate-900 pt-2">${kz ? 'Сабақтың барысы (45 минут)' : 'Ход урока (45 минут)'}</div>
      <div class="overflow-x-auto">
        <table class="w-full text-xs border-collapse border border-slate-300">
          <thead class="bg-indigo-50 text-indigo-950 font-bold">
            <tr>
              <th class="border border-slate-300 p-2 text-left w-32">${kz ? 'Сабақтың кезеңі / уақыты' : 'Этап урока / время'}</th>
              <th class="border border-slate-300 p-2 text-left">${kz ? 'Педагогтің әрекеті' : 'Действия педагога'}</th>
              <th class="border border-slate-300 p-2 text-left">${kz ? 'Оқушының әрекеті' : 'Действия ученика'}</th>
              <th class="border border-slate-300 p-2 text-left">${kz ? 'Бағалау' : 'Оценивание'}</th>
              <th class="border border-slate-300 p-2 text-left">${kz ? 'Ресурстар' : 'Ресурсы'}</th>
            </tr>
          </thead>
          <tbody>
            ${d.rows.map(r => `
              <tr>
                <td class="border border-slate-300 p-2 font-semibold whitespace-pre-line align-top" contenteditable="true">${r.stage}</td>
                <td class="border border-slate-300 p-2 align-top" contenteditable="true">${r.teacher}</td>
                <td class="border border-slate-300 p-2 align-top" contenteditable="true">${r.student}</td>
                <td class="border border-slate-300 p-2 align-top" contenteditable="true">${r.assess}</td>
                <td class="border border-slate-300 p-2 align-top" contenteditable="true">${r.resources}</td>
              </tr>
            `).join('')}
          </tbody>
        </table>
      </div>
    </div>
  `;
}

function saveCurrentKmzh() {
  if (!state.kmzhDraft) return;
  const idx = store.savedKmzh.findIndex(x => x.id === state.kmzhDraft.id);
  if (idx >= 0) store.savedKmzh[idx] = state.kmzhDraft; else store.savedKmzh.unshift(state.kmzhDraft);
  saveStore(); showToast(t('saveSuccess')); renderMain();
}
function loadSavedKmzh(id) {
  const found = store.savedKmzh.find(x => x.id === id);
  if (found) { state.kmzhDraft = JSON.parse(JSON.stringify(found)); renderMain(); }
}
function exportKmzhWord() {
  const el = document.getElementById('kmzh-print-area');
  if (!el) return;
  const html = `<html><head><meta charset="utf-8"><style>table{border-collapse:collapse;width:100%;font-family:Times New Roman;font-size:11pt;}td,th{border:1px solid #000;padding:6px;}</style></head><body>${el.innerHTML}</body></html>`;
  const blob = new Blob(['\ufeff', html], { type: 'application/msword' });
  const a = document.createElement('a'); a.href = URL.createObjectURL(blob); a.download = `KMZH_130_${state.kmzhDraft.grade}cl.doc`; a.click();
}

function renderPortfolioView() {
  const kz = state.lang === 'kz', uid = state.currentUser.id;
  const p = store.portfolios[uid] || {
    fullName: state.currentUser.fullName, subject: state.currentUser.subject, education: '',
    category: kz ? 'Педагог-сарапшы' : 'Педагог-эксперт', experience: '7', methodTheme: '',
    courses: '', teacherAchievements: '', studentAchievements: '', publications: ''
  };
  return `
    <div class="space-y-6">
      <div class="flex items-center justify-between no-print">
        <div>
          <h1 class="text-2xl font-extrabold text-slate-900">${t('navPortfolio')}</h1>
          <p class="text-xs text-slate-500 mt-0.5">${kz ? 'Анкетаны толтырып, дайын Ұстаз портфолиосын сақтаңыз және басып шығарыңыз' : 'Заполните анкету и сформируйте готовое Портфолио учителя'}</p>
        </div>
        <button type="button" onclick="window.print()" class="px-4 py-2 rounded-xl bg-slate-800 text-white text-xs font-bold">🖨️ ${kz ? 'Басып шығару / PDF' : 'Печать / PDF'}</button>
      </div>
      <div class="grid lg:grid-cols-2 gap-6">
        <form id="portfolio-form" class="bg-white rounded-3xl border border-slate-200 p-6 space-y-3 text-sm no-print">
          <h3 class="font-extrabold text-base mb-2">${kz ? 'Мұғалім анкетасы' : 'Анкета педагога'}</h3>
          <div class="grid sm:grid-cols-2 gap-3">
            <div><label class="block text-xs font-bold mb-1">${kz ? 'Аты-жөні' : 'ФИО'}</label><input id="pf-name" type="text" value="${p.fullName}" class="w-full px-3 py-2 rounded-xl border border-slate-200" /></div>
            <div><label class="block text-xs font-bold mb-1">${kz ? 'Пәні' : 'Предмет'}</label><input id="pf-subj" type="text" value="${p.subject}" class="w-full px-3 py-2 rounded-xl border border-slate-200" /></div>
          </div>
          <div class="grid sm:grid-cols-3 gap-3">
            <div><label class="block text-xs font-bold mb-1">${kz ? 'Санаты' : 'Категория'}</label><input id="pf-cat" type="text" value="${p.category}" class="w-full px-3 py-2 rounded-xl border border-slate-200" /></div>
            <div><label class="block text-xs font-bold mb-1">${kz ? 'Еңбек өтілі (жыл)' : 'Стаж (лет)'}</label><input id="pf-exp" type="number" value="${p.experience}" class="w-full px-3 py-2 rounded-xl border border-slate-200" /></div>
            <div><label class="block text-xs font-bold mb-1">${kz ? 'Білімі' : 'Образование'}</label><input id="pf-edu" type="text" value="${p.education}" placeholder="Жоғары / Высшее" class="w-full px-3 py-2 rounded-xl border border-slate-200" /></div>
          </div>
          <div><label class="block text-xs font-bold mb-1">${kz ? 'Әдістемелік тақырыбы' : 'Методическая тема'}</label><input id="pf-theme" type="text" value="${p.methodTheme}" class="w-full px-3 py-2 rounded-xl border border-slate-200" /></div>
          <div><label class="block text-xs font-bold mb-1">${kz ? 'Біліктілік арттыру курстары' : 'Курсы повышения квалификации'}</label><textarea id="pf-courses" rows="2" class="w-full px-3 py-2 rounded-xl border border-slate-200">${p.courses}</textarea></div>
          <div><label class="block text-xs font-bold mb-1">${kz ? 'Мұғалім жетістіктері' : 'Достижения педагога'}</label><textarea id="pf-teach" rows="2" class="w-full px-3 py-2 rounded-xl border border-slate-200">${p.teacherAchievements}</textarea></div>
          <div><label class="block text-xs font-bold mb-1">${kz ? 'Оқушы жетістіктері' : 'Достижения учеников'}</label><textarea id="pf-stud" rows="2" class="w-full px-3 py-2 rounded-xl border border-slate-200">${p.studentAchievements}</textarea></div>
          <div><label class="block text-xs font-bold mb-1">${kz ? 'Ашық сабақтар мен жарияланымдар' : 'Открытые уроки и публикации'}</label><textarea id="pf-pub" rows="2" class="w-full px-3 py-2 rounded-xl border border-slate-200">${p.publications}</textarea></div>
          <button type="button" onclick="savePortfolio()" class="w-full py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold">${kz ? 'Портфолионы сақтау' : 'Сохранить портфолио'}</button>
        </form>
        <div class="bg-white rounded-3xl border border-slate-200 p-6 space-y-4">
          <div class="border-b border-slate-200 pb-4 flex items-center gap-4">
            <div class="w-16 h-16 rounded-2xl bg-indigo-600 text-white flex items-center justify-center text-2xl font-extrabold">${(p.fullName || 'U')[0]}</div>
            <div>
              <div class="text-xs font-bold text-indigo-600 uppercase">${kz ? 'Ұстаз портфолиосы' : 'Портфолио педагога'}</div>
              <h2 class="text-xl font-extrabold text-slate-900">${p.fullName}</h2>
              <div class="text-xs text-slate-500">${p.subject} • ${p.category} • ${p.experience} ${kz ? 'жыл' : 'лет'}</div>
            </div>
          </div>
          <div class="space-y-3 text-xs leading-relaxed">
            <div><span class="font-bold text-slate-700">${kz ? 'Білімі:' : 'Образование:'}</span> ${p.education || '—'}</div>
            <div><span class="font-bold text-slate-700">${kz ? 'Әдістемелік тақырып:' : 'Методическая тема:'}</span> ${p.methodTheme || '—'}</div>
            <div class="p-3 rounded-xl bg-slate-50"><div class="font-bold text-slate-800 mb-1">${kz ? 'Курстар:' : 'Курсы:'}</div>${p.courses || '—'}</div>
            <div class="p-3 rounded-xl bg-emerald-50"><div class="font-bold text-emerald-900 mb-1">${kz ? 'Мұғалім жетістіктері:' : 'Достижения педагога:'}</div>${p.teacherAchievements || '—'}</div>
            <div class="p-3 rounded-xl bg-indigo-50"><div class="font-bold text-indigo-900 mb-1">${kz ? 'Оқушы жетістіктері:' : 'Достижения учеников:'}</div>${p.studentAchievements || '—'}</div>
            <div class="p-3 rounded-xl bg-amber-50"><div class="font-bold text-amber-900 mb-1">${kz ? 'Жарияланымдар:' : 'Публикации:'}</div>${p.publications || '—'}</div>
          </div>
        </div>
      </div>
    </div>
  `;
}

function savePortfolio() {
  store.portfolios[state.currentUser.id] = {
    fullName: document.getElementById('pf-name').value, subject: document.getElementById('pf-subj').value,
    category: document.getElementById('pf-cat').value, experience: document.getElementById('pf-exp').value,
    education: document.getElementById('pf-edu').value, methodTheme: document.getElementById('pf-theme').value,
    courses: document.getElementById('pf-courses').value, teacherAchievements: document.getElementById('pf-teach').value,
    studentAchievements: document.getElementById('pf-stud').value, publications: document.getElementById('pf-pub').value
  };
  saveStore(); showToast(t('saveSuccess')); renderMain();
}

function renderAdminView() {
  if (state.currentUser.role !== 'organizer') return '';
  const kz = state.lang === 'kz';
  return `
    <div class="space-y-6">
      <div>
        <h1 class="text-2xl font-extrabold text-slate-900">${t('navAdmin')}</h1>
        <p class="text-xs text-slate-500 mt-0.5">${kz ? 'Шексіз мұғалімдерге логин мен құпиясөз беру және белсенділігін бақылау' : 'Выдача логинов и паролей неограниченному числу учителей и контроль активности'}</p>
      </div>
      <div class="bg-white rounded-3xl border border-slate-200 p-5">
        <h3 class="font-bold text-sm mb-3">${kz ? 'Жаңа мұғалім қосу' : 'Добавить нового учителя'}</h3>
        <form id="admin-add-user" class="grid sm:grid-cols-2 lg:grid-cols-5 gap-3 text-xs">
          <input id="nu-name" type="text" required placeholder="${kz ? 'Аты-жөні (Толық)' : 'ФИО полностью'}" class="px-3 py-2 rounded-xl border border-slate-200" />
          <input id="nu-subj" type="text" required placeholder="${kz ? 'Пәні' : 'Предмет'}" class="px-3 py-2 rounded-xl border border-slate-200" />
          <input id="nu-login" type="text" required placeholder="Логин" class="px-3 py-2 rounded-xl border border-slate-200" />
          <input id="nu-pass" type="text" required placeholder="${kz ? 'Құпиясөз' : 'Пароль'}" class="px-3 py-2 rounded-xl border border-slate-200" />
          <button type="submit" class="px-4 py-2 rounded-xl bg-indigo-600 text-white font-bold hover:bg-indigo-700">${kz ? '+ Қосу' : '+ Создать'}</button>
        </form>
      </div>
      <div class="bg-white rounded-3xl border border-slate-200 overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-xs text-left">
            <thead class="bg-slate-50 border-b border-slate-200 text-slate-600 font-bold">
              <tr><th class="p-3.5">${kz ? 'Мұғалім' : 'Учитель'}</th><th class="p-3.5">${kz ? 'Пәні' : 'Предмет'}</th><th class="p-3.5">Логин / Пароль</th><th class="p-3.5">${kz ? 'Материал / ҚМЖ' : 'Материалы / КСП'}</th><th class="p-3.5">${kz ? 'Мәртебесі' : 'Статус'}</th></tr>
            </thead>
            <tbody class="divide-y divide-slate-100">
              ${store.users.map(u => {
                const cnt = store.customItems.filter(x => x.authorId === u.id).length;
                const kCnt = store.savedKmzh.filter(x => x.authorId === u.id).length;
                return `
                  <tr>
                    <td class="p-3.5 font-semibold text-slate-900">${u.fullName}</td>
                    <td class="p-3.5 text-slate-600">${u.subject}</td>
                    <td class="p-3.5 font-mono text-indigo-700">${u.username} / ${u.password}</td>
                    <td class="p-3.5">${cnt} / ${kCnt}</td>
                    <td class="p-3.5">
                      ${u.id === state.currentUser.id ? `<span class="px-2 py-0.5 rounded bg-amber-100 text-amber-800 font-bold">Admin</span>` : `<button type="button" onclick="toggleUserActive('${u.id}')" class="px-2.5 py-1 rounded-lg font-bold ${u.active ? 'bg-emerald-100 text-emerald-700' : 'bg-rose-100 text-rose-700'}">${u.active ? (kz ? 'Белсенді' : 'Активен') : (kz ? 'Бұғатталған' : 'Отключён')}</button>`}
                    </td>
                  </tr>
                `;
              }).join('')}
            </tbody>
          </table>
        </div>
      </div>
    </div>
  `;
}

document.addEventListener('submit', (e) => {
  if (e.target && e.target.id === 'admin-add-user') {
    e.preventDefault();
    const login = document.getElementById('nu-login').value.trim();
    if (store.users.some(x => x.username.toLowerCase() === login.toLowerCase())) {
      showToast(state.lang === 'kz' ? 'Бұл логин бос емес!' : 'Этот логин уже занят!', 'error'); return;
    }
    store.users.push({
      id: 'u_' + Date.now(), username: login, password: document.getElementById('nu-pass').value,
      fullName: document.getElementById('nu-name').value.trim(), subject: document.getElementById('nu-subj').value.trim(),
      role: 'teacher', active: true, createdAt: new Date().toISOString().slice(0, 10)
    });
    saveStore(); showToast(t('saveSuccess')); renderMain();
  }
});

function toggleUserActive(uid) {
  const u = store.users.find(x => x.id === uid);
  if (u) { u.active = !u.active; saveStore(); renderMain(); }
}

function exportBackup() {
  const blob = new Blob([JSON.stringify(store, null, 2)], { type: 'application/json' });
  const a = document.createElement('a'); a.href = URL.createObjectURL(blob); a.download = `ustazhub130_backup_${new Date().toISOString().slice(0, 10)}.json`; a.click();
}
function importBackup(e) {
  const f = e.target.files[0]; if (!f) return;
  const r = new FileReader();
  r.onload = () => { try { const data = JSON.parse(r.result); if (data.users) { store = data; saveStore(); showToast(t('saveSuccess')); renderMain(); } } catch (err) { showToast('Invalid JSON', 'error'); } };
  r.readAsText(f);
}

window.onload = () => {
  setLang(state.lang);
  if (state.currentUser) enterApp();
  if (window.lucide) lucide.createIcons();
};
</script>
</body>
</html>
