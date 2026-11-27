<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>صوت السنديانه</title>
  <style>
    :root {
      --green: #176b55;
      --green-dark: #10513f;
      --mint: #eaf5ef;
      --paper: #fff;
      --ink: #21352e;
      --muted: #687a72;
      --line: #dce8e1;
      --gold: #edbd63;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: system-ui, "Noto Sans Arabic", sans-serif;
      color: var(--ink);
      background:
        radial-gradient(circle at 90% 0%, #dcefe4 0, transparent 32rem),
        #f6f8f5;
    }

    button, input, textarea, select { font: inherit; }

    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
      padding: 1rem clamp(1rem, 5vw, 4rem);
    }

    .brand { display: flex; align-items: center; gap: .75rem; }
    .logo {
      display: grid;
      place-items: center;
      width: 45px;
      height: 45px;
      border-radius: 15px;
      background: var(--green);
      color: white;
      font-size: 1.35rem;
    }
    .brand strong { display: block; }
    .brand small { color: var(--muted); }

    .admin-link {
      border: 1px solid var(--line);
      background: white;
      color: var(--green-dark);
      padding: .65rem 1rem;
      border-radius: 12px;
      cursor: pointer;
    }

    main {
      width: min(980px, calc(100% - 2rem));
      margin: 2rem auto 4rem;
    }

    .hero {
      padding: clamp(1.5rem, 5vw, 3.5rem);
      border-radius: 28px;
      color: white;
      background: linear-gradient(125deg, #176b55, #2d8a69);
      box-shadow: 0 18px 45px #176b5526;
      position: relative;
      overflow: hidden;
    }

    .hero::after {
      content: "✿";
      position: absolute;
      left: 5%;
      bottom: -3.5rem;
      font-size: 12rem;
      color: #ffffff12;
      transform: rotate(-18deg);
    }

    .tag {
      display: inline-block;
      padding: .35rem .75rem;
      border: 1px solid #ffffff55;
      border-radius: 99px;
      font-size: .85rem;
    }

    h1 { margin: 1rem 0 .6rem; font-size: clamp(2rem, 5vw, 3.2rem); }
    .hero p { max-width: 600px; line-height: 1.9; color: #eff9f3; }

    .notice {
      margin-top: 1.25rem;
      padding: .8rem 1rem;
      border-radius: 14px;
      background: #ffffff18;
      font-size: .92rem;
    }

    .section-title { margin: 2.5rem 0 1rem; }
    .section-title p { color: var(--muted); margin: .4rem 0; }

    .cards {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 1rem;
    }

    .card {
      text-align: right;
      min-height: 150px;
      padding: 1.25rem;
      border: 1px solid var(--line);
      border-radius: 20px;
      background: var(--paper);
      cursor: pointer;
      transition: transform .2s ease, box-shadow .2s ease, border-color .2s ease;
    }

    .card:hover {
      transform: translateY(-4px);
      border-color: #a9cdb9;
      box-shadow: 0 12px 28px #173d2c12;
    }

    .card:active { transform: scale(.985); }
    .card-icon { font-size: 1.7rem; }
    .card h3 { margin: .6rem 0 .35rem; }
    .card p { margin: 0; color: var(--muted); line-height: 1.6; }

    .panel {
      display: none;
      margin-top: 1.25rem;
      padding: clamp(1.1rem, 4vw, 2rem);
      border: 1px solid var(--line);
      border-radius: 22px;
      background: white;
      animation: appear .25s ease-out;
    }

    .panel.visible { display: block; }

    @keyframes appear {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .field { margin: 1rem 0; }
    label { display: block; margin-bottom: .4rem; font-weight: 650; }
    input, textarea, select {
      width: 100%;
      padding: .8rem .9rem;
      border: 1px solid var(--line);
      border-radius: 12px;
      background: #fcfdfc;
      color: var(--ink);
    }
    textarea { min-height: 130px; resize: vertical; }
    input:focus, textarea:focus, select:focus {
      outline: 3px solid #176b5522;
      border-color: var(--green);
    }

    .hint { color: var(--muted); font-size: .9rem; line-height: 1.7; }
    .actions { display: flex; flex-wrap: wrap; gap: .7rem; margin-top: 1.2rem; }
    .primary, .secondary {
      border: 0;
      border-radius: 12px;
      padding: .8rem 1.15rem;
      cursor: pointer;
      transition: transform .15s ease, background .15s ease;
    }
    .primary { background: var(--green); color: white; }
    .primary:hover { background: var(--green-dark); }
    .secondary { background: var(--mint); color: var(--green-dark); }
    button:active { transform: scale(.97); }

    .success {
      display: none;
      margin-top: 1rem;
      padding: 1rem;
      border-radius: 14px;
      background: var(--mint);
      color: var(--green-dark);
      line-height: 1.7;
    }
    .success.visible { display: block; }

    footer {
      padding: 1.5rem;
      text-align: center;
      color: var(--muted);
      font-size: .9rem;
    }

    @media (max-width: 650px) {
      header { padding-inline: 1rem; }
      main { margin-top: 1rem; }
      .cards { grid-template-columns: 1fr; }
      .card { min-height: 125px; }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        scroll-behavior: auto !important;
        animation-duration: .01ms !important;
        transition-duration: .01ms !important;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <div class="logo" aria-hidden="true">س</div>
      <div>
        <strong>صوت السنديانه</strong>
        <small>مساحة طلابية للأفكار والطلبات</small>
      </div>
    </div>
    <button class="admin-link" type="button" onclick="showAdminNotice()">
      لوحة الإدارة
    </button>
  </header>

  <main>
    <section class="hero">
      <span class="tag">مجلس الطلاب</span>
      <h1>صوتك يصنع فرقًا</h1>
      <p>
        شارك فكرة، اطرح مشكلة، أو اطلب موعدًا مع المسؤول المناسب.
        نهدف إلى إيصال صوت الطلاب بطريقة واضحة ومحترمة.
      </p>
      <div class="notice">
        لا تكتب معلومات طبية أو تفاصيل شديدة الخصوصية في هذا النموذج التجريبي.
        إذا كنت تحتاج مساعدة عاجلة، تواصل مباشرة مع شخص بالغ موثوق في المدرسة.
      </div>
    </section>

    <section class="section-title">
      <h2>كيف نقدر نساعدك؟</h2>
      <p>اختر نوع الطلب للبدء.</p>
    </section>

    <section class="cards" aria-label="أنواع الطلبات">
      <button class="card" type="button" onclick="openForm('اقتراح عام')">
        <span class="card-icon" aria-hidden="true">💡</span>
        <h3>اقتراح أو فكرة</h3>
        <p>فكرة لنشاط، خدمة، أو تحسين في المدرسة.</p>
      </button>

      <button class="card" type="button" onclick="openForm('مشكلة أو ملاحظة')">
        <span class="card-icon" aria-hidden="true">📝</span>
        <h3>مشكلة أو ملاحظة</h3>
        <p>شارك ملاحظة تحتاج إلى متابعة من المدرسة.</p>
      </button>

      <button class="card" type="button" onclick="openForm('موعد مع الأخصائية الاجتماعية')">
        <span class="card-icon" aria-hidden="true">🌿</span>
        <h3>موعد مع الأخصائية الاجتماعية</h3>
        <p>اطلب أن يتواصل معك الشخص المسؤول عن المواعيد.</p>
      </button>

      <button class="card" type="button" onclick="openForm('موعد مع المدير')">
        <span class="card-icon" aria-hidden="true">📅</span>
        <h3>موعد مع المدير</h3>
        <p>أرسل طلبًا لمتابعة موعد مع إدارة المدرسة.</p>
      </button>
    </section>

    <section id="formPanel" class="panel" aria-live="polite">
      <h2 id="formTitle">إرسال طلب</h2>
      <p class="hint">
        هذه معاينة للواجهة فقط. زر الإرسال لن يرسل البيانات أو يحفظها.
      </p>

      <form id="requestForm">
        <input id="requestType" type="hidden">

        <div class="field">
          <label for="studentName">الاسم (اختياري للاقتراحات العامة)</label>
          <input id="studentName" name="studentName" autocomplete="name"
                 placeholder="اكتب اسمك إذا رغبت">
        </div>

        <div class="field">
          <label for="contact">كيف يمكن التواصل معك؟</label>
          <input id="contact" name="contact" placeholder="مثال: البريد المدرسي">
          <div class="hint">للمواعيد، أضف وسيلة تواصل مدرسية مناسبة.</div>
        </div>

        <div class="field">
          <label for="details">تفاصيل الطلب</label>
          <textarea id="details" name="details" required
                    placeholder="اكتب طلبك باختصار وبوضوح"></textarea>
        </div>

        <div class="actions">
          <button class="primary" type="submit">معاينة الإرسال</button>
          <button class="secondary" type="button" onclick="closeForm()">إلغاء</button>
        </div>
      </form>

      <div id="successMessage" class="success" role="status">
        تمت معاينة الطلب. لم تُرسل أي معلومات؛ هذه النسخة لا تتصل بنظام المدرسة.
      </div>
    </section>
  </main>

  <footer>
    نموذج أولي للعرض — يلزم ربطه بنظام معتمد من المدرسة قبل استخدامه مع الطلاب.
  </footer>

  <script>
    const panel = document.getElementById("formPanel");
    const form = document.getElementById("requestForm");
    const success = document.getElementById("successMessage");

    function gentleTap() {
      // الاهتزاز اختياري، وقد لا تدعمه بعض الأجهزة.
      if ("vibrate" in navigator) navigator.vibrate(12);
    }

    function openForm(type) {
      gentleTap();
      document.getElementById("formTitle").textContent = type;
      document.getElementById("requestType").value = type;
      panel.classList.add("visible");
      success.classList.remove("visible");
      panel.scrollIntoView({ behavior: "smooth", block: "start" });
      setTimeout(() => document.getElementById("details").focus(), 250);
    }

    function closeForm() {
      panel.classList.remove("visible");
      success.classList.remove("visible");
      form.reset();
    }

    function showAdminNotice() {
      gentleTap();
      alert("لوحة الإدارة غير مفعّلة في هذا النموذج. يجب إعداد دخول آمن عبر المدرسة، وليس برمز قصير داخل الصفحة.");
    }

    form.addEventListener("submit", function(event) {
      event.preventDefault();
      gentleTap();
      success.classList.add("visible");
      success.scrollIntoView({ behavior: "smooth", block: "nearest" });
    });
  </script>
</body>
</html>
# -
صوت الطالب
