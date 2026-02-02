<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>توظيف – فرسان الخمائل</title>
<script src="https://www.gstatic.com/firebasejs/10.6.2/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.6.2/firebase-firestore.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.6.2/firebase-auth.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.6.2/firebase-storage.js"></script>
<style>
body { font-family: Arial, sans-serif; max-width: 600px; margin: auto; padding: 20px; }
input, button { padding: 8px; margin: 5px 0; width: 100%; }
button { cursor: pointer; }
img { max-width: 100%; margin-top: 10px; }
.app-card { border: 1px solid #ccc; padding: 10px; margin-top: 10px; }
.green { background-color: green; color: white; }
.red { background-color: red; color: white; }
</style>
</head>
<body>

<h2 style="text-align:center">توظيف – فرسان الخمائل</h2>

<div id="user-form">
  <input type="text" id="name" placeholder="الاسم">
  <input type="text" id="phone" placeholder="رقم الهاتف">
  <input type="file" id="idImage">
  <button id="submit">إرسال الطلب</button>
  <p id="uploadProgress"></p>
  <button id="adminLoginBtn">دخول الإدارة</button>
</div>

<div id="admin-login" style="display:none;">
  <input type="email" id="adminEmail" placeholder="البريد الإلكتروني" value="admin@fk.com">
  <input type="password" id="adminPassword" placeholder="كلمة المرور" value="Admin1234!">
  <button id="loginBtn">دخول</button>
  <button id="backUser">رجوع للمستخدم</button>
</div>

<div id="admin-panel" style="display:none;">
  <h3 style="text-align:center">لوحة الإدارة</h3>
  <div id="applications"></div>
  <button id="logoutBtn">تسجيل خروج</button>
</div>

<script>
  // ضع مفاتيح Firebase الخاصة بك هنا
  const firebaseConfig = {
    apiKey: "API_KEY_HERE",
    authDomain: "PROJECT_ID.firebaseapp.com",
    projectId: "PROJECT_ID",
    storageBucket: "PROJECT_ID.appspot.com",
    messagingSenderId: "SENDER_ID",
    appId: "APP_ID"
  };

  const app = firebase.initializeApp(firebaseConfig);
  const db = firebase.firestore();
  const auth = firebase.auth();
  const storage = firebase.storage();

  const nameInput = document.getElementById('name');
  const phoneInput = document.getElementById('phone');
  const idImageInput = document.getElementById('idImage');
  const submitBtn = document.getElementById('submit');
  const uploadProgress = document.getElementById('uploadProgress');

  const adminLoginBtn = document.getElementById('adminLoginBtn');
  const adminLoginDiv = document.getElementById('admin-login');
  const userForm = document.getElementById('user-form');

  const adminEmailInput = document.getElementById('adminEmail');
  const adminPasswordInput = document.getElementById('adminPassword');
  const loginBtn = document.getElementById('loginBtn');
  const backUserBtn = document.getElementById('backUser');

  const adminPanel = document.getElementById('admin-panel');
  const applicationsDiv = document.getElementById('applications');
  const logoutBtn = document.getElementById('logoutBtn');

  // رفع الطلب
  submitBtn.onclick = async () => {
    const name = nameInput.value.trim();
    const phone = phoneInput.value.trim();
    const file = idImageInput.files[0];
    if(!name || !phone || !file){ alert('جميع الحقول مطلوبة'); return; }
    if(!/^\+?\d{7,15}$/.test(phone)){ alert('رقم الهاتف غير صالح'); return; }

    const storageRef = storage.ref('ids/' + Date.now() + '_' + file.name);
    const uploadTask = storageRef.put(file);

    uploadTask.on('state_changed',
      snapshot => {
        const progress = (snapshot.bytesTransferred / snapshot.totalBytes) * 100;
        uploadProgress.textContent = 'تحميل الصورة: ' + Math.round(progress) + '%';
      },
      error => alert('فشل رفع الصورة'),
      async () => {
        const url = await uploadTask.snapshot.ref.getDownloadURL();
        await db.collection('job_applications').add({
          name, phone, idImage: url, status: 'قيد المراجعة', createdAt: firebase.firestore.FieldValue.serverTimestamp()
        });
        alert('تم إرسال الطلب');
        nameInput.value = ''; phoneInput.value = ''; idImageInput.value = ''; uploadProgress.textContent = '';
      }
    );
  };

  // الانتقال لدخول الإدارة
  adminLoginBtn.onclick = () => { userForm.style.display='none'; adminLoginDiv.style.display='block'; };
  backUserBtn.onclick = () => { userForm.style.display='block'; adminLoginDiv.style.display='none'; };

  // تسجيل دخول إداري
  loginBtn.onclick = async () => {
    const email = adminEmailInput.value;
    const pass = adminPasswordInput.value;
    try {
      await auth.signInWithEmailAndPassword(email, pass);
      adminLoginDiv.style.display='none'; adminPanel.style.display='block';
      loadApplications();
    } catch(err){ alert('البريد أو كلمة المرور غير صحيحة'); }
  };

  logoutBtn.onclick = () => { auth.signOut(); adminPanel.style.display='none'; userForm.style.display='block'; };

  // عرض الطلبات وقبولها
  function loadApplications(){
    db.collection('job_applications').orderBy('createdAt','desc').onSnapshot(snapshot => {
      applicationsDiv.innerHTML = '';
      snapshot.forEach(doc => {
        const data = doc.data();
        const card = document.createElement('div');
        card.className = 'app-card';
        card.innerHTML = `<p>الاسم: ${data.name}</p><p>الهاتف: ${data.phone}</p><p>الحالة: ${data.status}</p>${data.idImage ? `<img src="${data.idImage}">` : ''}`;
        const acceptBtn = document.createElement('button');
        acceptBtn.textContent='قبول';
        acceptBtn.className='green';
        acceptBtn.onclick = ()=>{ db.collection('job_applications').doc(doc.id).update({status:'مقبول',acceptedAt:firebase.firestore.FieldValue.serverTimestamp()}); };
        card.appendChild(acceptBtn);
        applicationsDiv.appendChild(card);
      });
    });
  }
</script>

</body>
</html>
