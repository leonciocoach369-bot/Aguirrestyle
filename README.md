<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aguirrestyle - Tienda Premium</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            background-color: #000;
            color: #fff;
            margin: 0;
            padding: 0;
        }
        header {
            background-color: #0a0f0a;
            padding: 25px;
            text-align: center;
            border-bottom: 2px solid #00ff7f;
        }
        h1 {
            color: #00ff7f;
            font-size: 2.8em;
            margin: 0;
            letter-spacing: 2px;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 10px;
        }
        nav a {
            color: #c0c0c0;
            margin: 0 18px;
            text-decoration: none;
            font-weight: bold;
            font-size: 1.1em;
        }
        nav a:hover {
            color: #d4af37;
        }

        .banner {
            width: 100%;
            height: 300px;
            background: url('https://images.unsplash.com/photo-1521336575822-6da63fb45455?auto=format&fit=crop&w=1400&q=80') center/cover;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
        }
        .banner h2 {
            font-size: 2.5em;
            color: #fff;
            background: rgba(0,0,0,0.5);
            padding: 10px 20px;
            border-radius: 10px;
        }

        .productos {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            padding: 20px;
        }
        .producto {
            background-color: #1a1a1a;
            margin: 15px;
            padding: 15px;
            width: 260px;
            text-align: center;
            border-radius: 12px;
            box-shadow: 0 0 12px #00ff7f;
            transition: 0.3s;
        }
        .producto:hover {
            transform: scale(1.05);
            box-shadow: 0 0 18px #d4af37;
        }
        .producto img {
            width: 100%;
            height: 220px;
            object-fit: cover;
            border-radius: 8px;
        }
        .producto h3 {
            margin-top: 10px;
        }
        button {
            background-color: #00ff7f;
            color: #000;
            border: none;
            padding: 10px 20px;
            cursor: pointer;
            border-radius: 5px;
            font-weight: bold;
            margin-top: 10px;
        }
        button:hover {
            background-color: #b8860b;
        }

        #carrito {
            position: fixed;
            top: 20px;
            right: 20px;
            background-color: #1a1a1a;
            padding: 15px;
            border-radius: 10px;
            width: 230px;
            box-shadow: 0 0 10px #d4af37;
        }
        #lista-carrito {
            list-style: none;
            padding: 0;
        }
        .vaciar-carrito {
            background-color: red;
            color: #fff;
            padding: 7px 10px;
            border: none;
            margin-top: 12px;
            border-radius: 5px;
            cursor: pointer;
        }

        footer {
            background-color: #111;
            text-align: center;
            padding: 15px;
            margin-top: 30px;
            color: #c0c0c0;
            border-top: 2px solid #d4af37;
        }
    </style>
</head>
<body>

    <header>
        <h1><img src="https://via.placeholder.com/60x60?text=AS" style="border-radius:50%;"> Aguirrestyle</h1>
        <nav>
            <a href="#productos">Productos</a>
            <a href="#contacto">Contacto</a>
        </nav>
    </header>

    <div class="banner">
        <h2>Moda Premium para Personas con Estilo</h2>
    </div>

    <section id="productos" class="productos">
        <div class="producto">
            <img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?auto=format&fit=crop&w=500&q=80" alt="Camisa Premium">
            <h3>Camisa Elegante</h3>
            <p>Precio: $25.000</p>
            <button onclick="agregarAlCarrito('Camisa Elegante', 25000)">Agregar al Carrito</button>
        </div>

        <div class="producto">
            <img src="https://images.unsplash.com/photo-1539109136881-3be0616acf4b?auto=format&fit=crop&w=500&q=80" alt="Pantalón Premium">
            <h3>Pantalón Clásico</h3>
            <p>Precio: $30.000</p>
            <button onclick="agregarAlCarrito('Pantalón Clásico', 30000)">Agregar al Carrito</button>
        </div>

        <div class="producto">
            <img src="https://images.unsplash.com/photo-1520975922031-aad273a5c0f3?auto=format&fit=crop&w=500&q=80" alt="Chaqueta Premium">
            <h3>Chaqueta de Lujo</h3>
            <p>Precio: $45.000</p>
            <button onclick="agregarAlCarrito('Chaqueta de Lujo', 45000)">Agregar al Carrito</button>
        </div>
    </section>

    <div id="carrito">
        <h3>Carrito</h3>
        <ul id="lista-carrito"></ul>
        <p>Total: $<span id="total">0</span></p>
        <button class="vaciar-carrito" onclick="vaciarCarrito()">Vaciar Carrito</button>
        <br><br>
        <a href="https://wa.me/56912345678" target="_blank">
            <button>Comprar por WhatsApp</button>
        </a>
    </div>

    <section id="contacto" style="padding: 20px; text-align: center;">
        <h2>Contacto</h2>
        <form>
            <input type="text" placeholder="Nombre" style="padding: 10px; width: 220px; margin: 8px;">
            <br>
            <input type="email" placeholder="Email" style="padding: 10px; width: 220px; margin: 8px;">
            <br>
            <textarea placeholder="Mensaje" style="padding: 10px; width: 220px; height: 100px; margin: 8px;"></textarea>
            <br>
            <button type="submit">Enviar</button>
        </form>
    </section>

    <footer>
        <p>© 2025 Aguirrestyle. Todos los derechos reservados.</p>
    </footer>

    <script>
        let carrito = [];
        let total = 0;

        function agregarAlCarrito(producto, precio) {
            carrito.push({producto, precio});
            total += precio;
            actualizarCarrito();
        }

        function actualizarCarrito() {
            const lista = document.getElementById('lista-carrito');
            lista.innerHTML = '';

            carrito.forEach(item => {
                const li = document.createElement('li');
                li.textContent = `${item.producto} - $${item.precio}`;
                lista.appendChild(li);
            });

            document.getElementById('total').textContent = total;
        }

        function vaciarCarrito() {
            carrito = [];
            total = 0;
            actualizarCarrito();
        }
    </script>
</body>
</html>

