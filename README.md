<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GameStore Point</title>
<style>
  body { font-family: sans-serif; margin:0; background:#f5f5f5; }
  header { background:#4e73df; color:#fff; padding:15px; display:flex; justify-content:space-between; align-items:center; }
  header h1 { margin:0; font-size:22px; }
  header nav a { color:#fff; text-decoration:none; margin-left:15px; font-weight:bold; }
  header nav a:hover { text-decoration:underline; }
  .container { max-width:900px; margin:20px auto; padding:0 15px; }
  .card { background:#fff; border-radius:10px; box-shadow:0 2px 5px rgba(0,0,0,0.1); padding:20px; margin-bottom:20px; }
  .product-grid { display:grid; grid-template-columns:repeat(auto-fit, minmax(150px, 1fr)); gap:15px; }
  .product { background:#fff; border-radius:10px; padding:10px; box-shadow:0 2px 5px rgba(0,0,0,0.1); text-align:center; }
  .product img { width:100%; border-radius:8px; }
  button { padding:10px 15px; border:none; border-radius:8px; background:#4e73df; color:#fff; cursor:pointer; }
  button:hover { background:#3b5ac9; }
  input { width:100%; padding:10px; margin-bottom:10px; border-radius:6px; border:1px solid #ccc; }
  .btn { width:100%; padding:10px; border-radius:6px; border:none; background:#4e73df; color:#fff; cursor:pointer; font-weight:bold; margin-bottom:10px; }
  .btn:hover { background:#3b5ac9; }
  ul { list-style:none; margin-top:10px; padding-left:0; }
  ul li { background:#e3f2fd; margin-bottom:5px; padding:8px; border-radius:6px; }
</style>
</head>
<body>

<header>
  <h1>GameStore Point</h1>
  <nav>
    <a onclick="showHome()">หน้าหลัก</a>
    <a onclick="showProfile()">โปรไฟล์</a>
    <a onclick="logout()">ออกจากระบบ</a>
  </nav>
</header>

<div class="container" id="main"></div>

<script>
  // ตัวอย่างเกม
  const games = [
    {id:1,name:"รหัสเกม A",price:100},
    {id:2,name:"รหัสเกม B",price:200},
    {id:3,name:"รหัสเกม C",price:300},
    {id:4,name:"รหัสเกม D",price:150},
    {id:5,name:"รหัสเกม E",price:250}
  ];

  let currentUser = JSON.parse(localStorage.getItem('currentUser')) || null;

  function getUsers(){ return JSON.parse(localStorage.getItem('users'))||[]; }
  function saveUsers(users){ localStorage.setItem('users',JSON.stringify(users)); }
  function updateCurrentUser(){ 
    const users = getUsers().map(u=>u.name===currentUser.name?currentUser:u);
    saveUsers(users);
    localStorage.setItem('currentUser',JSON.stringify(currentUser));
  }

  function showLogin(){
    document.getElementById('main').innerHTML = `
      <h2>เข้าสู่ระบบ / สมัครสมาชิก</h2>
      <input type="text" id="username" placeholder="ชื่อผู้ใช้">
      <input type="password" id="password" placeholder="รหัสผ่าน">
      <button class="btn" onclick="login()">เข้าสู่ระบบ</button>
      <button class="btn" onclick="register()">สมัครสมาชิก</button>
    `;
  }

  function login(){
    const username=document.getElementById('username').value.trim();
    const password=document.getElementById('password').value.trim();
    const users=getUsers();
    const user=users.find(u=>u.name===username && u.pass===password);
    if(user){ currentUser=user; localStorage.setItem('currentUser',JSON.stringify(currentUser)); alert("เข้าสู่ระบบสำเร็จ!"); showHome();}
    else alert("ชื่อผู้ใช้หรือรหัสผ่านไม่ถูกต้อง!");
  }

  function register(){
    const username=document.getElementById('username').value.trim();
    const password=document.getElementById('password').value.trim();
    if(!username||!password){ alert("กรอกให้ครบ!"); return; }
    const users=getUsers();
    if(users.find(u=>u.name===username)){ alert("มีผู้ใช้นี้แล้ว!"); return; }
    const newUser={name:username,pass:password,points:0,purchased:[]};
    users.push(newUser);
    saveUsers(users);
    alert("สมัครสำเร็จ! พอยต์เริ่มต้น 0");
    showLogin();
  }

  function logout(){ localStorage.removeItem('currentUser'); currentUser=null; showLogin(); }

  function showHome(){
    if(!currentUser){ showLogin(); return; }
    let html=`<h2>รหัสเกมทั้งหมด</h2>
      <p>สวัสดี, ${currentUser.name} | พอยต์: ${currentUser.points}</p>`;
    html+=games.map(game=>{
      const owned=currentUser.purchased.includes(game.id);
      return `<div class="card">
        <h3>${game.name}</h3>
        <p>ราคา: ${game.price} พอยต์</p>
        <button onclick="buyGame(${game.id})" ${owned?'disabled':''}>${owned?'ซื้อแล้ว':'ซื้อ'}</button>
      </div>`;
    }).join('');
    html+=`<div class="card">
      <h3>เติมพอยต์</h3>
      <input type="number" id="money" placeholder="จำนวนเงิน (บาท)">
      <button onclick="addMoney()">เติมเงิน</button>
      <p>อัตรา: 1 บาท = 1 พอยต์</p>
    </div>`;
    document.getElementById('main').innerHTML=html;
  }

  function showProfile(){
    if(!currentUser){ showLogin(); return; }
    let html=`<h2>โปรไฟล์ของคุณ</h2>
      <p>ชื่อ: ${currentUser.name}</p>
      <p>พอยต์: ${currentUser.points}</p>
      <h3>รหัสเกมที่ซื้อแล้ว:</h3>
      <ul>${currentUser.purchased.map(id=>`<li>${games.find(g=>g.id===id).name}</li>`).join('')}</ul>`;
    document.getElementById('main').innerHTML=html;
  }

  function buyGame(id){
    const game=games.find(g=>g.id===id);
    if(currentUser.points>=game.price){
      currentUser.points-=game.price;
      currentUser.purchased.push(id);
      updateCurrentUser();
      alert("ซื้อสำเร็จ!");
      showHome();
    } else alert("พอยต์ไม่เพียงพอ!");
  }

  function addMoney(){
    const money=parseInt(document.getElementById('money').value);
    if(isNaN(money)||money<=0){ alert("กรอกจำนวนเงินถูกต้อง!"); return; }
    currentUser.points+=money; // 1 บาท = 1 พอยต์
    updateCurrentUser();
    alert(`เติมเงินสำเร็จ! ได้ ${money} พอยต์`);
    showHome();
  }

  if(currentUser){ showHome(); } else { showLogin(); }
</script>

</body>
</html># Ez-shop
เว็บขายรหัสเกม
