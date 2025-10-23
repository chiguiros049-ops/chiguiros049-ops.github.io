<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mundo Capibara - El Roedor Más Grande del Mundo</title>
    <style>
        /* Estilos generales */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f5f5f5;
            color: #333;
            overflow-x: hidden;
        }
        
        /* Estilos del header y navegación */
        header {
            background-color: #2d5016;
            color: white;
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.2);
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .logo-icon {
            width: 40px;
            height: 40px;
            background-color: #8bc34a;
            border-radius: 50%;
            position: relative;
        }
        
        .logo-icon::before {
            content: "";
            position: absolute;
            width: 25px;
            height: 20px;
            background-color: #5d4037;
            border-radius: 50%;
            top: 10px;
            left: 7px;
        }
        
        .logo-icon::after {
            content: "";
            position: absolute;
            width: 8px;
            height: 8px;
            background-color: white;
            border-radius: 50%;
            top: 15px;
            left: 12px;
        }
        
        .logo h1 {
            font-size: 1.5rem;
        }
        
        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }
        
        nav a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            padding: 0.5rem 1rem;
            border-radius: 4px;
            transition: background-color 0.3s;
        }
        
        nav a:hover {
            background-color: #3e7020;
        }
        
        /* Estilos del héroe */
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(45, 80, 22, 0.7), rgba(45, 80, 22, 0.5)), 
                        url('https://www.worldanimalprotection.us/siteassets/images/wildlife/capybaras/gettyimages-2200870274-capybara.png');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
            margin-top: 70px;
            position: relative;
        }
        
        .hero-content {
            max-width: 800px;
            padding: 2rem;
            background-color: rgba(0, 0, 0, 0.5);
            border-radius: 10px;
        }
        
        .hero h2 {
            font-size: 3rem;
            margin-bottom: 1rem;
        }
        
        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
        }
        
        .btn {
            display: inline-block;
            background-color: #8bc34a;
            color: white;
            padding: 0.8rem 1.5rem;
            border-radius: 30px;
            text-decoration: none;
            font-weight: bold;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
        }
        
        .btn:hover {
            background-color: #689f38;
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }
        
        /* Estilos de las secciones */
        section {
            padding: 5rem 0;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            color: #2d5016;
            font-size: 2.5rem;
        }
        
        .section-content {
            display: flex;
            flex-wrap: wrap;
            gap: 2rem;
            align-items: center;
        }
        
        .text-content {
            flex: 1;
            min-width: 300px;
        }
        
        .image-content {
            flex: 1;
            min-width: 300px;
            text-align: center;
        }
        
        .capybara-img {
            width: 100%;
            max-width: 500px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }
        
        .capybara-img:hover {
            transform: scale(1.03);
        }
        
        /* Estilos para la galería */
        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 1rem;
            margin-top: 2rem;
        }
        
        .gallery-item {
            position: relative;
            overflow: hidden;
            border-radius: 10px;
            height: 200px;
            background-color: #e8f5e9;
        }
        
        .gallery-img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }
        
        .gallery-item:hover .gallery-img {
            transform: scale(1.1);
        }
        
        .gallery-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(transparent, rgba(0,0,0,0.7));
            color: white;
            padding: 1rem;
            transform: translateY(100%);
            transition: transform 0.3s;
        }
        
        .gallery-item:hover .gallery-overlay {
            transform: translateY(0);
        }
        
        /* Estilos para las tarjetas de información */
        .info-cards {
            display: flex;
            flex-wrap: wrap;
            gap: 2rem;
            justify-content: center;
            margin-top: 2rem;
        }
        
        .card {
            background-color: white;
            border-radius: 10px;
            padding: 2rem;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            flex: 1;
            min-width: 250px;
            max-width: 350px;
            text-align: center;
            transition: transform 0.3s;
        }
        
        .card:hover {
            transform: translateY(-10px);
        }
        
        .card-icon {
            font-size: 3rem;
            color: #4caf50;
            margin-bottom: 1rem;
        }
        
        .card h3 {
            color: #2d5016;
            margin-bottom: 1rem;
        }
        
        /* Estilos del footer */
        footer {
            background-color: #2d5016;
            color: white;
            padding: 3rem 0;
            text-align: center;
        }
        
        .footer-content {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            gap: 2rem;
        }
        
        .footer-section {
            flex: 1;
            min-width: 250px;
        }
        
        .footer-section h3 {
            margin-bottom: 1rem;
            border-bottom: 2px solid #4caf50;
            padding-bottom: 0.5rem;
            display: inline-block;
        }
        
        .footer-links {
            list-style: none;
        }
        
        .footer-links li {
            margin-bottom: 0.5rem;
        }
        
        .footer-links a {
            color: #ccc;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-links a:hover {
            color: white;
        }
        
        .copyright {
            margin-top: 2rem;
            padding-top: 1rem;
            border-top: 1px solid #4caf50;
        }
        
        /* Efectos de transición de hierba */
        .grass-transition {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 2000;
            opacity: 0;
            transition: opacity 0.5s;
        }
        
        .grass-transition.active {
            opacity: 1;
        }
        
        .grass-layer {
            position: absolute;
            width: 100%;
            height: 50%;
            background-size: 100px 100px;
            background-repeat: repeat-x;
        }
        
        .grass-top {
            top: -50%;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="100" height="100" viewBox="0 0 100 100"><path d="M0,100 Q20,70 40,100 T80,100 T100,70 L100,100 Z" fill="%234caf50"/></svg>');
            transition: top 0.8s ease-in-out;
        }
        
        .grass-bottom {
            bottom: -50%;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="100" height="100" viewBox="0 0 100 100"><path d="M0,0 Q20,30 40,0 T80,0 T100,30 L100,0 Z" fill="%234caf50"/></svg>');
            transition: bottom 0.8s ease-in-out;
        }
        
        .grass-transition.active .grass-top {
            top: 0;
        }
        
        .grass-transition.active .grass-bottom {
            bottom: 0;
        }
        
        /* Animaciones de naturaleza */
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }
        
        @keyframes sway {
            0%, 100% { transform: rotate(-2deg); }
            50% { transform: rotate(2deg); }
        }
        
        .floating {
            animation: float 3s ease-in-out infinite;
        }
        
        .swaying {
            animation: sway 4s ease-in-out infinite;
            transform-origin: bottom center;
        }
        
        /* Siluetas de naturaleza */
        .nature-silhouette {
            position: absolute;
            opacity: 0.1;
            z-index: -1;
        }
        
        .tree {
            width: 150px;
            height: 200px;
            background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 150"><path d="M50,10 L60,40 L75,45 L65,70 L80,75 L60,110 L70,115 L50,140 L30,115 L40,110 L20,75 L35,70 L25,45 L40,40 Z" fill="%23000"/></svg>') no-repeat;
        }
        
        .bird {
            width: 80px;
            height: 40px;
            background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 50"><path d="M10,25 Q30,5 50,25 T90,25" stroke="black" stroke-width="3" fill="none"/></svg>') no-repeat;
        }
        
        .leaf {
            width: 60px;
            height: 60px;
            background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><path d="M50,10 Q70,20 80,40 Q90,60 70,80 Q50,90 30,80 Q10,60 20,40 Q30,20 50,10 Z" fill="%23000"/></svg>') no-repeat;
        }
        
        /* Responsive */
        @media (max-width: 768px) {
            nav ul {
                flex-direction: column;
                gap: 0.5rem;
            }
            
            .hero h2 {
                font-size: 2rem;
            }
            
            .section-title {
                font-size: 2rem;
            }
            
            .gallery {
                grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
            }
        }
    </style>
</head>
<body>
    <!-- Transición de hierba -->
    <div class="grass-transition" id="grassTransition">
        <div class="grass-layer grass-top"></div>
        <div class="grass-layer grass-bottom"></div>
    </div>
    
    <!-- Siluetas de naturaleza -->
    <div class="nature-silhouette tree" style="top: 10%; left: 5%;"></div>
    <div class="nature-silhouette bird floating" style="top: 15%; right: 10%;"></div>
    <div class="nature-silhouette leaf swaying" style="bottom: 20%; left: 15%;"></div>
    <div class="nature-silhouette tree" style="bottom: 10%; right: 5%; transform: scaleX(-1);"></div>
    
    <!-- Header -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <div class="logo-icon"></div>
                    <h1>Mundo Capibara</h1>
                </div>
                <nav>
                    <ul>
                        <li><a href="#inicio" class="nav-link">Inicio</a></li>
                        <li><a href="#caracteristicas" class="nav-link">Características</a></li>
                        <li><a href="#habitat" class="nav-link">Hábitat</a></li>
                        <li><a href="#dieta" class="nav-link">Dieta</a></li>
                        <li><a href="#galeria" class="nav-link">Galería</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>
    
    <!-- Hero Section -->
    <section id="inicio" class="hero">
        <div class="hero-content">
            <h2>Descubre el Fascinante Mundo de los Capibaras</h2>
            <p>El roedor más grande del mundo, nativo de Sudamérica, conocido por su naturaleza tranquila y sociable.</p>
            <a href="#caracteristicas" class="btn nav-link">Explorar</a>
        </div>
    </section>
    
    <!-- Características -->
    <section id="caracteristicas" class="section">
        <div class="container">
            <h2 class="section-title">Características</h2>
            <div class="section-content">
                <div class="text-content">
                    <h3>El Gigante Amigable</h3>
                    <p>Los capibaras (Hydrochoerus hydrochaeris) son los roedores más grandes del mundo, pudiendo alcanzar hasta 1,3 metros de longitud y pesar hasta 65 kg. Son animales semiacuáticos excelentes nadadores, con patas palmeadas que les permiten moverse con agilidad en el agua.</p>
                    <p>Su pelaje es áspero y de color marrón rojizo, perfecto para camuflarse en su entorno natural. Tienen una cabeza grande con orejas pequeñas, ojos ubicados en la parte superior de la cabeza y dientes incisivos que crecen continuamente.</p>
                    <p>Son animales muy sociales que viven en grupos de 10 a 20 individuos, aunque se han observado manadas de hasta 100 capibaras. Comunicarse mediante una variedad de sonidos como chillidos, gruñidos y silbidos.</p>
                </div>
                <div class="image-content">
                    <img src="https://cdn.britannica.com/79/191679-050-C7114D2B/Adult-capybara.jpg" alt="Capibara adulto" class="capybara-img">
                </div>
            </div>
            
            <div class="info-cards">
                <div class="card">
                    <div class="card-icon">📏</div>
                    <h3>Tamaño</h3>
                    <p>Pueden medir hasta 1,3 m de largo y pesar entre 35-65 kg.</p>
                </div>
                <div class="card">
                    <div class="card-icon">⏳</div>
                    <h3>Esperanza de Vida</h3>
                    <p>Viven entre 8-10 años en estado salvaje y hasta 12 en cautiverio.</p>
                </div>
                <div class="card">
                    <div class="card-icon">👥</div>
                    <h3>Vida Social</h3>
                    <p>Son animales muy sociables que viven en grupos de 10-20 individuos.</p>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Hábitat -->
    <section id="habitat" class="section" style="background-color: #e8f5e9;">
        <div class="container">
            <h2 class="section-title">Hábitat</h2>
            <div class="section-content">
                <div class="image-content">
                    <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/34/Hydrochoeris_hydrochaeris_in_Brazil_in_Petr%C3%B3polis%2C_Rio_de_Janeiro%2C_Brazil_09.jpg/1200px-Hydrochoeris_hydrochaeris_in_Brazil_in_Petr%C3%B3polis%2C_Rio_de_Janeiro%2C_Brazil_09.jpg" alt="Capibara en su hábitat natural" class="capybara-img">
                </div>
                <div class="text-content">
                    <h3>Ambientes Acuáticos</h3>
                    <p>Los capibaras habitan en regiones de América del Sur, desde Panamá hasta el norte de Argentina. Prefieren áreas cercanas a cuerpos de agua como ríos, lagos, pantanos y marismas.</p>
                    <p>Su dependencia del agua es crucial para su supervivencia, ya que les permite regular su temperatura corporal, escapar de depredadores y mantener su piel hidratada. Pasan gran parte del día en el agua o en sus proximidades.</p>
                    <p>Su distribución está limitada por la disponibilidad de agua, por lo que no se encuentran en regiones áridas. Son más comunes en los llanos de Venezuela, el Pantanal de Brasil y los humedales de Argentina.</p>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Dieta -->
    <section id="dieta" class="section">
        <div class="container">
            <h2 class="section-title">Dieta y Alimentación</h2>
            <div class="section-content">
                <div class="text-content">
                    <h3>Herbívoros Selectivos</h3>
                    <p>Los capibaras son herbívoros que se alimentan principalmente de hierbas terrestres y acuáticas. Su dieta consiste en una variedad de plantas, con preferencia por las más nutritivas y de mayor contenido proteico.</p>
                    <p>Son animales coprófagos, lo que significa que consumen sus propias heces para extraer nutrientes adicionales mediante un segundo proceso digestivo. Esta práctica les permite maximizar la absorción de nutrientes de su dieta vegetal.</p>
                    <p>Pasan entre 6-8 horas al día pastando, generalmente durante las horas más frescas de la mañana y la tarde. Su sistema digestivo está adaptado para procesar grandes cantidades de fibra vegetal.</p>
                </div>
                <div class="image-content">
                    <img src="https://www.pbs.org/wnet/nature/files/2023/07/pexels-pixabay-160583-scaled-e1689259491194.jpg" alt="Capibara comiendo" class="capybara-img">
                </div>
            </div>
        </div>
    </section>
    
    <!-- Galería -->
    <section id="galeria" class="section" style="background-color: #e8f5e9;">
        <div class="container">
            <h2 class="section-title">Galería</h2>
            <div class="gallery">
                <div class="gallery-item">
                    <img src="https://www.bigcountryhomepage.com/wp-content/uploads/sites/56/2021/09/baby-capybaras-at-Abilene-Zoo.png" alt="Bebés capibaras" class="gallery-img">
                    <div class="gallery-overlay">
                        <h3>Bebés Capibaras</h3>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="https://ichef.bbci.co.uk/images/ic/1232x1232/p0fds856.jpg" alt="Capibara en el agua" class="gallery-img">
                    <div class="gallery-overlay">
                        <h3>Nadando</h3>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="https://images.rzss.org.uk/media/Edinburgh_Zoo/EZ_animals/Capybara/capybara_swimming.jpg" alt="Capibara nadando" class="gallery-img">
                    <div class="gallery-overlay">
                        <h3>Nado Ágil</h3>
                    </div>
                </div>
                <div
