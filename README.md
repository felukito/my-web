<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>X-TER | Streetwear Store</title>
    
    <!-- Google Fonts: Graffiti y Tech Styles -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Permanent+Marker&family=Rajdhani:wght@400;600;700&display=swap" rel="stylesheet">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Iconos Phosphor -->
    <script src="https://unpkg.com/@phosphor-icons/web"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'neon-yellow': '#ccff00',
                        'neon-pink': '#ff00ff',
                        'neon-blue': '#00ffff',
                        'dark-bg': '#0a0a0a',
                        'concrete': '#1a1a1a'
                    },
                    fontFamily: {
                        'graffiti': ['"Permanent Marker"', 'cursive'],
                        'tech': ['"Rajdhani"', 'sans-serif'],
                    },
                    boxShadow: {
                        'neon': '0 0 10px #ccff00, 0 0 20px #ccff00',
                        'neon-p': '0 0 10px #ff00ff, 0 0 20px #ff00ff',
                        'neon-b': '0 0 10px #00ffff, 0 0 20px #00ffff',
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #050505;
            color: #ffffff;
            overflow-x: hidden;
            background-image: radial-gradient(#1a1a1a 1px, transparent 1px);
            background-size: 20px 20px;
        }

        /* Estilo Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0a0a0a;
        }
        ::-webkit-scrollbar-thumb {
            background: #ccff00;
            border-radius: 4px;
        }

        /* Efecto Glitch simple en hover */
        .glitch-hover:hover {
            animation: glitch 0.3s cubic-bezier(.25, .46, .45, .94) both infinite;
            color: #ccff00;
        }

        @keyframes glitch {
            0% { transform: translate(0) }
            20% { transform: translate(-2px, 2px) }
            40% { transform: translate(-2px, -2px) }
            60% { transform: translate(2px, 2px) }
            80% { transform: translate(2px, -2px) }
            100% { transform: translate(0) }
        }

        /* Clips irregulares para efecto "roto" */
        .torn-paper {
            clip-path: polygon(0% 0%, 100% 0%, 100% 92%, 95% 98%, 90% 92%, 85% 98%, 80% 92%, 75% 98%, 70% 92%, 65% 98%, 60% 92%, 55% 98%, 50% 92%, 45% 98%, 40% 92%, 35% 98%, 30% 92%, 25% 98%, 20% 92%, 15% 98%, 10% 92%, 5% 98%, 0% 92%);
        }

        .spray-paint {
            position: relative;
        }
        .spray-paint::after {
            content: '';
            position: absolute;
            top: -10px; left: -10px; right: -10px; bottom: -10px;
            background: rgba(204, 255, 0, 0.15);
            filter: blur(20px);
            z-index: -1;
            border-radius: 50%;
        }
        
        .vertical-text {
            writing-mode: vertical-rl;
            text-orientation: mixed;
        }

        /* Smooth transition for sidebars */
        .sidebar-transition {
            transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .size-btn-active {
            background-color: #ccff00 !important;
            color: black !important;
            border-color: #ccff00 !important;
        }
    </style>
</head>
<body class="font-tech antialiased">

    <!-- Navbar -->
    <nav class="fixed w-full z-50 bg-black/90 backdrop-blur-md border-b border-gray-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <div class="flex-shrink-0 cursor-pointer" onclick="window.scrollTo({top: 0, behavior: 'smooth'})">
                    <span class="font-graffiti text-3xl text-white transform -rotate-2 inline-block">
                        X-<span class="text-neon-yellow">TER</span>
                    </span>
                </div>
                <div class="hidden md:block">
                    <div class="ml-10 flex items-baseline space-x-8">
                        <a href="#catalogo" onclick="scrollToSection('catalogo')" class="hover:text-neon-yellow px-3 py-2 rounded-md text-lg font-medium transition-colors uppercase tracking-widest">Catálogo</a>
                        <a href="#" class="hover:text-neon-yellow px-3 py-2 rounded-md text-lg font-medium transition-colors uppercase tracking-widest">Nuevos Drops</a>
                    </div>
                </div>
                <div class="flex items-center gap-2 md:gap-4">
                    <!-- Fav Button -->
                    <button onclick="toggleFavSidebar()" class="relative p-2 text-white hover:text-neon-pink transition-colors">
                        <i class="ph ph-heart text-2xl md:text-3xl"></i>
                        <span id="fav-count" class="absolute top-1 right-1 inline-flex items-center justify-center px-2 py-1 text-[10px] font-bold leading-none text-black transform translate-x-1/4 -translate-y-1/4 bg-neon-pink rounded-full hidden">0</span>
                    </button>
                    <!-- Cart Button -->
                    <button onclick="toggleCart()" class="relative p-2 text-white hover:text-neon-yellow transition-colors">
                        <i class="ph ph-shopping-cart text-2xl md:text-3xl"></i>
                        <span id="cart-count" class="absolute top-1 right-1 inline-flex items-center justify-center px-2 py-1 text-[10px] font-bold leading-none text-black transform translate-x-1/4 -translate-y-1/4 bg-neon-yellow rounded-full">0</span>
                    </button>
                </div>
            </div>
        </div>
    </nav>

    <!-- INFO SIDE BUTTON -->
    <button onclick="toggleInfoModal()" class="fixed right-0 top-1/2 transform -translate-y-1/2 z-40 bg-neon-blue text-black font-bold py-6 px-2 rounded-l-lg hover:bg-white transition-all shadow-neon-b vertical-text tracking-widest border-l-2 border-white">
        INFO
    </button>

    <!-- INFO MODAL -->
    <div id="info-modal" class="fixed inset-0 z-[110] hidden">
        <div class="absolute inset-0 bg-black/95 backdrop-blur-md" onclick="toggleInfoModal()"></div>
        <div class="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 w-full max-w-2xl px-4">
            <div class="bg-concrete border-2 border-neon-blue p-8 relative shadow-neon-b torn-paper">
                <button onclick="toggleInfoModal()" class="absolute top-4 right-4 text-white hover:text-neon-blue z-10">
                    <i class="ph ph-x text-3xl"></i>
                </button>
                
                <h2 class="text-4xl font-graffiti text-white mb-6 transform -rotate-1"><span class="text-neon-blue">X-TER</span> INFO</h2>
                
                <div class="space-y-6 text-gray-300 font-tech text-lg overflow-y-auto max-h-[60vh] pr-2">
                    <p class="leading-relaxed">
                        Proyecto nacido de la cultura urbana y el diseño experimental. Creemos en la ropa como una armadura moderna.
                    </p>
                    
                    <div class="border-l-4 border-neon-yellow pl-4 py-2 bg-black/30">
                        <h3 class="text-xl font-bold text-white mb-2 uppercase tracking-tighter">Sobre Nosotros</h3>
                        <p>Nunca es demasiado pronto para empezar. Diseñado por y para la nueva generación.</p>
                    </div>

                    <div class="border-l-4 border-neon-pink pl-4 py-2 bg-black/30">
                        <h3 class="text-xl font-bold text-white mb-2 uppercase tracking-tighter">Contacto</h3>
                        <p>Direct: info@x-ter.com<br>Base: Madrid, ES</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Hero Section -->
    <section class="relative h-screen flex items-center justify-center overflow-hidden">
        <div class="absolute inset-0 z-0">
            <img src="https://images.unsplash.com/photo-1540221652346-e5dd6b50f3e7?q=80&w=2069&auto=format&fit=crop" alt="Graffiti Wall" class="w-full h-full object-cover opacity-30 grayscale contrast-125">
            <div class="absolute inset-0 bg-gradient-to-t from-black via-transparent to-black"></div>
        </div>

        <div class="relative z-10 text-center px-4">
            <h1 class="text-6xl md:text-9xl font-graffiti text-white mb-4 tracking-wider" style="text-shadow: 4px 4px 0px #ff00ff;">
                <span class="text-neon-blue">X-TER</span>
            </h1>
            <p class="mt-4 text-xl md:text-2xl text-gray-300 font-tech uppercase tracking-widest bg-black/70 inline-block px-4 py-2 transform rotate-1 border-r-4 border-neon-yellow">
                兄弟だが、血のつながりはない
            </p>
            <div class="mt-12">
                <button onclick="scrollToSection('catalogo')" class="group relative px-10 py-5 bg-neon-yellow text-black font-bold text-xl uppercase tracking-widest overflow-hidden torn-paper hover:bg-white transition-all transform hover:scale-105">
                    <span class="relative z-10">Explorar Archivos</span>
                </button>
            </div>
        </div>
    </section>

    <!-- Catalog Section -->
    <section id="catalogo" class="py-24 px-4 max-w-7xl mx-auto">
        <div class="text-center mb-16 relative">
            <h2 class="text-5xl md:text-7xl font-graffiti text-white mb-4 spray-paint inline-block transform -rotate-1">CATÁLOGO</h2>
            
            <!-- Filters -->
            <div class="flex flex-wrap justify-center gap-3 mt-10">
                <button data-filter="all" onclick="filterProducts('all')" class="filter-btn active px-6 py-2 border-2 border-neon-blue text-neon-blue hover:bg-neon-blue hover:text-black font-bold uppercase transition-all skew-x-[-12deg]">TODO</button>
                <button data-filter="hoodies" onclick="filterProducts('hoodies')" class="filter-btn px-6 py-2 border-2 border-gray-700 text-gray-400 hover:border-neon-yellow hover:text-neon-yellow font-bold uppercase transition-all skew-x-[-12deg]">X-TER x ANIME</button>
                <button data-filter="tshirts" onclick="filterProducts('tshirts')" class="filter-btn px-6 py-2 border-2 border-gray-700 text-gray-400 hover:border-neon-yellow hover:text-neon-yellow font-bold uppercase transition-all skew-x-[-12deg]">X-TER</button>
                <button data-filter="accessories" onclick="filterProducts('accessories')" class="filter-btn px-6 py-2 border-2 border-gray-700 text-gray-400 hover:border-neon-yellow hover:text-neon-yellow font-bold uppercase transition-all skew-x-[-12deg]">ACCESORIOS</button>
            </div>
        </div>

        <!-- Grid de Productos -->
        <div id="product-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8 md:gap-12">
            <!-- Injected via JS -->
        </div>
    </section>

    <!-- Product Details Modal -->
    <div id="product-modal" class="fixed inset-0 z-[120] hidden">
        <div class="absolute inset-0 bg-black/95 backdrop-blur-sm" onclick="closeModal()"></div>
        <div class="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 w-full max-w-4xl px-4">
            <div class="bg-concrete border-2 border-neon-pink p-0 relative shadow-neon-p flex flex-col md:flex-row max-h-[90vh] overflow-y-auto rounded-lg">
                <button onclick="closeModal()" class="absolute top-4 right-4 text-white hover:text-neon-pink z-50 bg-black/50 p-2 rounded-full">
                    <i class="ph ph-x text-3xl"></i>
                </button>
                
                <div class="md:w-1/2 h-80 md:h-auto relative">
                    <img id="modal-img" src="" alt="Product" class="w-full h-full object-cover">
                    <div class="absolute inset-0 bg-gradient-to-t from-black/80 to-transparent"></div>
                    <div class="absolute bottom-6 left-6">
                         <span class="font-graffiti text-5xl text-white transform -rotate-3 block" id="modal-tag">STREET</span>
                    </div>
                </div>
                
                <div class="md:w-1/2 p-8 md:p-12 flex flex-col justify-center">
                    <span class="text-neon-yellow font-bold tracking-[0.3em] uppercase mb-4 text-sm" id="modal-category">Categoria</span>
                    <h2 id="modal-title" class="text-5xl font-bold text-white mb-6 uppercase leading-tight tracking-tighter">Nombre Producto</h2>
                    <p id="modal-desc" class="text-gray-400 mb-10 text-lg leading-relaxed font-light">Descripción...</p>
                    
                    <div class="mb-10">
                        <label class="block text-xs font-bold text-gray-500 uppercase mb-4 tracking-widest">Seleccionar Talla</label>
                        <div class="flex gap-3" id="size-selector">
                            <button onclick="selectSize(this)" class="size-btn w-12 h-12 border border-gray-700 hover:border-neon-yellow hover:text-neon-yellow transition-all font-bold text-sm">S</button>
                            <button onclick="selectSize(this)" class="size-btn w-12 h-12 border border-gray-700 hover:border-neon-yellow hover:text-neon-yellow transition-all font-bold text-sm size-btn-active">M</button>
                            <button onclick="selectSize(this)" class="size-btn w-12 h-12 border border-gray-700 hover:border-neon-yellow hover:text-neon-yellow transition-all font-bold text-sm">L</button>
                            <button onclick="selectSize(this)" class="size-btn w-12 h-12 border border-gray-700 hover:border-neon-yellow hover:text-neon-yellow transition-all font-bold text-sm">XL</button>
                        </div>
                    </div>
                    
                    <div class="flex flex-col sm:flex-row gap-4">
                        <button onclick="addToCartFromModal()" class="flex-1 bg-white text-black font-bold uppercase py-5 hover:bg-neon-pink hover:text-white transition-all tracking-widest border-2 border-white hover:border-neon-pink torn-paper transform hover:-translate-y-1">
                            Añadir al Almacén
                        </button>
                        <button id="modal-fav-btn" onclick="toggleFavoriteFromModal()" class="w-full sm:w-20 border-2 border-neon-pink text-neon-pink flex items-center justify-center py-5 hover:bg-neon-pink hover:text-black transition-all torn-paper">
                            <i class="ph ph-heart text-2xl" id="modal-fav-icon"></i>
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Favorites Sidebar (Left) -->
    <div id="fav-sidebar" class="fixed inset-y-0 left-0 w-full md:w-96 bg-concrete border-r-4 border-neon-pink sidebar-transition -translate-x-full z-[130] flex flex-col shadow-2xl">
        <div class="p-8 border-b border-gray-800 flex justify-between items-center bg-black/80">
            <h2 class="text-3xl font-graffiti text-neon-pink tracking-widest transform -rotate-2">FAVORITOS</h2>
            <button onclick="toggleFavSidebar()" class="text-gray-400 hover:text-white transition-colors">
                <i class="ph ph-x text-3xl"></i>
            </button>
        </div>
        <div id="fav-items" class="flex-1 overflow-y-auto p-6 space-y-6">
            <!-- Items injected via JS -->
        </div>
    </div>

    <!-- Shopping Cart Sidebar (Right) -->
    <div id="cart-sidebar" class="fixed inset-y-0 right-0 w-full md:w-96 bg-concrete border-l-4 border-neon-yellow sidebar-transition translate-x-full z-[130] flex flex-col shadow-2xl">
        <div class="p-8 border-b border-gray-800 flex justify-between items-center bg-black/80">
            <h2 class="text-3xl font-graffiti text-neon-yellow tracking-widest transform rotate-2">ALMACÉN</h2>
            <button onclick="toggleCart()" class="text-gray-400 hover:text-white transition-colors">
                <i class="ph ph-x text-3xl"></i>
            </button>
        </div>
        <div id="cart-items" class="flex-1 overflow-y-auto p-6 space-y-6">
            <!-- Items injected via JS -->
        </div>
        <div class="p-8 border-t border-gray-800 bg-black/80">
            <button onclick="checkout()" class="w-full bg-neon-yellow text-black font-bold uppercase py-4 hover:bg-white transition-all tracking-widest torn-paper">
                Confirmar Selección
            </button>
        </div>
    </div>

    <!-- Footer -->
    <footer class="bg-black border-t border-gray-900 py-16 mt-20">
        <div class="max-w-7xl mx-auto px-4 text-center">
            <span class="font-graffiti text-4xl text-gray-700 block mb-8 tracking-widest">X-TER</span>
            <div class="flex justify-center gap-8 mb-10 text-3xl">
                <i class="ph ph-instagram-logo hover:text-neon-pink cursor-pointer transition-all transform hover:scale-110"></i>
                <i class="ph ph-tiktok-logo hover:text-neon-blue cursor-pointer transition-all transform hover:scale-110"></i>
                <i class="ph ph-twitter-logo hover:text-white cursor-pointer transition-all transform hover:scale-110"></i>
            </div>
            <p class="text-gray-600 text-sm tracking-[0.4em] uppercase">Streetwear System &copy; 2024</p>
        </div>
    </footer>

    <script>
        // --- DATA ---
        const products = [
            {
                id: 1,
                name: "Dragon Ball x X-TER",
                price: 59.99,
                category: "hoodies",
                image: "https://i.ibb.co/6cPnrnnQ/X-ter.png",
                description: "Sudadera oversize con capucha. Gráficos reactivos a la luz UV. Algodón de alto gramaje (400 GSM) para las noches frías en la ciudad.",
                tag: "LIMITADO"
            },
            {
                id: 2,
                name: "Basic Neon Logo",
                price: 29.99,
                category: "tshirts",
                image: "https://i.ibb.co/x88sGCZS/X-ter-9.png",
                description: "Camiseta negra con efecto spray verde neón. Corte boxy fit. 100% algodón orgánico peinado.",
                tag: "BEST SELLER"
            },
            {
                id: 3,
                name: "Cargo Unit-01",
                price: 75.00,
                category: "accessories",
                image: "https://i.ibb.co/XrXn8FRb/X-ter-15.png",
                description: "Pantalones cargo con múltiples bolsillos tácticos y correas ajustables. Tela ripstop resistente.",
                tag: "TECHWEAR"
            },
            {
                id: 4,
                name: "Neon Dad Cap",
                price: 24.99,
                category: "accessories",
                image: "https://i.ibb.co/KzbYzKkk/X-ter-1.png",
                description: "Gorra estilo dad hat con bordado 3D en hilo neón. Ajuste trasero metálico personalizado.",
                tag: "ACCESORIO"
            },
            {
                id: 5,
                name: "Pokemon Pulse Hoodie",
                price: 65.00,
                category: "hoodies",
                image: "https://i.ibb.co/qF5Knh91/X-ter-7.png",
                description: "Diseño minimalista frontal con gran estampa trasera estilo brutalista. Interior afelpado premium.",
                tag: "NUEVO"
            },
            {
                id: 6,
                name: "Artist Collab Tee",
                price: 32.50,
                category: "tshirts",
                image: "https://i.ibb.co/bRdqB4Y5/X-ter-3.png",
                description: "Arte colaborativo con artistas de graffiti locales. Cada prenda es una pieza de colección.",
                tag: "ART DROP"
            }
        ];

        // --- STATE MANAGEMENT ---
        let cart = JSON.parse(localStorage.getItem('xter-cart')) || [];
        let favorites = JSON.parse(localStorage.getItem('xter-favs')) || [];
        let currentModalProductId = null;
        let activeCategory = 'all';
        let selectedSize = 'M';

        // --- INITIALIZATION ---
        window.onload = () => {
            renderProducts();
            updateCartUI();
            updateFavUI();
        };

        // --- RENDER FUNCTIONS ---
        function renderProducts(filter = 'all') {
            activeCategory = filter;
            const grid = document.getElementById('product-grid');
            grid.innerHTML = '';

            const filteredProducts = filter === 'all'
                ? products
                : products.filter(p => p.category === filter);

            filteredProducts.forEach(product => {
                const isFav = favorites.includes(product.id);
                const heartIcon = isFav ? 'ph-heart-fill text-neon-pink' : 'ph-heart text-white';

                const card = document.createElement('div');
                card.className = "group bg-concrete border border-gray-800 hover:border-neon-yellow transition-all duration-500 overflow-hidden relative";
                card.innerHTML = `
                    <div class="relative h-[350px] md:h-[450px] overflow-hidden">
                        <img src="${product.image}" alt="${product.name}" class="w-full h-full object-cover transition-transform duration-1000 group-hover:scale-110 grayscale group-hover:grayscale-0">
                        
                        <div class="absolute top-4 right-0 bg-neon-yellow text-black text-[10px] font-black px-3 py-1 transform -skew-x-12 z-10 tracking-widest">
                            ${product.tag}
                        </div>

                        <div class="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 transition-all duration-300 flex flex-col items-center justify-center gap-4 backdrop-blur-[2px]">
                            <button onclick="openModal(${product.id})" class="bg-white text-black px-8 py-3 font-bold uppercase tracking-widest text-sm hover:bg-neon-yellow transition-colors transform hover:-translate-y-1">
                                Detalles
                            </button>
                            <button onclick="addToCart(${product.id})" class="border-2 border-white text-white px-8 py-3 font-bold uppercase tracking-widest text-sm hover:bg-white hover:text-black transition-colors transform hover:-translate-y-1">
                                Comprar
                            </button>
                        </div>
                    </div>
                    
                    <div class="p-6 bg-black/40 backdrop-blur-sm relative border-t border-gray-900">
                        <div class="flex justify-between items-start mb-2">
                            <h3 class="text-xl md:text-2xl font-bold uppercase tracking-tighter glitch-hover">${product.name}</h3>
                            <button onclick="toggleFavorite(${product.id})" class="p-1 hover:scale-110 transition-transform">
                                <i class="ph ${heartIcon} text-2xl"></i>
                            </button>
                        </div>
                        <p class="text-neon-blue text-xs uppercase tracking-[0.3em] font-bold opacity-70">${product.category}</p>
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        function filterProducts(category) {
            const buttons = document.querySelectorAll('.filter-btn');
            buttons.forEach(btn => {
                if(btn.getAttribute('data-filter') === category) {
                    btn.classList.add('border-neon-blue', 'text-neon-blue');
                    btn.classList.remove('border-gray-700', 'text-gray-400');
                } else {
                    btn.classList.remove('border-neon-blue', 'text-neon-blue');
                    btn.classList.add('border-gray-700', 'text-gray-400');
                }
            });
            renderProducts(category);
        }

        // --- FAVORITES LOGIC ---
        function toggleFavSidebar() {
            const sidebar = document.getElementById('fav-sidebar');
            sidebar.classList.toggle('-translate-x-full');
            if (!sidebar.classList.contains('-translate-x-full')) {
                document.getElementById('cart-sidebar').classList.add('translate-x-full');
            }
        }

        function toggleFavorite(id) {
            const index = favorites.indexOf(id);
            if (index === -1) {
                favorites.push(id);
            } else {
                favorites.splice(index, 1);
            }
            localStorage.setItem('xter-favs', JSON.stringify(favorites));
            updateFavUI();
            renderProducts(activeCategory);
            if (currentModalProductId === id) updateModalFavIcon();
        }

        function toggleFavoriteFromModal() {
            if (currentModalProductId) toggleFavorite(currentModalProductId);
        }

        function updateModalFavIcon() {
            const icon = document.getElementById('modal-fav-icon');
            const isFav = favorites.includes(currentModalProductId);
            icon.className = isFav ? 'ph ph-heart-fill text-2xl' : 'ph ph-heart text-2xl';
        }

        function updateFavUI() {
            const container = document.getElementById('fav-items');
            const countBadge = document.getElementById('fav-count');
            
            countBadge.innerText = favorites.length;
            countBadge.classList.toggle('hidden', favorites.length === 0);

            if (favorites.length === 0) {
                container.innerHTML = `
                    <div class="text-center text-gray-600 mt-20">
                        <i class="ph ph-heart-break text-6xl mb-4 opacity-20 block"></i>
                        <p class="font-tech uppercase tracking-widest text-sm">Vacío</p>
                    </div>`;
                return;
            }

            container.innerHTML = favorites.map(favId => {
                const item = products.find(p => p.id === favId);
                if(!item) return '';
                return `
                    <div class="flex gap-4 bg-black/40 p-4 border border-gray-800 hover:border-neon-pink transition-colors group">
                        <img src="${item.image}" class="w-20 h-20 object-cover grayscale group-hover:grayscale-0" alt="item">
                        <div class="flex-1 flex flex-col justify-center">
                            <h4 class="font-bold text-sm uppercase text-white tracking-widest">${item.name}</h4>
                            <button onclick="addToCart(${item.id})" class="text-[10px] text-neon-yellow hover:text-white mt-2 uppercase font-black tracking-widest flex items-center gap-1">
                                <i class="ph ph-plus-circle"></i> Mover
                            </button>
                        </div>
                        <button onclick="toggleFavorite(${item.id})" class="text-gray-600 hover:text-neon-pink self-center">
                            <i class="ph ph-trash text-xl"></i>
                        </button>
                    </div>
                `;
            }).join('');
        }

        // --- CART LOGIC ---
        function toggleCart() {
            const sidebar = document.getElementById('cart-sidebar');
            sidebar.classList.toggle('translate-x-full');
            if (!sidebar.classList.contains('translate-x-full')) {
                document.getElementById('fav-sidebar').classList.add('-translate-x-full');
            }
        }

        function selectSize(btn) {
            document.querySelectorAll('.size-btn').forEach(b => b.classList.remove('size-btn-active'));
            btn.classList.add('size-btn-active');
            selectedSize = btn.innerText;
        }

        function addToCart(id) {
            const product = products.find(p => p.id === id);
            cart.push({...product, cartId: Date.now(), selectedSize: selectedSize || 'M'});
            localStorage.setItem('xter-cart', JSON.stringify(cart));
            updateCartUI();
            
            const cartSidebar = document.getElementById('cart-sidebar');
            if (cartSidebar.classList.contains('translate-x-full')) {
                toggleCart();
            }
        }

        function addToCartFromModal() {
            if (!currentModalProductId) return;
            addToCart(currentModalProductId);
            closeModal();
        }

        function removeFromCart(cartId) {
            cart = cart.filter(item => item.cartId !== cartId);
            localStorage.setItem('xter-cart', JSON.stringify(cart));
            updateCartUI();
        }

        function updateCartUI() {
            const container = document.getElementById('cart-items');
            const countBadge = document.getElementById('cart-count');
            countBadge.innerText = cart.length;

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center text-gray-600 mt-20">
                        <i class="ph ph-shopping-bag text-6xl mb-4 opacity-20 block"></i>
                        <p class="font-tech uppercase tracking-widest text-sm">Almacén Vacío</p>
                    </div>`;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-4 bg-black/40 p-4 border border-gray-800 hover:border-neon-yellow transition-colors group">
                    <img src="${item.image}" class="w-20 h-20 object-cover grayscale group-hover:grayscale-0" alt="item">
                    <div class="flex-1 flex flex-col justify-center">
                        <h4 class="font-bold text-sm uppercase text-white tracking-widest">${item.name}</h4>
                        <p class="text-[10px] text-neon-blue uppercase mt-1 tracking-widest">Talla: ${item.selectedSize || 'M'}</p>
                    </div>
                    <button onclick="removeFromCart(${item.cartId})" class="text-gray-600 hover:text-red-500 self-center">
                        <i class="ph ph-trash text-xl"></i>
                    </button>
                </div>
            `).join('');
        }

        // --- UI LOGIC ---
        function toggleInfoModal() {
            const modal = document.getElementById('info-modal');
            modal.classList.toggle('hidden');
            document.body.style.overflow = modal.classList.contains('hidden') ? 'auto' : 'hidden';
        }

        function openModal(id) {
            const product = products.find(p => p.id === id);
            currentModalProductId = id;

            document.getElementById('modal-img').src = product.image;
            document.getElementById('modal-title').innerText = product.name;
            document.getElementById('modal-desc').innerText = product.description;
            document.getElementById('modal-category').innerText = product.category;
            document.getElementById('modal-tag').innerText = product.tag;
            
            updateModalFavIcon();

            const modal = document.getElementById('product-modal');
            modal.classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeModal() {
            document.getElementById('product-modal').classList.add('hidden');
            document.body.style.overflow = 'auto';
            currentModalProductId = null;
        }

        function scrollToSection(id) {
            document.getElementById(id).scrollIntoView({ behavior: 'smooth' });
        }

        function checkout() {
            if(cart.length === 0) return;
            const msg = `Reserva confirmada de ${cart.length} artículos. En breve recibirás un código de acceso a la pasarela segura.`;
            const overlay = document.createElement('div');
            overlay.className = "fixed inset-0 z-[200] flex items-center justify-center p-4 bg-black/90 backdrop-blur-xl";
            overlay.innerHTML = `
                <div class="bg-concrete border-2 border-neon-yellow p-10 max-w-md text-center torn-paper shadow-neon">
                    <h2 class="text-3xl font-graffiti text-white mb-6 uppercase tracking-widest">SOLICITUD ENVIADA</h2>
                    <p class="text-gray-300 font-tech mb-8 tracking-widest leading-relaxed">${msg}</p>
                    <button onclick="this.closest('.fixed').remove()" class="bg-neon-yellow text-black font-bold px-8 py-3 uppercase tracking-widest hover:bg-white transition-all">
                        Cerrar Terminal
                    </button>
                </div>
            `;
            document.body.appendChild(overlay);
            
            // Clear cart
            cart = [];
            localStorage.setItem('xter-cart', JSON.stringify(cart));
            updateCartUI();
            toggleCart();
        }
    </script>
</body>
</html>
