
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Eclipse Zone - Admin</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090711;color:white;font-family:Arial,sans-serif;padding:25px}
.container{max-width:650px;margin:35px auto}
h1{color:#c58aff;text-align:center}
.card{background:#171323;border:1px solid #38264c;border-radius:16px;padding:22px;margin:18px 0}
input,textarea,select,button{width:100%;padding:13px;margin:8px 0;border-radius:9px;border:1px solid #49365e;background:#211a30;color:white}
button{background:#9b55e8;border:0;font-weight:bold;cursor:pointer}
button:hover{background:#b77aff}
.hidden{display:none}
.note{color:#c9b7dd;font-size:13px}
#status{padding:10px;line-height:1.7}
</style>
</head>
<body>
<div class="container">
<h1>☾ ECLIPSE ZONE</h1>
<p style="text-align:center;color:#c58aff">لوحة تحكم المدير</p>

<div class="card" id="login">
<h2>تسجيل دخول المدير</h2>
<input id="email" type="email" placeholder="البريد الإلكتروني">
<input id="password" type="password" placeholder="كلمة المرور">
<button onclick="login()">دخول</button>
<p class="note">هذه الصفحة مخصصة للمدير فقط.</p>
</div>

<div class="card hidden" id="dashboard">
<h2>إضافة مود جديد</h2>
<input id="title" placeholder="اسم المود">
<textarea id="description" placeholder="وصف المود"></textarea>

<select id="category">
<option value="Add-ons">Add-ons</option>
<option value="Resource Packs">Resource Packs</option>
<option value="Worlds">Worlds</option>
</select>

<label>ملف المود (.mcaddon أو .mcpack)</label>
<input id="modfile" type="file" accept=".mcaddon,.mcpack,.zip">

<label>رابط صورة المود (اختياري)</label>
<input id="image" type="url" placeholder="رابط الصورة">

<label>حالة المود</label>
<select id="published">
<option value="false">مسودة - غير منشور</option>
<option value="true">منشور</option>
</select>

<button onclick="addMod()">رفع وإضافة المود</button>
<button onclick="logout()" style="background:#543d62">تسجيل الخروج</button>
</div>

<div class="card">
<p id="status">بانتظار الاتصال...</p>
</div>
</div>

<script>
const SUPABASE_URL = "ضع_رابط_مشروعك_هنا";
const SUPABASE_KEY = "ضع_Publishable_Key_هنا";

const db = window.supabase.createClient(
  SUPABASE_URL,
  SUPABASE_KEY
);

const statusBox = document.getElementById("status");

function status(message) {
  statusBox.textContent = message;
}

function showDashboard(user) {
  document.getElementById("login").classList.add("hidden");
  document.getElementById("dashboard").classList.remove("hidden");
}

function showLogin() {
  document.getElementById("login").classList.remove("hidden");
  document.getElementById("dashboard").classList.add("hidden");
}

async function login() {
  const email = document.getElementById("email").value.trim();
  const password = document.getElementById("password").value;

  if (!email || !password) {
    status("اكتب البريد الإلكتروني وكلمة المرور.");
    return;
  }

  status("جارٍ تسجيل الدخول...");

  const {data, error} = await db.auth.signInWithPassword({
    email,
    password
  });

  if (error) {
    status("تعذر تسجيل الدخول: " + error.message);
    return;
  }

  showDashboard(data.user);
  status("تم تسجيل الدخول. أهلاً بك في لوحة المدير!");
}

async function logout() {
  await db.auth.signOut();
  showLogin();
  status("تم تسجيل الخروج.");
}

async function addMod() {
  const title = document.getElementById("title").value.trim();
  const description = document.getElementById("description").value.trim();
  const category = document.getElementById("category").value;
  const file = document.getElementById("modfile").files[0];
  const image = document.getElementById("image").value.trim();
  const published = document.getElementById("published").value === "true";

  if (!title || !file) {
    status("يرجى كتابة اسم المود واختيار ملف.");
    return;
  }

  const allowed = [".mcaddon", ".mcpack", ".zip"];
  const extension = file.name.toLowerCase().slice(file.name.lastIndexOf("."));

  if (!allowed.includes(extension)) {
    status("نوع الملف غير مدعوم.");
    return;
  }

  const {data: sessionData} = await db.auth.getSession();

  if (!sessionData.session) {
    showLogin();
    status("يرجى تسجيل الدخول أولاً.");
    return;
  }

  status("جارٍ رفع الملف...");

  const safeName = file.name.replace(/[^a-zA-Z0-9._-]/g, "_");
  const path = crypto.randomUUID() + "-" + safeName;

  const {error: uploadError} = await db.storage
    .from("mod-files")
    .upload(path, file, {upsert:false});

  if (uploadError) {
    status("فشل رفع الملف: " + uploadError.message);
    return;
  }

  const {data: urlData} = db.storage
    .from("mod-files")
    .getPublicUrl(path);

  status("تم رفع الملف. جارٍ حفظ بيانات المود...");

  const {error: insertError} = await db
    .from("mods")
    .insert({
      title,
      description,
      category,
      file_url: urlData.publicUrl,
      image_url: image || null,
      published
    });

  if (insertError) {
    status("رُفع الملف لكن تعذر حفظ بيانات المود: " + insertError.message);
    return;
  }

  status("تمت إضافة المود بنجاح! 🎉");

  document.getElementById("title").value = "";
  document.getElementById("description").value = "";
  document.getElementById("modfile").value = "";
  document.getElementById("image").value = "";
}

db.auth.getSession().then(({data}) => {
  if (data.session) {
    showDashboard(data.session.user);
    status("أنت مسجل الدخول.");
  } else {
    showLogin();
    status("يرجى تسجيل الدخول.");
  }
});
</script>
</body>
</html>
