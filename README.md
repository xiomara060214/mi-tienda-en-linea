# mi-tienda-en-linea
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Coctelería & Jugos cotelio14</title>
  <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
</head>

<body class="bg-yellow-50 text-gray-800">
  <!-- NAVBAR -->
  <header class="bg-green-600 text-white p-4 flex justify-between items-center shadow-md">
    <h1 class="text-2xl font-bold">🍹 coctelio14</h1>
    <nav>
      <a href="#inicio" class="px-3 hover:underline">Inicio</a>
      <a href="#nosotros" class="px-3 hover:underline">Nosotros</a>
      <a href="#menu" class="px-3 hover:underline">Menú</a>
      <a href="#contacto" class="px-3 hover:underline">Contacto</a>
    </nav>
  </header>

  <!-- HERO -->
  <section id="inicio" class="text-center py-16 bg-cover bg-center" style="background-image: url('logo.png');">
    ![Uploading logo.png…]()

    <div class="bg-black bg-opacity-50 py-20 text-white">
      <h2 class="text-4xl font-bold mb-4">Refresca tu día con sabor y variedad</h2>
      <p class="text-lg mb-6">Jugos y cócteles preparados al instante.</p>
      <a href="#menu" class="bg-yellow-400 text-black px-6 py-3 rounded-lg font-semibold hover:bg-yellow-300 transition">Ver Menú</a>
    </div>
  </section>

  <!-- NOSOTROS -->
  <section id="nosotros" class="py-12 px-8 text-center">
    <h3 class="text-3xl font-bold mb-4 text-green-700">Sobre Nosotros</h3>
    <p class="max-w-3xl mx-auto text-gray-700 leading-relaxed">
      En <strong>coctelio14</strong> creemos en el poder de lo natural. Somos un emprendimiento local dedicado a ofrecer
      bebidas refrescantes y con el toque artesanal que nos caracteriza.
    </p>
  </section>

  <!-- MENÚ -->
  <section id="menu" class="bg-green-100 py-12 px-8">
    <h3 class="text-3xl font-bold mb-8 text-center text-green-700">Nuestro Menú</h3>
    <div class="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">
      <div class="bg-white rounded-2xl shadow-md p-4 hover:shadow-lg transition">
        <img src="frozen.webp" alt="frozen de frutas" class="rounded-xl mb-4">
        <h4 class="text-xl font-semibold">frozen de futas</h4>
        <p class="text-gray-600">Fresco y sabores variados </p>
        <p class="font-bold text-green-700 mt-2">$1,00</p>
      </div>
      <div class="bg-white rounded-2xl shadow-md p-4 hover:shadow-lg transition">
        <img src="piña.jpeg" alt="Cóctel Tropical" class="rounded-xl mb-4">
        <h4 class="text-xl font-semibold">Cóctel Tropical</h4>
        <p class="text-gray-600">Piña, coco y un toque especial.</p>
        <p class="font-bold text-green-700 mt-2">$3.00</p>
      </div>
      <div class="bg-white rounded-2xl shadow-md p-4 hover:shadow-lg transition">
        <img src="cocteles.jpeg" alt="cocteles sin alcohol" class="rounded-xl mb-4">
        <h4 class="text-xl font-semibold">cocteles sin alcohol</h4>
        <p class="text-gray-600">sabores variados </p>
        <p class="font-bold text-green-700 mt-2">$2.80</p>
      </div>
       <div class="bg-white rounded-2xl shadow-md p-4 hover:shadow-lg transition">
        <img src="frape.jpeg" alt="frapes" class="rounded-xl mb-4">
        <h4 class="text-xl font-semibold">frapes</h4>
        <p class="text-gray-600">sabor a tu eleccion  </p>
        <p class="font-bold text-green-700 mt-2">$1,50</p>
      </div>
       <div class="bg-white rounded-2xl shadow-md p-4 hover:shadow-lg transition">
        <img src="machupichu.jpeg" alt="coctel" class="rounded-xl mb-4">
        <h4 class="text-xl font-semibold">machupichu</h4>
        <p class="text-gray-600">bebida refescante sin alcohol</p>
        <p class="font-bold text-green-700 mt-2">$2.80</p>
      </div>
       <div class="bg-white rounded-2xl shadow-md p-4 hover:shadow-lg transition">
        <img src="micheladas.jpeg" alt="micheladas" class="rounded-xl mb-4">
        <h4 class="text-xl font-semibold">micheladas</h4>
        <p class="text-gray-600">refrescantes  </p>
        <p class="font-bold text-green-700 mt-2">$2.00</p>
      </div>
    </div>
  </section>

  <!-- CONTACTO -->
  <section id="contacto" class="py-12 px-8 text-center">
    <h3 class="text-3xl font-bold mb-6 text-green-700">Contáctanos</h3>
    <p class="mb-4">Haz tu pedido o consulta disponibilidad:</p>
    <a href="0968313151" target="_blank" class="bg-green-600 text-white px-6 py-3 rounded-lg hover:bg-green-700 transition">📱 WhatsApp</a>
    <p class="mt-4 text-gray-600">Síguenos en redes sociales:</p>
    <div class="flex justify-center mt-4 space-x-6">
      <a href="https://www.instagram.com/coctelio14?igsh=ZGJhMXczcHg3Z3hz" class="text-green-600 hover:text-green-800">Instagram</a>
      <a href="https://www.tiktok.com/@coctelio14?_t=ZM-90HxFvZRmrg&_r=1" class="text-green-600 hover:text-green-800">TikTok</a>
    </div>
  </section>

  <!-- FOOTER -->
  <footer class="bg-green-600 text-white text-center py-4">
    <p>&copy; 2025 coctelio14 | Todos los derechos reservados.</p>
  </footer>
</body>
</html>
