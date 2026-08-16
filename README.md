<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zaitoon's Boutique | Luxury Fashion</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Plus+Jakarta+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --bg-primary: #0f0e0e;
            --bg-secondary: #171616;
            --accent: #d4af37; /* Luxury Gold */
            --accent-hover: #f3e5ab;
            --text-main: #f9f9f9;
            --text-muted: #a0a0a0;
            --card-bg: #1e1d1d;
            --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Plus Jakarta Sans', sans-serif;
        }

        body {
            background-color: var(--bg-primary);
            color: var(--text-main);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        h1, h2, h3, .logo {
            font-family: 'Playfair Display', serif;
        }

        /* Navigation */
        header {
            background: rgba(15, 14, 14, 0.95);
            backdrop-filter: blur(10px);
            position: sticky;
            top: 0;
            z-index: 1000;
            border-bottom: 1px solid rgba(212, 175, 55, 0.2);
        }

        .nav-container {
            max-width: 1300px;
            margin: 0 auto;
            padding: 1.2rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8rem;
            color: var(--accent);
            letter-spacing: 1px;
            text-decoration: none;
        }

        nav ul {
            display: flex;
            gap: 2rem;
            list-style: none;
        }

        nav a {
            color: var(--text-main);
            text-decoration: none;
            font-weight: 500;
            font-size: 0.95rem;
            transition: var(--transition);
            cursor: pointer;
        }

        nav a:hover, nav a.active {
            color: var(--accent);
        }

        /* Main Container */
        main {
            flex: 1;
            max-width: 1300px;
            margin: 0 auto;
            padding: 3rem 2rem;
            width: 100%;
        }

        .page-section {
            display: none;
        }

        .page-section.active {
            display: block;
            animation: fadeIn 0.5s ease forwards;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Hero Banner (Shop Page) */
        .hero {
            text-align: center;
            margin-bottom: 3.5rem;
            padding: 3rem 1rem;
            background: linear-gradient(135deg, rgba(212, 175, 55, 0.05), transparent);
            border-radius: 12px;
            border: 1px solid rgba(212, 175, 55, 0.1);
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
            color: var(--accent);
        }

        .hero p {
            color: var(--text-muted);
            font-size: 1.1rem;
        }

        /* Product Grid */
        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 2rem;
        }

        .product-card {
            background: var(--card-bg);
            border-radius: 12px;
            overflow: hidden;
            border: 1px solid rgba(255, 255, 255, 0.05);
            transition: var(--transition);
            display: flex;
            flex-direction: column;
            position: relative;
        }

        .product-card:hover {
            transform: translateY(-5px);
            border-color: rgba(212, 175, 55, 0.4);
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        }

        .badge-discount {
            position: absolute;
            top: 12px;
            left: 12px;
            background: var(--accent);
            color: #000;
            padding: 4px 10px;
            font-size: 0.75rem;
            font-weight: 700;
            border-radius: 4px;
            z-index: 2;
        }

        .product-img-container {
            width: 100%;
            height: 350px;
            background: #252424;
            overflow: hidden;
            position: relative;
        }

        .product-img-container img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: var(--transition);
        }

        .product-card:hover .product-img-container img {
            transform: scale(1.05);
        }

        .product-info {
            padding: 1.5rem;
            display: flex;
            flex-direction: column;
            flex: 1;
        }

        .product-title {
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
            font-weight: 600;
        }

        .product-pricing {
            display: flex;
            align-items: center;
            gap: 10px;
            margin-bottom: 1.2rem;
        }

        .current-price {
            font-size: 1.25rem;
            font-weight: 700;
            color: var(--accent);
        }

        .original-price {
            font-size: 0.95rem;
            color: var(--text-muted);
            text-decoration: line-through;
        }

        .whatsapp-btn {
            margin-top: auto;
            background: #25D366;
            color: white;
            border: none;
            padding: 0.8rem;
            border-radius: 6px;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            text-decoration: none;
            transition: var(--transition);
        }

        .whatsapp-btn:hover {
            background: #22bf5b;
            transform: scale(1.02);
        }

        /* Admin Section Styling */
        .admin-wrapper {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 2.5rem;
        }

        @media(max-width: 900px) {
            .admin-wrapper {
                grid-template-columns: 1fr;
            }
        }

        .admin-form-box, .admin-list-box {
            background: var(--card-bg);
            padding: 2rem;
            border-radius: 12px;
            border: 1px solid rgba(255, 255, 255, 0.05);
        }

        .admin-form-box h2, .admin-list-box h2 {
            margin-bottom: 1.5rem;
            color: var(--accent);
            font-size: 1.5rem;
        }

        .form-group {
            margin-bottom: 1.2rem;
        }

        .form-group label {
            display: block;
            font-size: 0.9rem;
            color: var(--text-muted);
            margin-bottom: 0.5rem;
        }

        .form-group input {
            width: 100%;
            padding: 0.8rem;
            background: var(--bg-secondary);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 6px;
            color: white;
            font-size: 1rem;
        }

        .form-group input:focus {
            outline: none;
            border-color: var(--accent);
        }

        .btn-primary {
            background: var(--accent);
            color: #000;
            border: none;
            width: 100%;
            padding: 0.9rem;
            font-weight: 700;
            border-radius: 6px;
            cursor: pointer;
            transition: var(--transition);
        }

        .btn-primary:hover {
            background: var(--accent-hover);
        }

        .admin-product-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: var(--bg-secondary);
            padding: 10px 15px;
            border-radius: 6px;
            margin-bottom: 10px;
            border: 1px solid rgba(255,255,255,0.03);
        }

        .admin-product-info {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .admin-product-info img {
            width: 45px;
            height: 45px;
            border-radius: 4px;
            object-fit: cover;
        }

        .btn-delete {
            background: #ff4d4d;
            color: white;
            border: none;
            padding: 6px 12px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 0.85rem;
            transition: var(--transition);
        }

        .btn-delete:hover {
            background: #ff3333;
        }

        /* Contact Page Styling */
        .contact-container {
            max-width: 600px;
            margin: 0 auto;
            background: var(--card-bg);
            padding: 3rem;
            border-radius: 12px;
            border: 1px solid rgba(255, 255, 255, 0.05);
            text-align: center;
        }

        .contact-container h2 {
            color: var(--accent);
            font-size: 2rem;
            margin-bottom: 1rem;
        }

        .contact-container p {
            color: var(--text-muted);
            margin-bottom: 2rem;
        }

        .contact-details {
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
            text-align: left;
            background: var(--bg-secondary);
            padding: 1.5rem;
            border-radius: 8px;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 15px;
            font-size: 1.1rem;
        }

        .contact-item i {
            color: var(--accent);
            font-size: 1.3rem;
            width: 30px;
        }

        .contact-item a {
            color: var(--text-main);
            text-decoration: none;
            transition: var(--transition);
        }

        .contact-item a:hover {
            color: var(--accent);
        }

        /* Footer */
        footer {
            background: var(--bg-secondary);
            border-top: 1px solid rgba(255, 255, 255, 0.05);
            text-align: center;
            padding: 1.5rem;
            color: var(--text-muted);
            font-size: 0.9rem;
            margin-top: auto;
        }
    </style>
</head>
<body>

    <!-- Header & Navigation -->
    <header>
        <div class="nav-container">
            <a href="#" class="logo">ZAITOON'S</a>
            <nav>
                <ul>
                    <li><a class="nav-link active" onclick="switchTab('shop')">Shop</a></li>
                    <li><a class="nav-link" onclick="switchTab('admin')">Manage Catalog</a></li>
                    <li><a class="nav-link" onclick="switchTab('contact')">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Main Content Area -->
    <main>
        <!-- 1. Shop Section -->
        <section id="shop" class="page-section active">
            <div class="hero">
                <h1>Exquisite Couture Collection</h1>
                <p>Handcrafted elegance delivered straight to your wardrobe.</p>
            </div>
            <div class="product-grid" id="productGrid">
                <!-- Dynamically populated products injected via JavaScript -->
            </div>
        </section>

        <!-- 2. Admin Panel Section -->
        <section id="admin" class="page-section">
            <div class="admin-wrapper">
                <div class="admin-form-box">
                    <h2>Add New Dress</h2>
                    <form id="addProductForm">
                        <div class="form-group">
                            <label>Dress Name</label>
                            <input type="text" id="dressName" placeholder="e.g. Royal Velvet Maxi" required>
                        </div>
                        <div class="form-group">
                            <label>Current Price (₹)</label>
                            <input type="number" id="dressPrice" placeholder="e.g. 2999" required>
                        </div>
                        <div class="form-group">
                            <label>Original Price (Optional - for discount tag)</label>
                            <input type="number" id="dressOriginalPrice" placeholder="e.g. 4500">
                        </div>
                        <div class="form-group">
                            <label>Dress Image (Select from device or paste Image Link)</label>
                            <input type="file" id="dressImageFile" accept="image/*" style="margin-bottom: 8px;">
                            <input type="text" id="dressImageUrl" placeholder="Or paste image URL directly">
                        </div>
                        <button type="submit" class="btn-primary">Add to Boutique</button>
                    </form>
                </div>
                <div class="admin-list-box">
                    <h2>Manage Inventory</h2>
                    <div id="adminProductList">
                        <!-- Inventory rows populated dynamically -->
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. Contact Section -->
        <section id="contact" class="page-section">
            <div class="contact-container">
                <h2>Get in Touch</h2>
                <p>Have custom design queries or bulk order questions? Reach out to us instantly.</p>
                <div class="contact-details">
                    <div class="contact-item">
                        <i class="fab fa-whatsapp"></i>
                        <a href="https://wa.me/919265434221" target="_blank">+91 9265434221</a>
                    </div>
                    <div class="contact-item">
                        <i class="far fa-envelope"></i>
                        <a href="mailto:khanpathanzaitoon@gmail.com">khanpathanzaitoon@gmail.com</a>
                    </div>
                    <div class="contact-item">
                        <i class="fas fa-map-marker-alt"></i>
                        <span>Boutique Studio, India</span>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 Zaitoon's Boutique. All Rights Reserved. Crafted with Premium Elegance.</p>
    </footer>

    <!-- JavaScript Application Logic -->
    <script>
        // WhatsApp Business Number configuration
        const WHATSAPP_NUMBER = "919265434221";

        // Initial Sample Products data (stored locally)
        const defaultProducts = [
            {
                id: 1,
                name: "Emerald Silk Anarkali",
                price: "3499",
                originalPrice: "4999",
                image: "https://images.unsplash.com/photo-1583391733956-3750e0ff4e8b?auto=format&fit=crop&w=600&q=80"
            },
            {
                id: 2,
                name: "Royal Crimson Lehenga",
                price: "7999",
                originalPrice: "10999",
                image: "https://images.unsplash.com/photo-1617627143750-d86bc21e42bb?auto=format&fit=crop&w=600&q=80"
            },
            {
                id: 3,
                name: "Pastel Blue Designer Kurti",
                price: "1899",
                originalPrice: "",
                image: "https://images.unsplash.com/photo-1572804013309-59a88b7e92f1?auto=format&fit=crop&w=600&q=80"
            }
        ];

        // Fetch products from localStorage or fallback to defaults
        let products = JSON.parse(localStorage.getItem('boutique_products')) || defaultProducts;

        function saveProducts() {
            localStorage.setItem('boutique_products', JSON.stringify(products));
        }

        // Tab Switching Logic
        function switchTab(tabId) {
            document.querySelectorAll('.page-section').forEach(section => {
                section.classList.remove('active');
            });
            document.querySelectorAll('.nav-link').forEach(link => {
                link.classList.remove('active');
            });

            document.getElementById(tabId).classList.add('active');
            event.target.classList.add('active');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // Render Products in Shop & Admin Panel
        function renderApp() {
            const grid = document.getElementById('productGrid');
            const adminList = document.getElementById('adminProductList');

            grid.innerHTML = '';
            adminList.innerHTML = '';

            if (products.length === 0) {
                grid.innerHTML = `<p style="grid-column: 1/-1; text-align: center; color: var(--text-muted); padding: 3rem;">No dresses available right now. Add items via 'Manage Catalog'.</p>`;
                adminList.innerHTML = `<p style="color: var(--text-muted);">No products in inventory.</p>`;
                return;
            }

            products.forEach(product => {
                // Calculate discount percentage if original price exists
                let discountBadge = '';
                let originalPriceHTML = '';
                if (product.originalPrice && Number(product.originalPrice) > Number(product.price)) {
                    const disc = Math.round(((product.originalPrice - product.price) / product.originalPrice) * 100);
                    discountBadge = `<span class="badge-discount">${disc}% OFF</span>`;
                    originalPriceHTML = `<span class="original-price">₹${product.originalPrice}</span>`;
                }

                // WhatsApp query string generation
                const message = encodeURIComponent(`Hello! I am interested in buying "${product.name}" priced at ₹${product.price}. Is it available?`);
                const whatsappLink = `https://wa.me/${WHATSAPP_NUMBER}?text=${message}`;

                // Render Shop Card
                grid.innerHTML += `
                    <div class="product-card">
                        ${discountBadge}
                        <div class="product-img-container">
                            <img src="${product.image}" alt="${product.name}" onerror="this.src='https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?auto=format&fit=crop&w=600&q=80'">
                        </div>
                        <div class="product-info">
                            <h3 class="product-title">${product.name}</h3>
                            <div class="product-pricing">
                                <span class="current-price">₹${product.price}</span>
                                ${originalPriceHTML}
                            </div>
                            <a href="${whatsappLink}" target="_blank" class="whatsapp-btn">
                                <i class="fab fa-whatsapp" style="font-size: 1.2rem;"></i> Buy via WhatsApp
                            </a>
                        </div>
                    </div>
                `;

                // Render Admin Inventory Item
                adminList.innerHTML += `
                    <div class="admin-product-item">
                        <div class="admin-product-info">
                            <img src="${product.image}" alt="${product.name}">
                            <div>
                                <h4 style="font-size: 0.95rem; font-weight: 600;">${product.name}</h4>
                                <span style="font-size: 0.85rem; color: var(--accent);">₹${product.price}</span>
                            </div>
                        </div>
                        <button cla
