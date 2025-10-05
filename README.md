# mi-tienda-en-linea
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Coctelería & Jugos coctelio</title>
  <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
</head>

<body class="bg-yellow-50 text-gray-800">
  <!-- NAVBAR -->
  <header class="bg-green-600 text-white p-4 flex justify-between items-center shadow-md">
    <h1 class="text-2xl font-bold">🍹coctelio</h1>
    <nav>
      <a href="#inicio" class="px-3 hover:underline">Inicio</a>
      <a href="#nosotros" class="px-3 hover:underline">Nosotros</a>
      <a href="#menu" class="px-3 hover:underline">Menú</a>
      <a href="#contacto" class="px-3 hover:underline">Contacto</a>
    </nav>
  </header>

  <!-- HERO -->
  <section id="inicio" class="text-center py-16 bg-cover bg-center" style="background-image: url('images/fondo.jpg');">
    <div class="bg-black bg-opacity-50 py-20 text-white">
      <h2 class="text-4xl font-bold mb-4">Refresca tu día con sabor natural 🍊</h2>
      <p class="text-lg mb-6">Jugos y cócteles 100% naturales preparados al instante.</p>
      <a href="#menu" class="bg-yellow-400 text-black px-6 py-3 rounded-lg font-semibold hover:bg-yellow-300 transition">Ver Menú</a>
    </div>
  </section>

  <!-- NOSOTROS -->
  <section id="nosotros" class="py-12 px-8 text-center">
    <h3 class="text-3xl font-bold mb-4 text-green-700">Sobre Nosotros</h3>
    <p class="max-w-3xl mx-auto text-gray-700 leading-relaxed">
      En <strong>FreshMix</strong> creemos en el poder de lo natural. Somos un emprendimiento local dedicado a ofrecer
      bebidas refrescantes hechas con frutas frescas, sin conservantes y con el toque artesanal que nos caracteriza.
    </p>
  </section>

  <!-- MENÚ -->
  <section id="menu" class="bg-green-100 py-12 px-8">
    <h3 class="text-3xl font-bold mb-8 text-center text-green-700">Nuestro Menú</h3>
    <div class="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">
      <div class="bg-white rounded-2xl shadow-md p-4 hover:shadow-lg transition">
        <img src="images/jugo1.jpg" alt="Jugo de Naranja" class="rounded-xl mb-4">
        <h4 class="text-xl font-semibold">Jugo Natural de Naranja</h4>
        <p class="text-gray-600">Fresco, sin azúcar añadida.</p>
        <p class="font-bold text-green-700 mt-2">$2.50</p>
      </div>
      <div class="bg-white rounded-2xl shadow-md p-4 hover:shadow-lg transition">
        <img src="images/coctel1.jpg" alt="Cóctel Tropical" class="rounded-xl mb-4">
        <h4 class="text-xl font-semibold">Cóctel Tropical</h4>
        <p class="text-gray-600">Piña, coco y un toque especial.</p>
        <p class="font-bold text-green-700 mt-2">$3.00</p>
      </div>
      <div class="bg-white rounded-2xl shadow-md p-4 hover:shadow-lg transition">
        <img src="images/jugo2.jpg" alt="Batido de Fresa" class="rounded-xl mb-4">
        <h4 class="text-xl font-semibold">Batido de Fresa</h4>
        <p class="text-gray-600">Leche vegetal y fruta natural.</p>
        <p class="font-bold text-green-700 mt-2">$2.80</p>
      </div>
    </div>
  </section>

  <!-- CONTACTO -->
  <section id="contacto" class="py-12 px-8 text-center">
    <h3 class="text-3xl font-bold mb-6 text-green-700">Contáctanos</h3>
    <p class="mb-4">Haz tu pedido o consulta disponibilidad:</p>
    <a href="https://wa.me/593999999999" target="_blank" class="bg-green-600 text-white px-6 py-3 rounded-lg hover:bg-green-700 transition">📱 WhatsApp</a>
    <p class="mt-4 text-gray-600">Síguenos en redes sociales:</p>
    <div class="flex justify-center mt-4 space-x-6">
      <a href="#" class="text-green-600 hover:text-green-800">Instagram</a>
      <a href="#" class="text-green-600 hover:text-green-800">Facebook</a>
      <a href="#" class="text-green-600 hover:text-green-800">TikTok</a>
    </div>
  </section>

  <!-- FOOTER -->
  <footer class="bg-green-600 text-white text-center py-4">
    <p>&copy; 2025 FreshMix | Todos los derechos reservados.</p>
  </footer>
</body>
</html>
