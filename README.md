<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hi Web Red Social</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif;}
body,html{height:100%;transition:background 0.3s,color 0.3s;}
body.light{background:#f5f5f5;color:#333;}
body.dark{background:#121212;color:#e0e0e0;}

/* SPLASH */
#splashLogo{display:flex;justify-content:center;align-items:center;height:100%;width:100%;position:fixed;top:0;left:0;background:linear-gradient(135deg,#6a11cb,#2575fc);color:white;font-size:60px;font-weight:bold;z-index:9999;}

/* LOGIN */
#loginScreen{display:none;flex-direction:column;justify-content:center;align-items:center;height:100%;background:linear-gradient(135deg,#6a11cb,#2575fc);color:white;text-align:center;}
#loginScreen input{padding:12px;margin:10px 0;border-radius:8px;border:none;width:250px;}
#loginScreen button{padding:12px 25px;border:none;border-radius:8px;background:white;color:#6a11cb;font-weight:bold;cursor:pointer;transition:0.3s;}
#loginScreen button:hover{background:#f0f0f0;}

/* MAIN APP */
#mainApp{display:none;height:100%;display:flex;}

/* SIDEBAR */
#sidebar{width:220px;padding:20px;display:flex;flex-direction:column;background:linear-gradient(to bottom, #6a11cb,#2575fc);color:white;}
#sidebar h2{text-align:center;margin-bottom:30px;cursor:pointer;}
#sidebar ul{list-style:none;}
#sidebar ul li{padding:12px 10px;border-radius:8px;cursor:pointer;margin-bottom:10px;transition:0.3s;}
#sidebar ul li:hover{background: rgba(255,255,255,0.2);}
#logoutBtn{margin-top:10px;padding:10px;border-radius:8px;border:none;cursor:pointer;background:#e74c3c;color:white;}

/* CONTENT */
#content{flex:1;padding:20px;overflow-y:auto;position:relative;display:flex;flex-direction:column;gap:20px;}

/* POST FORM */
#postForm{background:white;border-radius:15px;padding:15px;display:flex;flex-direction:column;gap:10px;box-shadow:0 2px 10px rgba(0,0,0,0.1);}
#postForm textarea{resize:none;padding:10px;border-radius:8px;border:1px solid #ccc;}
#postForm input[type="file"]{margin-bottom:5px;}
#postForm button{padding:8px 15px;border:none;border-radius:8px;background:#1da1f2;color:white;cursor:pointer;}
#postForm button:hover{background:#0d8ddb;}

/* POSTS */
.post { background:white;border-radius:12px;padding:10px;box-shadow:0 1px 5px rgba(0,0,0,0.1);width:100%;max-width:600px;margin:auto;display:flex;flex-direction:column;gap:8px;}
.post .header { display:flex; align-items:center; gap:10px; }
.post .header .avatar { width:40px; height:40px; border-radius:50%; background-size:cover; background-position:center; }
.post .header .user { font-weight:bold; font-size:14px; }
.post .caption { font-size:14px; }
.post .actions { display:flex; justify-content:space-around; padding-top:5px; border-top:1px solid #eee; }
.post .actions button { background:none; border:none; cursor:pointer; font-weight:bold; padding:5px 8px; border-radius:5px; transition:0.2s; }
.post .actions button:hover { background:rgba(29,161,242,0.1); }
.post .actions .likeBtn.liked { color:red; }

/* PROFILE */
#profilePage { display:none; flex-direction:column; align-items:center; background:white; border-radius:12px; padding:20px; width:100%; max-width:600px; margin:auto; }
#profilePage .avatar { width:120px; height:120px; border-radius:50%; border:4px solid white; background-size:cover; background-position:center; font-weight:bold; font-size:36px; color:#6a11cb; display:flex; justify-content:center; align-items:center; }
#profilePage .profileInfo { text-align:center; margin-top:10px; }
#profilePage h2 { font-size:24px; font-weight:bold; margin:5px 0; }
#profilePage .bio { font-size:14px; color:#555; margin-bottom:10px; }
#profilePage .stats { display:flex; justify-content:center; gap:20px; margin-bottom:15px; }
#profilePage .stats div span { font-weight:bold; }
#editProfileBtn,#profileSettingsBtn,#followBtn { margin:5px 5px; padding:8px 20px; border-radius:20px; border:none; cursor:pointer; transition:0.3s; }
#followBtn { background:#1da1f2; color:white; }
#editProfileBtn,#profileSettingsBtn { background:#657786; color:white; }
#followBtn:hover { background:#0d8ddb; }
#editProfileBtn:hover,#profileSettingsBtn:hover { background:#4a5663; }

/* EDIT PROFILE FORM */
#editProfileForm{display:none;flex-direction:column;gap:5px;margin-top:10px;}
#editProfileForm input{padding:8px;border-radius:8px;border:1px solid #ccc;}
#editProfileForm button{padding:8px;background:#1da1f2;color:white;border:none;border-radius:8px;cursor:pointer;}
</style>
</head>
<body class="light">

<div id="splashLogo">Hi Web</div>

<div id="loginScreen">
  <h1>Bienvenido a Hi Web</h1>
  <input type="text" id="username" placeholder="Usuario">
  <button onclick="login()">Iniciar Sesión</button>
</div>

<div id="mainApp">
  <!-- SIDEBAR -->
  <div id="sidebar">
    <h2>Hi Web</h2>
    <ul>
      <li id="homeBtnMenu">Inicio</li>
      <li id="profileBtn">Perfil</li>
      <li id="chatBtn">Chat</li>
      <li id="notificationsBtn">Notificaciones</li>
      <li id="settingsBtn">Configuración</li>
    </ul>
    <button id="logoutBtn" onclick="logout()">Cerrar Sesión</button>
  </div>

  <!-- CONTENT -->
  <div id="content">
    <!-- INICIO -->
    <div id="homeSection">
      <div id="postForm">
        <textarea id="postText" rows="2" placeholder="¿Qué estás pensando?"></textarea>
        <input type="file" id="postMedia" accept="image/*,video/*,image/gif">
        <button onclick="createPost()">Publicar</button>
      </div>
      <div id="homeFeed"></div>
    </div>

    <!-- PERFIL -->
    <div id="profilePage">
      <div class="avatar" id="profileAvatar">HW</div>
      <div class="profileInfo">
        <h2 id="profileName">Usuario</h2>
        <div class="bio" id="profileBio">Esta es la biografía del usuario.</div>
        <div class="stats">
          <div>Posts: <span id="postsCount">0</span></div>
        </div>
        <button id="editProfileBtn">Editar Perfil</button>
        <button id="followBtn">Seguir</button>
        <div id="editProfileForm">
          <input type="text" id="editUsername" placeholder="Nuevo Nombre de Usuario">
          <input type="text" id="editBio" placeholder="Nueva Biografía">
          <input type="file" id="editAvatar" accept="image/*">
          <button onclick="saveProfile()">Guardar Cambios</button>
        </div>
        <div id="profilePosts"></div>
      </div>
    </div>
  </div>
</div>

<script>
// SPLASH Y LOGIN
window.onload=function(){
  setTimeout(()=>{
    document.getElementById('splashLogo').style.display='none';
    if(localStorage.getItem('hiweb_loggedIn')==='true') showMain();
    else document.getElementById('loginScreen').style.display='flex';
  },500);
};

function login(){
  const user=document.getElementById('username').value;
  if(!user) return alert("Ingresa usuario");
  localStorage.setItem('hiweb_loggedIn','true');
  localStorage.setItem('hiweb_user',user);
  showMain();
}

function logout(){ localStorage.removeItem('hiweb_loggedIn'); location.reload(); }

function showMain(){ 
  document.getElementById('loginScreen').style.display='none'; 
  document.getElementById('mainApp').style.display='flex'; 
  loadPosts(); 
  loadProfile();
}

// NAV
document.getElementById('homeBtnMenu').onclick = () => {
    document.getElementById('homeSection').style.display = 'block';
    document.getElementById('profilePage').style.display = 'none';
};

document.getElementById('profileBtn').onclick = () => {
    document.getElementById('homeSection').style.display = 'none';
    document.getElementById('profilePage').style.display = 'flex';
};

document.getElementById('chatBtn').onclick = () => { alert('Sección de Chat (a implementar)'); };
document.getElementById('notificationsBtn').onclick = () => { alert('Sección de Notificaciones (a implementar)'); };
document.getElementById('settingsBtn').onclick = () => { alert('Sección de Configuración (a implementar)'); };

// CREAR PUBLICACIÓN
function createPost(){
  const text=document.getElementById('postText').value;
  const mediaInput=document.getElementById('postMedia');
  if(!text && !mediaInput.files[0]) return alert('Escribe algo o sube un archivo.');

  const posts=JSON.parse(localStorage.getItem('hiweb_posts')||'[]');
  const profileData=JSON.parse(localStorage.getItem('hiweb_profile')||'{}');
  const avatar=profileData.avatar||null;
  const post={user:localStorage.getItem('hiweb_user'),text:text,avatar:avatar,comments:[],liked:false};

  if(mediaInput.files[0]){
    const reader=new FileReader();
    reader.onload=function(e){
      post.media=e.target.result;
      post.mediaType=mediaInput.files[0].type.includes('image')?'image':'video';
      posts.unshift(post);
      localStorage.setItem('hiweb_posts',JSON.stringify(posts));
      loadPosts();
      document.getElementById('postText').value='';
      mediaInput.value='';
    }
    reader.readAsDataURL(mediaInput.files[0]);
  } else{
    posts.unshift(post);
    localStorage.setItem('hiweb_posts',JSON.stringify(posts));
    loadPosts();
    document.getElementById('postText').value='';
  }
}

// RENDER POSTS
function loadPosts(){ 
  renderPosts(JSON.parse(localStorage.getItem('hiweb_posts')||'[]'),'homeFeed'); 
  renderPosts(JSON.parse(localStorage.getItem('hiweb_posts')||'[]'),'profilePosts'); 
}

function renderPosts(posts,containerId){
  const container=document.getElementById(containerId);
  container.innerHTML='';
  posts.forEach((p,i)=>{
    const div=document.createElement('div'); div.className='post';
    const header=document.createElement('div'); header.className='header';
    const avatar=document.createElement('div'); avatar.className='avatar';
    avatar.style.backgroundImage=p.avatar?`url(${p.avatar})`:`url(https://i.pravatar.cc/150?u=${p.user})`;
    const userDiv=document.createElement('div'); userDiv.className='user'; userDiv.textContent=p.user;
    header.appendChild(avatar); header.appendChild(userDiv); div.appendChild(header);

    if(p.media){
      if(p.mediaType==='image'||p.mediaType==='gif'){ const img=document.createElement('img'); img.src=p.media; img.style.borderRadius='8px'; div.appendChild(img); }
      else{ const vid=document.createElement('video'); vid.src=p.media; vid.controls=true; vid.style.borderRadius='8px'; div.appendChild(vid); }
    }

    const cap=document.createElement('div'); cap.className='caption'; cap.textContent=p.text; div.appendChild(cap);

    const actions=document.createElement('div'); actions.className='actions';
    const likeBtn=document.createElement('button'); likeBtn.textContent='Me gusta'; likeBtn.className='likeBtn';
    if(p.liked) likeBtn.classList.add('liked');
    likeBtn.onclick=function(){ p.liked=!p.liked; if(p.liked) likeBtn.classList.add('liked'); else likeBtn.classList.remove('liked'); localStorage.setItem('hiweb_posts',JSON.stringify(posts)); loadPosts(); };

    const commentBtn=document.createElement('button'); commentBtn.textContent='Comentar';
    commentBtn.onclick=function(){ const com=prompt('Escribe tu comentario:'); if(com){ p.comments.push(com); localStorage.setItem('hiweb_posts',JSON.stringify(posts)); loadPosts(); } };

    const repBtn=document.createElement('button'); repBtn.textContent='Republicar';
    repBtn.onclick=function(){ const postsData=JSON.parse(localStorage.getItem('hiweb_posts')||'[]'); postsData.unshift({...p,user:localStorage.getItem('hiweb_user')}); localStorage.setItem('hiweb_posts',JSON.stringify(postsData)); loadPosts(); };

    actions.appendChild(likeBtn); actions.appendChild(commentBtn); actions.appendChild(repBtn);

    if(p.user===localStorage.getItem('hiweb_user')){
      const delBtn=document.createElement('button'); delBtn.textContent='Eliminar'; delBtn.onclick=()=>{ posts.splice(i,1); localStorage.setItem('hiweb_posts',JSON.stringify(posts)); loadPosts(); };
      actions.appendChild(delBtn);
    }

    div.appendChild(actions);
    container.appendChild(div);
  });
}

// PROFILE
function loadProfile(){
  const currentUser = localStorage.getItem('hiweb_user');
  let data = JSON.parse(localStorage.getItem('hiweb_profile') || '{}');

  document.getElementById('profileName').textContent = currentUser;
  document.getElementById('profileBio').textContent = data.bio || "Esta es la biografía del usuario.";

  const avatarDiv = document.getElementById('profileAvatar');
  if(data.avatar){ avatarDiv.style.backgroundImage = `url(${data.avatar})`; avatarDiv.textContent=''; }
  else { avatarDiv.style.backgroundImage=''; avatarDiv.textContent=currentUser.split(' ').map(n=>n[0]).join('').toUpperCase(); }

  const allPosts = JSON.parse(localStorage.getItem('hiweb_posts')||'[]');
  document.getElementById('postsCount').textContent = allPosts.filter(p=>p.user===currentUser).length;

  document.getElementById('followBtn').style.display='none';
}

// EDIT PROFILE
document.getElementById('editProfileBtn').onclick=()=>{ const form=document.getElementById('editProfileForm'); form.style.display=form.style.display==='flex'?'none':'flex'; }
function saveProfile(){
  const newName=document.getElementById('editUsername').value;
  const newBio=document.getElementById('editBio').value;
  const avatarInput=document.getElementById('editAvatar');
  let profile=JSON.parse(localStorage.getItem('hiweb_profile')||'{}');
  if(newName) localStorage.setItem('hiweb_user',newName);
  if(newBio) profile.bio=newBio;
  if(avatarInput.files[0]){
    const reader=new FileReader();
    reader.onload=function(e){ profile.avatar=e.target.result; localStorage.setItem('hiweb_profile',JSON.stringify(profile)); loadProfile(); }
    reader.readAsDataURL(avatarInput.files[0]);
  } else { localStorage.setItem('hiweb_profile',JSON.stringify(profile)); loadProfile(); }
}
</script>
</body>
</html>
