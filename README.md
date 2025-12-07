<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anime Kun - Ver Anime Online</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #0f1419;
            color: #e1e7ef;
            line-height: 1.6;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        /* Header */
        header {
            background-color: #1a1f29;
            padding: 15px 0;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.3);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .container {
            width: 95%;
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
        }

        .logo h1 {
            color: #ff7b00;
            font-size: 28px;
            font-weight: 800;
            letter-spacing: 1px;
        }

        .logo h1 span {
            color: #4a9eff;
        }

        .logo-icon {
            color: #ff7b00;
            font-size: 32px;
            margin-right: 10px;
        }

        .search-bar {
            display: flex;
            align-items: center;
            background-color: #252d3d;
            border-radius: 4px;
            overflow: hidden;
            width: 40%;
        }

        .search-bar input {
            background-color: transparent;
            border: none;
            padding: 12px 15px;
            color: #e1e7ef;
            width: 100%;
            outline: none;
        }

        .search-bar button {
            background-color: #ff7b00;
            border: none;
            color: white;
            padding: 12px 20px;
            cursor: pointer;
        }

        .nav-menu {
            display: flex;
            list-style: none;
        }

        .nav-menu li {
            margin-left: 25px;
        }

        .nav-menu a {
            font-weight: 600;
            transition: color 0.3s;
        }

        .nav-menu a:hover {
            color: #ff7b00;
        }

        /* Banner */
        .banner {
            background: linear-gradient(rgba(15, 20, 30, 0.8), rgba(15, 20, 30, 0.9)), url('https://www3.animeflv.net/assets/animeflv/img/banner.jpg');
            background-size: cover;
            background-position: center;
            padding: 80px 0;
            text-align: center;
            margin-bottom: 40px;
        }

        .banner h2 {
            font-size: 48px;
            margin-bottom: 15px;
            color: #fff;
        }

        .banner p {
            font-size: 18px;
            max-width: 700px;
            margin: 0 auto 30px;
            color: #ccc;
        }

        .cta-button {
            display: inline-block;
            background-color: #ff7b00;
            color: white;
            padding: 15px 35px;
            border-radius: 4px;
            font-weight: 700;
            font-size: 18px;
            transition: background-color 0.3s;
        }

        .cta-button:hover {
            background-color: #e56b00;
        }

        /* Main Content */
        .main-content {
            display: flex;
            gap: 30px;
            margin-bottom: 50px;
        }

        /* Sidebar */
        .sidebar {
            width: 25%;
        }

        .sidebar-section {
            background-color: #1a1f29;
            border-radius: 8px;
            margin-bottom: 25px;
            overflow: hidden;
        }

        .sidebar-title {
            background-color: #252d3d;
            padding: 15px;
            font-size: 18px;
            font-weight: 700;
        }

        .sidebar-list {
            list-style: none;
        }

        .sidebar-list li {
            border-bottom: 1px solid #252d3d;
        }

        .sidebar-list li:last-child {
            border-bottom: none;
        }

        .sidebar-list a {
            display: block;
            padding: 15px;
            transition: background-color 0.3s;
        }

        .sidebar-list a:hover {
            background-color: #252d3d;
            color: #ff7b00;
        }

        /* Anime Grid */
        .anime-section {
            width: 75%;
        }

        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 25px;
        }

        .section-title {
            font-size: 24px;
            font-weight: 700;
            color: #ff7b00;
        }

        .view-all {
            color: #4a9eff;
            font-weight: 600;
        }

        .view-all:hover {
            text-decoration: underline;
        }

        .anime-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
            gap: 25px;
        }

        .anime-card {
            background-color: #1a1f29;
            border-radius: 8px;
            overflow: hidden;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .anime-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.3);
        }

        .anime-poster {
            height: 250px;
            width: 100%;
            object-fit: cover;
            display: block;
        }

        .anime-info {
            padding: 15px;
        }

        .anime-title {
            font-weight: 700;
            margin-bottom: 8px;
            font-size: 16px;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }

        .anime-meta {
            display: flex;
            justify-content: space-between;
            font-size: 14px;
            color: #8a9bb2;
        }

        /* Video Frame */
        .video-frame-container {
            width: 100%;
            height: 100vh;
            position: fixed;
            top: 0;
            left: 0;
            z-index: 2000;
            background-color: #0f1419;
            display: none;
            flex-direction: column;
        }

        .video-header {
            background-color: #1a1f29;
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #252d3d;
        }

        .video-header h2 {
            color: #ff7b00;
            font-size: 20px;
        }

        .close-video {
            color: #fff;
            font-size: 28px;
            cursor: pointer;
            transition: color 0.3s;
        }

        .close-video:hover {
            color: #ff7b00;
        }

        .video-frame {
            width: 100%;
            height: calc(100% - 60px);
            border: none;
        }

        /* Footer */
        footer {
            background-color: #1a1f29;
            padding: 40px 0 20px;
            margin-top: 50px;
        }

        .footer-content {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
        }

        .footer-section {
            width: 23%;
            min-width: 250px;
            margin-bottom: 30px;
        }

        .footer-title {
            font-size: 18px;
            font-weight: 700;
            color: #ff7b00;
            margin-bottom: 20px;
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 10px;
        }

        .footer-links a:hover {
            color: #ff7b00;
        }

        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid #252d3d;
            color: #8a9bb2;
            font-size: 14px;
        }

        /* Responsive */
        @media (max-width: 992px) {
            .main-content {
                flex-direction: column;
            }
            
            .sidebar, .anime-section {
                width: 100%;
            }
            
            .footer-section {
                width: 48%;
            }
        }

        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                align-items: flex-start;
            }
            
            .search-bar {
                width: 100%;
                margin: 15px 0;
            }
            
            .nav-menu {
                width: 100%;
                justify-content: space-between;
            }
            
            .nav-menu li {
                margin-left: 0;
            }
            
            .banner h2 {
                font-size: 36px;
            }
            
            .anime-grid {
                grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
                gap: 15px;
            }
        }

        @media (max-width: 576px) {
            .footer-section {
                width: 100%;
            }
            
            .anime-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <i class="fas fa-dragon logo-icon"></i>
                    <h1>ANIME <span>KUN</span></h1>
                </div>
                
                <div class="search-bar">
                    <input type="text" placeholder="Buscar anime...">
                    <button><i class="fas fa-search"></i></button>
                </div>
                
                <ul class="nav-menu">
                    <li><a href="#" class="nav-link" data-section="home">Inicio</a></li>
                    <li><a href="#" class="nav-link" data-section="directory">Directorio</a></li>
                    <li><a href="#" class="nav-link" data-section="schedule">Emisión</a></li>
                    <li><a href="#" class="nav-link" data-section="recent">Más Recientes</a></li>
                    <li><a href="#" class="nav-link" data-section="account">Mi Cuenta</a></li>
                </ul>
            </div>
        </div>
    </header>

    <!-- Banner -->
    <section class="banner">
        <div class="container">
            <h2>¡Bienvenido a Anime Kun!</h2>
            <p>Disfruta de los mejores animes subtitulados al español completamente gratis. Tenemos una amplia colección de series para todos los gustos.</p>
            <a href="#" class="cta-button" id="exploreButton">Explorar Catálogo</a>
        </div>
    </section>

    <!-- Main Content -->
    <div class="container main-content">
        <!-- Sidebar -->
        <aside class="sidebar">
            <div class="sidebar-section">
                <div class="sidebar-title">Categorías</div>
                <ul class="sidebar-list">
                    <li><a href="#" class="genre-link" data-genre="accion">Acción</a></li>
                    <li><a href="#" class="genre-link" data-genre="aventura">Aventura</a></li>
                    <li><a href="#" class="genre-link" data-genre="comedia">Comedia</a></li>
                    <li><a href="#" class="genre-link" data-genre="drama">Drama</a></li>
                    <li><a href="#" class="genre-link" data-genre="fantasia">Fantasía</a></li>
                    <li><a href="#" class="genre-link" data-genre="misterio">Misterio</a></li>
                    <li><a href="#" class="genre-link" data-genre="romance">Romance</a></li>
                    <li><a href="#" class="genre-link" data-genre="sci-fi">Sci-Fi</a></li>
                </ul>
            </div>
            
            <div class="sidebar-section">
                <div class="sidebar-title">Animes Populares</div>
                <ul class="sidebar-list">
                    <li><a href="#" class="popular-anime" data-anime="attack-on-titan">Attack on Titan</a></li>
                    <li><a href="#" class="popular-anime" data-anime="kimetsu-no-yaiba">Demon Slayer</a></li>
                    <li><a href="#" class="popular-anime" data-anime="jujutsu-kaisen">Jujutsu Kaisen</a></li>
                    <li><a href="#" class="popular-anime" data-anime="one-piece-tv">One Piece</a></li>
                    <li><a href="#" class="popular-anime" data-anime="boku-no-hero-academia">My Hero Academia</a></li>
                </ul>
            </div>
            
            <div class="sidebar-section">
                <div class="sidebar-title">Últimos Episodios</div>
                <ul class="sidebar-list">
                    <li><a href="#" class="recent-episode" data-episode="attack-on-titan-4">Attack on Titan S4 E28</a></li>
                    <li><a href="#" class="recent-episode" data-episode="kimetsu-no-yaiba-3">Demon Slayer S3 E7</a></li>
                    <li><a href="#" class="recent-episode" data-episode="jujutsu-kaisen-2">Jujutsu Kaisen S2 E3</a></li>
                    <li><a href="#" class="recent-episode" data-episode="vinland-saga-2">Vinland Saga S2 E20</a></li>
                    <li><a href="#" class="recent-episode" data-episode="spy-x-family-2">Spy x Family S2 E5</a></li>
                </ul>
            </div>
        </aside>

        <!-- Anime Grid -->
        <main class="anime-section">
            <div class="section-header">
                <h2 class="section-title">Animes en Emisión</h2>
                <a href="#" class="view-all" id="viewAll">Ver Todos</a>
            </div>
            
            <div class="anime-grid" id="animeGrid">
                <!-- Anime Cards se cargan dinámicamente -->
            </div>
            
            <div class="section-header" style="margin-top: 50px;">
                <h2 class="section-title">Animes Recomendados</h2>
                <a href="#" class="view-all" id="viewRecommended">Ver Todos</a>
            </div>
            
            <div class="anime-grid" id="recommendedGrid">
                <!-- Recommended Anime Cards se cargan dinámicamente -->
            </div>
        </main>
    </div>

    <!-- Video Frame Container (para mostrar contenido de Animeflv.net) -->
    <div class="video-frame-container" id="videoFrameContainer">
        <div class="video-header">
            <h2>Reproduciendo desde Animeflv.net</h2>
            <div class="close-video" id="closeVideo">&times;</div>
        </div>
        <iframe class="video-frame" id="animeflvFrame" src="" frameborder="0" allowfullscreen></iframe>
    </div>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <div class="footer-title">Anime Kun</div>
                    <p>El mejor sitio para ver anime online en español latino y subtitulado. Actualizamos nuestro catálogo diariamente con los últimos episodios.</p>
                </div>
                
                <div class="footer-section">
                    <div class="footer-title">Enlaces Rápidos</div>
                    <ul class="footer-links">
                        <li><a href="#" class="nav-link" data-section="home">Inicio</a></li>
                        <li><a href="#" class="nav-link" data-section="directory">Directorio Anime</a></li>
                        <li><a href="#" class="nav-link" data-section="schedule">Calendario de Emisión</a></li>
                        <li><a href="#" class="nav-link" data-section="popular">Animes Más Vistos</a></li>
                        <li><a href="#" class="nav-link" data-section="recent">Últimos Episodios</a></li>
                    </ul>
                </div>
                
                <div class="footer-section">
                    <div class="footer-title">Géneros</div>
                    <ul class="footer-links">
                        <li><a href="#" class="genre-link" data-genre="accion">Acción</a></li>
                        <li><a href="#" class="genre-link" data-genre="aventura">Aventura</a></li>
                        <li><a href="#" class="genre-link" data-genre="comedia">Comedia</a></li>
                        <li><a href="#" class="genre-link" data-genre="drama">Drama</a></li>
                        <li><a href="#" class="genre-link" data-genre="fantasia">Fantasía</a></li>
                        <li><a href="#" class="genre-link" data-genre="romance">Romance</a></li>
                    </ul>
                </div>
                
                <div class="footer-section">
                    <div class="footer-title">Soporte</div>
                    <ul class="footer-links">
                        <li><a href="#" id="faqLink">Preguntas Frecuentes</a></li>
                        <li><a href="#" id="reportLink">Reportar Problema</a></li>
                        <li><a href="#" id="contactLink">Contacto</a></li>
                        <li><a href="https://www3.animeflv.net/terminos" target="_blank">Términos de Uso</a></li>
                        <li><a href="https://www3.animeflv.net/privacidad" target="_blank">Política de Privacidad</a></li>
                    </ul>
                </div>
            </div>
            
            <div class="copyright">
                &copy; 2023 Anime Kun. Todos los derechos reservados. Este sitio muestra contenido de <a href="https://www3.animeflv.net" target="_blank" style="color: #4a9eff;">Animeflv.net</a>.
            </div>
        </div>
    </footer>

    <script>
        // Datos de animes populares en Animeflv.net
        const animeList = [
            {
                id: 1,
                title: "Attack on Titan: The Final Season",
                animeflvId: "shingeki-no-kyojin-the-final-season",
                image: "https://www3.animeflv.net/uploads/animes/covers/3248.jpg",
                episode: 28,
                type: "Subtitulado",
                status: "Finalizado"
            },
            {
                id: 2,
                title: "Kimetsu no Yaiba",
                animeflvId: "kimetsu-no-yaiba",
                image: "https://www3.animeflv.net/uploads/animes/covers/3502.jpg",
                episode: 55,
                type: "Subtitulado",
                status: "En emisión"
            },
            {
                id: 3,
                title: "Jujutsu Kaisen 2nd Season",
                animeflvId: "jujutsu-kaisen-2nd-season",
                image: "https://www3.animeflv.net/uploads/animes/covers/3775.jpg",
                episode: 15,
                type: "Subtitulado",
                status: "En emisión"
            },
            {
                id: 4,
                title: "One Piece",
                animeflvId: "one-piece-tv",
                image: "https://www3.animeflv.net/uploads/animes/covers/1.jpg",
                episode: 1076,
                type: "Subtitulado",
                status: "En emisión"
            },
            {
                id: 5,
                title: "Boku no Hero Academia 6th Season",
                animeflvId: "boku-no-hero-academia-6th-season",
                image: "https://www3.animeflv.net/uploads/animes/covers/3661.jpg",
                episode: 25,
                type: "Subtitulado",
                status: "Finalizado"
            },
            {
                id: 6,
                title: "Spy x Family Season 2",
                animeflvId: "spy-x-family-season-2",
                image: "https://www3.animeflv.net/uploads/animes/covers/3830.jpg",
                episode: 7,
                type: "Subtitulado",
                status: "En emisión"
            },
            {
                id: 7,
                title: "Vinland Saga Season 2",
                animeflvId: "vinland-saga-season-2",
                image: "https://www3.animeflv.net/uploads/animes/covers/3756.jpg",
                episode: 24,
                type: "Subtitulado",
                status: "Finalizado"
            },
            {
                id: 8,
                title: "Chainsaw Man",
                animeflvId: "chainsaw-man",
                image: "https://www3.animeflv.net/uploads/animes/covers/3662.jpg",
                episode: 12,
                type: "Subtitulado",
                status: "Finalizado"
            },
            {
                id: 9,
                title: "Tokyo Revengers: Tenjiku-hen",
                animeflvId: "tokyo-revengers-tenjiku-hen",
                image: "https://www3.animeflv.net/uploads/animes/covers/3806.jpg",
                episode: 8,
                type: "Subtitulado",
                status: "En emisión"
            },
            {
                id: 10,
                title: "Dr. Stone: New World",
                animeflvId: "dr-stone-new-world",
                image: "https://www3.animeflv.net/uploads/animes/covers/3761.jpg",
                episode: 11,
                type: "Subtitulado",
                status: "Finalizado"
            },
            {
                id: 11,
                title: "Mob Psycho 100 III",
                animeflvId: "mob-psycho-100-iii",
                image: "https://www3.animeflv.net/uploads/animes/covers/3655.jpg",
                episode: 12,
                type: "Subtitulado",
                status: "Finalizado"
            },
            {
                id: 12,
                title: "Blue Lock",
                animeflvId: "blue-lock",
                image: "https://www3.animeflv.net/uploads/animes/covers/3660.jpg",
                episode: 24,
                type: "Subtitulado",
                status: "Finalizado"
            }
        ];

        // Elementos del DOM
        const animeGrid = document.getElementById('animeGrid');
        const recommendedGrid = document.getElementById('recommendedGrid');
        const videoFrameContainer = document.getElementById('videoFrameContainer');
        const animeflvFrame = document.getElementById('animeflvFrame');
        const closeVideo = document.getElementById('closeVideo');
        const searchInput = document.querySelector('.search-bar input');
        const searchButton = document.querySelector('.search-bar button');
        const exploreButton = document.getElementById('exploreButton');
        const viewAllButton = document.getElementById('viewAll');
        const viewRecommendedButton = document.getElementById('viewRecommended');

        // Función para renderizar tarjetas de anime
        function renderAnimeCards(container, animeArray) {
            container.innerHTML = '';
            
            animeArray.forEach(anime => {
                const animeCard = document.createElement('div');
                animeCard.className = 'anime-card';
                animeCard.setAttribute('data-id', anime.id);
                animeCard.setAttribute('data-animeflv', anime.animeflvId);
                
                animeCard.innerHTML = `
                    <img src="${anime.image}" alt="${anime.title}" class="anime-poster" onerror="this.src='https://www3.animeflv.net/assets/animeflv/img/placeholder.jpg'">
                    <div class="anime-info">
                        <div class="anime-title">${anime.title}</div>
                        <div class="anime-meta">
                            <span>Ep ${anime.episode}</span>
                            <span>${anime.type}</span>
                        </div>
                    </div>
                `;
                
                container.appendChild(animeCard);
            });
            
            // Agregar eventos a las tarjetas recién creadas
            container.querySelectorAll('.anime-card').forEach(card => {
                card.addEventListener('click', () => {
                    const animeflvId = card.getAttribute('data-animeflv');
                    openAnimeflvPage(animeflvId);
                });
            });
        }

        // Inicializar las cuadrículas de anime
        renderAnimeCards(animeGrid, animeList.slice(0, 8));
        renderAnimeCards(recommendedGrid, animeList.slice(4, 12));

        // Función para abrir página de Animeflv.net
        function openAnimeflvPage(animeId) {
            const animeflvURL = `https://www3.animeflv.net/anime/${animeId}`;
            
            // Mostrar el contenedor de video
            videoFrameContainer.style.display = 'flex';
            
            // Cargar la página de Animeflv.net en el iframe
            animeflvFrame.src = animeflvURL;
            
            // Cambiar título de la página
            document.title = `Reproduciendo - Anime Kun`;
        }

        // Función para buscar anime en Animeflv.net
        function searchAnime() {
            const searchTerm = searchInput.value.trim();
            if (searchTerm) {
                const searchURL = `https://www3.animeflv.net/browse?q=${encodeURIComponent(searchTerm)}`;
                videoFrameContainer.style.display = 'flex';
                animeflvFrame.src = searchURL;
                document.title = `Buscando: ${searchTerm} - Anime Kun`;
            }
        }

        // Función para explorar directorio
        function exploreDirectory() {
            videoFrameContainer.style.display = 'flex';
            animeflvFrame.src = 'https://www3.animeflv.net/browse';
            document.title = 'Directorio - Anime Kun';
        }

        // Función para ver todos los animes
        function viewAllAnimes() {
            videoFrameContainer.style.display = 'flex';
            animeflvFrame.src = 'https://www3.animeflv.net/browse?order=default';
            document.title = 'Todos los Animes - Anime Kun';
        }

        // Función para ver animes por género
        function viewByGenre(genre) {
            const genreMap = {
                'accion': 'action',
                'aventura': 'adventure',
                'comedia': 'comedy',
                'drama': 'drama',
                'fantasia': 'fantasy',
                'misterio': 'mystery',
                'romance': 'romance',
                'sci-fi': 'sci-fi'
            };
            
            const genreSlug = genreMap[genre] || genre;
            videoFrameContainer.style.display = 'flex';
            animeflvFrame.src = `https://www3.animeflv.net/browse?genre[]=${genreSlug}`;
            document.title = `${genre.charAt(0).toUpperCase() + genre.slice(1)} - Anime Kun`;
        }

        // Función para abrir anime específico desde enlaces populares
        function openPopularAnime(animeSlug) {
            openAnimeflvPage(animeSlug);
        }

        // Función para abrir episodio reciente
        function openRecentEpisode(episodeSlug) {
            // Para episodios específicos, normalmente sería: /ver/{anime}-{episode}
            // Pero cargamos la página principal del anime
            const animeMap = {
                'attack-on-titan-4': 'shingeki-no-kyojin-the-final-season',
                'kimetsu-no-yaiba-3': 'kimetsu-no-yaiba',
                'jujutsu-kaisen-2': 'jujutsu-kaisen-2nd-season',
                'vinland-saga-2': 'vinland-saga-season-2',
                'spy-x-family-2': 'spy-x-family-season-2'
            };
            
            const animeId = animeMap[episodeSlug] || episodeSlug;
            openAnimeflvPage(animeId);
        }

        // Cerrar el reproductor de video
        closeVideo.addEventListener('click', () => {
            videoFrameContainer.style.display = 'none';
            animeflvFrame.src = '';
            document.title = 'Anime Kun - Ver Anime Online';
        });

        // Cerrar el reproductor al hacer clic fuera del iframe
        videoFrameContainer.addEventListener('click', (e) => {
            if (e.target === videoFrameContainer) {
                videoFrameContainer.style.display = 'none';
                animeflvFrame.src = '';
                document.title = 'Anime Kun - Ver Anime Online';
            }
        });

        // Event Listeners
        searchButton.addEventListener('click', searchAnime);
        searchInput.addEventListener('keypress', (e) => {
            if (e.key === 'Enter') searchAnime();
        });

        exploreButton.addEventListener('click', (e) => {
            e.preventDefault();
            exploreDirectory();
        });

        viewAllButton.addEventListener('click', (e) => {
            e.preventDefault();
            viewAllAnimes();
        });

        viewRecommendedButton.addEventListener('click', (e) => {
            e.preventDefault();
            viewAllAnimes();
        });

        // Navegación
        document.querySelectorAll('.nav-link').forEach(link => {
            link.addEventListener('click', (e) => {
                e.preventDefault();
                const section = link.getAttribute('data-section');
                
                switch(section) {
                    case 'home':
                        // Recargar la página principal
                        window.scrollTo(0, 0);
                        break;
                    case 'directory':
                        exploreDirectory();
                        break;
                    case 'schedule':
                        videoFrameContainer.style.display = 'flex';
                        animeflvFrame.src = 'https://www3.animeflv.net/calendar';
                        document.title = 'Calendario de Emisión - Anime Kun';
                        break;
                    case 'recent':
                        videoFrameContainer.style.display = 'flex';
                        animeflvFrame.src = 'https://www3.animeflv.net/latest';
                        document.title = 'Últimos Episodios - Anime Kun';
                        break;
                    case 'popular':
                        videoFrameContainer.style.display = 'flex';
                        animeflvFrame.src = 'https://www3.animeflv.net/browse?order=popular';
                        document.title = 'Animes Populares - Anime Kun';
                        break;
                    case 'account':
                        alert('Funcionalidad de cuenta - En un sitio real, aquí iría el sistema de autenticación');
                        break;
                }
            });
        });

        // Géneros
        document.querySelectorAll('.genre-link').forEach(link => {
            link.addEventListener('click', (e) => {
                e.preventDefault();
                const genre = link.getAttribute('data-genre');
                viewByGenre(genre);
            });
        });

        // Animes populares
        document.querySelectorAll('.popular-anime').forEach(link => {
            link.addEventListener('click', (e) => {
                e.preventDefault();
                const animeSlug = link.getAttribute('data-anime');
                openPopularAnime(animeSlug);
            });
        });

        // Episodios recientes
        document.querySelectorAll('.recent-episode').forEach(link => {
            link.addEventListener('click', (e) => {
                e.preventDefault();
                const episodeSlug = link.getAttribute('data-episode');
                openRecentEpisode(episodeSlug);
            });
        });

        // Enlaces de soporte
        document.getElementById('faqLink').addEventListener('click', (e) => {
            e.preventDefault();
            alert('Página de Preguntas Frecuentes - En un sitio real, esto abriría la sección de ayuda');
        });

        document.getElementById('reportLink').addEventListener('click', (e) => {
            e.preventDefault();
            alert('Reportar problema - En un sitio real, esto abriría un formulario de contacto');
        });

        document.getElementById('contactLink').addEventListener('click', (e) => {
            e.preventDefault();
            alert('Contacto - En un sitio real, esto mostraría la información de contacto');
        });

        // Manejar la navegación dentro del iframe (cuando el iframe intenta cambiar la página principal)
        window.addEventListener('message', (event) => {
            // Este es un manejo básico para mensajes del iframe
            // En un caso real, necesitarías coordinación más compleja con Animeflv.net
            console.log('Mensaje recibido del iframe:', event.data);
        });

        // Detectar cuando el iframe carga una nueva página
        animeflvFrame.addEventListener('load', () => {
            try {
                // Intentar extraer el título de la página dentro del iframe
                const iframeTitle = animeflvFrame.contentDocument?.title;
                if (iframeTitle) {
                    document.title = iframeTitle.replace(' - AnimeFLV', '') + ' - Anime Kun';
                }
            } catch (e) {
                // Error de política de mismo origen (CORS)
                // No podemos acceder al contenido del iframe por seguridad
            }
        });
    </script>
</body>
</html>
