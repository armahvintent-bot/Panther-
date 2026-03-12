<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Vintent — Full TikTok App</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-black text-white font-sans overflow-hidden"><!-- ================= TOP BAR ================= --><header class="fixed top-0 left-0 right-0 flex justify-between items-center px-6 py-4 bg-black/70 backdrop-blur-md z-50">
  <h1 class="text-xl font-bold">Vintent</h1>
  <div class="space-x-4">
    <button onclick="openUpload()" class="px-4 py-1 border rounded-full">Upload</button>
    <button onclick="openLogin()" id="loginBtn" class="px-4 py-1 bg-white text-black rounded-full font-semibold">Login</button>
  </div>
</header><!-- ================= VIDEO FEED ================= --><main class="h-screen flex justify-center items-center">
  <div id="feed" class="relative w-full max-w-md h-full snap-y snap-mandatory overflow-y-scroll"></div>
</main><!-- ================= BOTTOM NAV ================= --><nav class="fixed bottom-0 left-0 right-0 bg-black border-t border-gray-800 flex justify-around py-3 text-sm">
  <button>🏠<br>Home</button>
  <button>🔍<br>Discover</button>
  <button onclick="openUpload()" class="text-xl">➕</button>
  <button>📩<br>Inbox</button>
  <button>👤<br>Profile</button>
</nav><!-- ================= LOGIN ================= --><div id="loginModal" class="hidden fixed inset-0 bg-black/80 flex items-center justify-center z-50">
  <div class="bg-gray-900 p-6 rounded-2xl w-80">
    <h2 class="text-xl font-bold mb-4">Login / Register</h2>
    <input id="username" type="text" placeholder="Username" class="w-full p-2 mb-3 text-black rounded">
    <button onclick="login()" class="w-full bg-white text-black py-2 rounded font-semibold">Continue</button>
    <button onclick="closeLogin()" class="mt-3 text-gray-400 w-full">Close</button>
  </div>
</div><!-- ================= UPLOAD ================= --><div id="uploadModal" class="hidden fixed inset-0 bg-black/80 flex items-center justify-center z-50">
  <div class="bg-gray-900 p-6 rounded-2xl w-80 text-center">
    <h2 class="text-xl font-bold mb-4">Upload Video</h2>
    <input id="videoUrl" type="text" placeholder="Paste video URL" class="text-black p-2 rounded w-full mb-4">
    <button onclick="uploadVideo()" class="w-full bg-white text-black py-2 rounded font-semibold">Upload</button>
    <button onclick="closeUpload()" class="mt-3 text-gray-400 w-full">Close</button>
  </div>
</div><!-- ================= COMMENTS ================= --><div id="commentPanel" class="hidden fixed bottom-0 left-0 right-0 bg-gray-900 p-4 rounded-t-2xl h-1/2 z-50">
  <h3 class="font-bold mb-3">Comments</h3>
  <div id="commentsList" class="overflow-y-auto h-40 text-sm mb-3"></div>
  <input id="commentInput" placeholder="Write a comment..." class="w-full p-2 text-black rounded">
  <button onclick="addComment()" class="mt-2 w-full bg-white text-black py-2 rounded">Send</button>
</div><script>
/* ================= STATE ================= */
let currentUser = localStorage.getItem('user');
let videos = JSON.parse(localStorage.getItem('videos') || '[]');
let activeVideoIndex = null;

if(videos.length === 0){
  videos = [
    {user:'creator',src:'https://www.w3schools.com/html/mov_bbb.mp4',likes:12,comments:[]},
    {user:'vintent',src:'https://www.w3schools.com/html/movie.mp4',likes:25,comments:[]}
  ];
}

/* ================= UI FUNCTIONS ================= */
function openLogin(){document.getElementById('loginModal').classList.remove('hidden');}
function closeLogin(){document.getElementById('loginModal').classList.add('hidden');}
function openUpload(){document.getElementById('uploadModal').classList.remove('hidden');}
function closeUpload(){document.getElementById('uploadModal').classList.add('hidden');}

function login(){
  const name=document.getElementById('username').value.trim();
  if(!name) return;
  currentUser=name;
  localStorage.setItem('user',name);
  document.getElementById('loginBtn').innerText=name;
  closeLogin();
}

function uploadVideo(){
  if(!currentUser){alert('Login first');return;}
  const url=document.getElementById('videoUrl').value;
  videos.unshift({user:currentUser,src:url,likes:0,comments:[]});
  save();
  renderFeed();
  closeUpload();
}

function like(i){
  videos[i].likes++;
  save();
  renderFeed();
}

function openComments(i){
  activeVideoIndex=i;
  const panel=document.getElementById('commentPanel');
  panel.classList.remove('hidden');
  renderComments();
}

function addComment(){
  if(!currentUser) return alert('Login first');
  const text=document.getElementById('commentInput').value;
  videos[activeVideoIndex].comments.push({user:currentUser,text});
  document.getElementById('commentInput').value='';
  save();
  renderComments();
}

function renderComments(){
  const list=document.getElementById('commentsList');
  list.innerHTML='';
  videos[activeVideoIndex].comments.forEach(c=>{
    list.innerHTML+=`<p><b>@${c.user}</b>: ${c.text}</p>`;
  });
}

function save(){
  localStorage.setItem('videos',JSON.stringify(videos));
}

/* ================= FEED ================= */
function renderFeed(){
  const feed=document.getElementById('feed');
  feed.innerHTML='';
  videos.forEach((v,i)=>{
    feed.innerHTML+=`
      <section class="snap-start h-screen relative flex items-end p-6">
        <video autoplay loop muted class="absolute inset-0 w-full h-full object-cover">
          <source src="${v.src}" type="video/mp4">
        </video>
        <div class="relative z-10">
          <h2 class="font-bold text-lg">@${v.user}</h2>
          <button onclick="follow('${v.user}')" class="text-xs border px-2 py-1 rounded mt-1">Follow</button>
        </div>
        <div class="absolute right-4 bottom-20 flex flex-col items-center space-y-6 text-center">
          <button onclick="like(${i})">❤️<br>${v.likes}K</button>
          <button onclick="openComments(${i})">💬</button>
          <button>🔗</button>
        </div>
      </section>`;
  });
}

function follow(user){
  alert('You followed @'+user);
}

/* ================= INIT ================= */
if(currentUser){document.getElementById('loginBtn').innerText=currentUser;}
renderFeed();
</script><!-- ================= READY FOR REAL BACKEND ================= --><!-- Replace localStorage with Firebase / Supabase / Node API to go LIVE --></body>
</html>
