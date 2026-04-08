<!DOCTYPE html><html lang="id">  <head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  
  <title>Azam Shop - Top Up Game</title>  
  <script src="https://cdn.tailwindcss.com"></script>  
</head>  
<body class="bg-gray-100 font-sans">  <!-- Navbar -->  <nav class="bg-blue-600 text-white p-4 flex justify-between">  
    <h1 class="text-xl font-bold">Azam Shop</h1>  
    <ul class="flex gap-4">  
      <li><a href="#" class="hover:underline">Home</a></li>  
      <li><a href="#produk" class="hover:underline">Produk</a></li>  
      <li><a href="#kontak" class="hover:underline">Kontak</a></li>  
    </ul>  
  </nav>  <!-- Hero -->  <section class="text-center py-12 bg-blue-500 text-white">  
    <h2 class="text-3xl font-bold">Top Up Game Murah & Cepat</h2>  
    <p class="mt-2">Aman, terpercaya, dan proses instan!</p>  
  </section>  <!-- Produk -->  <section id="produk" class="p-6">  
    <h2 class="text-2xl font-bold mb-4">Daftar Produk</h2>  
    <div class="grid md:grid-cols-3 gap-4"><!-- Card -->  
  <div class="bg-white p-4 rounded-2xl shadow">  
    <h3 class="font-bold text-lg">Mobile Legends</h3>  
    <p>Top up Diamond ML</p>  
    <button onclick="order('Mobile Legends')" class="mt-3 bg-blue-600 text-white px-3 py-1 rounded">Beli</button>  
  </div>    <div class="bg-white p-4 rounded-2xl shadow">  
    <h3 class="font-bold text-lg">Free Fire</h3>  
    <p>Top up Diamond FF</p>  
    <button onclick="order('Free Fire')" class="mt-3 bg-blue-600 text-white px-3 py-1 rounded">Beli</button>  
  </div>    <div class="bg-white p-4 rounded-2xl shadow">  
    <h3 class="font-bold text-lg">PUBG Mobile</h3>  
    <p>Top up UC PUBG</p>  
    <button onclick="order('PUBG Mobile')" class="mt-3 bg-blue-600 text-white px-3 py-1 rounded">Beli</button>  
  </div>  </div>    </section>  <!-- Form Order -->  <section class="p-6 bg-white">  
    <h2 class="text-2xl font-bold mb-4">Form Order</h2>  
    <form onsubmit="kirimWhatsApp(event)" class="grid gap-3 max-w-md">  
      <input id="nama" type="text" placeholder="Nama" required class="border p-2 rounded">  
      <input id="game" type="text" placeholder="Game" required class="border p-2 rounded">  
      <input id="idgame" type="text" placeholder="ID Game" required class="border p-2 rounded">  
      <button class="bg-green-500 text-white p-2 rounded">Kirim Order</button>  
    </form>  
  </section>  <!-- Kontak -->  <section id="kontak" class="p-6 text-center">  
    <h2 class="text-xl font-bold">Kontak</h2>  
    <p>WhatsApp: 08891267404</p>  
  </section>  <script>  
    function order(game) {  
      document.getElementById('game').value = game;  
      window.scrollTo({ top: document.body.scrollHeight, behavior: 'smooth' });  
    }  function kirimWhatsApp(e) {  
  e.preventDefault();  
  let nama = document.getElementById('nama').value;  
  let game = document.getElementById('game').value;  
  let id = document.getElementById('idgame').value;  

  let pesan = `Halo Azam Shop, saya mau order:
