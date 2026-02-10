<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HelpTech Luxembourg | Personal Tech Support & Digital Coaching</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;900&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-blue: #1155cc;
            --accent-green: #00ff00;
            --dark-bg: #0a0a0a;
            --dark-card: #141414;
            --text-white: #ffffff;
            --text-gray: #a0a0a0;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: var(--dark-bg);
            color: var(--text-white);
            overflow-x: hidden;
            line-height: 1.6;
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            overflow: hidden;
            background: linear-gradient(135deg, var(--dark-bg) 0%, #0d1117 100%);
        }

        .hero::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -30%;
            width: 100%;
            height: 200%;
            background: radial-gradient(circle, var(--primary-blue) 0%, transparent 70%);
            opacity: 0.15;
            animation: pulse 8s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); opacity: 0.15; }
            50% { transform: scale(1.1); opacity: 0.25; }
        }

        .hero-content {
            max-width: 1200px;
            padding: 2rem;
            z-index: 2;
            animation: fadeInUp 1s ease-out;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .hero-text {
            max-width: 600px;
        }

        .hero-image {
            position: relative;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 20px 60px rgba(17, 85, 204, 0.3);
            animation: fadeInUp 1s ease-out 0.3s backwards;
        }

        .hero-image img {
            width: 100%;
            height: auto;
            display: block;
            border-radius: 20px;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .hero h1 {
            font-size: clamp(2.5rem, 8vw, 6rem);
            font-weight: 900;
            letter-spacing: -0.03em;
            line-height: 1.1;
            margin-bottom: 1.5rem;
            background: linear-gradient(135deg, var(--text-white) 0%, var(--primary-blue) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero .subtitle {
            font-size: clamp(1.2rem, 3vw, 1.8rem);
            color: var(--text-gray);
            margin-bottom: 3rem;
            max-width: 700px;
            font-weight: 300;
            animation: fadeInUp 1s ease-out 0.2s backwards;
        }

        .accent-text {
            color: var(--accent-green);
            font-weight: 600;
        }

        .cta-buttons {
            display: flex;
            gap: 1.5rem;
            flex-wrap: wrap;
            animation: fadeInUp 1s ease-out 0.4s backwards;
        }

        .btn {
            padding: 1.2rem 2.5rem;
            font-size: 1.1rem;
            font-weight: 600;
            border: none;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            text-decoration: none;
            display: inline-block;
            border-radius: 8px;
            font-family: 'Inter', sans-serif;
        }

        .btn-primary {
            background: var(--primary-blue);
            color: var(--text-white);
            box-shadow: 0 10px 40px rgba(17, 85, 204, 0.3);
        }

        .btn-primary:hover {
            background: #0d44a8;
            transform: translateY(-2px);
            box-shadow: 0 15px 50px rgba(17, 85, 204, 0.4);
        }

        .btn-secondary {
            background: transparent;
            color: var(--text-white);
            border: 2px solid var(--text-white);
        }

        .btn-secondary:hover {
            background: var(--text-white);
            color: var(--dark-bg);
            transform: translateY(-2px);
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 1.5rem 3rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            background: rgba(10, 10, 10, 0.8);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 900;
            color: var(--text-white);
            text-decoration: none;
            letter-spacing: -0.02em;
        }

        .logo span {
            color: var(--accent-green);
        }

        .nav-links {
            display: flex;
            gap: 2.5rem;
            list-style: none;
        }

        .nav-links a {
            color: var(--text-gray);
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
            font-size: 0.95rem;
        }

        .nav-links a:hover {
            color: var(--accent-green);
        }

        /* Services Section */
        .services {
            padding: 8rem 2rem;
            max-width: 1400px;
            margin: 0 auto;
        }

        .section-title {
            font-size: clamp(2.5rem, 6vw, 4.5rem);
            font-weight: 900;
            margin-bottom: 1rem;
            letter-spacing: -0.02em;
        }

        .section-subtitle {
            font-size: 1.3rem;
            color: var(--text-gray);
            margin-bottom: 4rem;
            max-width: 600px;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .service-card {
            background: var(--dark-card);
            padding: 3rem 2.5rem;
            border-radius: 16px;
            border: 1px solid rgba(255, 255, 255, 0.05);
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            overflow: hidden;
        }

        .service-card-image {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 12px;
            margin-bottom: 2rem;
            opacity: 0.9;
        }

        .service-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 4px;
            background: linear-gradient(90deg, var(--primary-blue), var(--accent-green));
            transform: scaleX(0);
            transform-origin: left;
            transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .service-card:hover::before {
            transform: scaleX(1);
        }

        .service-card:hover {
            transform: translateY(-8px);
            border-color: rgba(17, 85, 204, 0.3);
            box-shadow: 0 20px 60px rgba(17, 85, 204, 0.2);
        }

        .service-icon {
            font-size: 3rem;
            margin-bottom: 1.5rem;
            display: inline-block;
        }

        .service-card h3 {
            font-size: 1.6rem;
            margin-bottom: 1rem;
            font-weight: 700;
        }

        .service-card p {
            color: var(--text-gray);
            line-height: 1.8;
            font-size: 1rem;
        }

        .service-card ul {
            list-style: none;
            margin-top: 1.5rem;
            padding-left: 0;
        }

        .service-card ul li {
            padding: 0.5rem 0;
            color: var(--text-gray);
            position: relative;
            padding-left: 1.5rem;
        }

        .service-card ul li::before {
            content: '→';
            position: absolute;
            left: 0;
            color: var(--accent-green);
            font-weight: bold;
        }

        /* Pricing Section */
        .pricing {
            padding: 8rem 2rem;
            background: linear-gradient(135deg, #0a0a0a 0%, #0d1117 100%);
        }

        .pricing-container {
            max-width: 1400px;
            margin: 0 auto;
        }

        .pricing-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2.5rem;
            margin-top: 4rem;
        }

        .pricing-card {
            background: var(--dark-card);
            padding: 3rem 2.5rem;
            border-radius: 16px;
            border: 2px solid rgba(255, 255, 255, 0.05);
            position: relative;
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .pricing-card.featured {
            border-color: var(--primary-blue);
            box-shadow: 0 20px 60px rgba(17, 85, 204, 0.3);
        }

        .pricing-card.featured::after {
            content: 'POPULAR';
            position: absolute;
            top: -15px;
            right: 30px;
            background: var(--accent-green);
            color: var(--dark-bg);
            padding: 0.5rem 1.5rem;
            border-radius: 20px;
            font-size: 0.75rem;
            font-weight: 700;
            letter-spacing: 0.1em;
        }

        .pricing-card:hover {
            transform: translateY(-8px);
            border-color: var(--primary-blue);
        }

        .pricing-card h3 {
            font-size: 1.8rem;
            margin-bottom: 0.5rem;
            font-weight: 700;
        }

        .pricing-card .price {
            font-size: 3.5rem;
            font-weight: 900;
            color: var(--primary-blue);
            margin: 1.5rem 0;
            line-height: 1;
        }

        .pricing-card .price span {
            font-size: 1.2rem;
            color: var(--text-gray);
            font-weight: 400;
        }

        .pricing-card ul {
            list-style: none;
            margin: 2rem 0;
        }

        .pricing-card ul li {
            padding: 0.8rem 0;
            color: var(--text-gray);
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }

        .pricing-card ul li:last-child {
            border-bottom: none;
        }

        /* Contact Section */
        .contact {
            padding: 8rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .contact-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            margin-top: 3rem;
        }

        .contact-info {
            display: flex;
            flex-direction: column;
            gap: 2rem;
        }

        .contact-item {
            display: flex;
            align-items: flex-start;
            gap: 1.5rem;
        }

        .contact-item-icon {
            font-size: 2rem;
            color: var(--accent-green);
        }

        .contact-item h3 {
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
            font-weight: 600;
        }

        .contact-item p {
            color: var(--text-gray);
        }

        .contact-form {
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 0.5rem;
        }

        .form-group label {
            font-size: 0.9rem;
            font-weight: 600;
            color: var(--text-gray);
        }

        .form-group input,
        .form-group textarea {
            padding: 1rem;
            background: var(--dark-card);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 8px;
            color: var(--text-white);
            font-family: 'Inter', sans-serif;
            font-size: 1rem;
            transition: all 0.3s;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary-blue);
            box-shadow: 0 0 0 3px rgba(17, 85, 204, 0.1);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 150px;
        }

        /* Footer */
        footer {
            background: var(--dark-card);
            padding: 3rem 2rem;
            text-align: center;
            border-top: 1px solid rgba(255, 255, 255, 0.05);
        }

        footer p {
            color: var(--text-gray);
        }

        /* Animations */
        @keyframes slideInLeft {
            from {
                opacity: 0;
                transform: translateX(-50px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        .service-card {
            animation: slideInLeft 0.6s ease-out backwards;
        }

        .service-card:nth-child(1) { animation-delay: 0.1s; }
        .service-card:nth-child(2) { animation-delay: 0.2s; }
        .service-card:nth-child(3) { animation-delay: 0.3s; }

        /* Responsive */
        @media (max-width: 768px) {
            nav {
                padding: 1rem 1.5rem;
            }

            .nav-links {
                display: none;
            }

            .hero-content {
                padding: 1rem;
                grid-template-columns: 1fr;
                gap: 2rem;
            }

            .hero-image {
                order: -1;
            }

            .cta-buttons {
                flex-direction: column;
            }

            .contact-content {
                grid-template-columns: 1fr;
            }

            .services, .pricing, .contact {
                padding: 4rem 1rem;
            }
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav>
        <a href="#" class="logo">Help<span>Tech</span></a>
        <ul class="nav-links">
            <li><a href="#services">Services</a></li>
            <li><a href="#pricing">Pricing</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-content">
            <div class="hero-text">
                <h1>Technology Made Simple</h1>
                <p class="subtitle">Personal tech support and digital coaching for everyone in Luxembourg. From emails to AI, we'll help you <span class="accent-text">master the digital world</span> with confidence.</p>
                <div class="cta-buttons">
                    <a href="#contact" class="btn btn-primary">Get Started</a>
                    <a href="#services" class="btn btn-secondary">Our Services</a>
                </div>
            </div>
            <div class="hero-image">
                <!-- REPLACE THIS IMAGE: Upload your hero-image.jpg to the same folder as this HTML file -->
                <img src="https://images.unsplash.com/photo-1609619385002-f40f2a13a46c?w=800&h=600&fit=crop" alt="Tech instructor helping seniors with laptop">
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <h2 class="section-title">How We Help</h2>
        <p class="section-subtitle">Patient, personalized guidance for all your tech needs — online or in-person.</p>
        
        <div class="services-grid">
            <div class="service-card">
                <img src="https://images.unsplash.com/photo-1559839734-2b71ea197ec2?w=600&h=400&fit=crop" alt="Senior using smartphone" class="service-card-image">
                <div class="service-icon">📱</div>
                <h3>Essential Tech Support</h3>
                <p>Master the basics with confidence</p>
                <ul>
                    <li>Phone & laptop setup</li>
                    <li>Email with attachments</li>
                    <li>FaceTime & WhatsApp calls</li>
                    <li>Photo sharing & management</li>
                    <li>Internet connection help</li>
                </ul>
            </div>

            <div class="service-card">
                <img src="https://images.unsplash.com/photo-1516714819001-8ee7a13b71d7?w=600&h=400&fit=crop" alt="Senior using laptop for online services" class="service-card-image">
                <div class="service-icon">🇱🇺</div>
                <h3>guichet.lu Navigation</h3>
                <p>Luxembourg's digital services made easy</p>
                <ul>
                    <li>Finding important documents</li>
                    <li>Administrative task guidance</li>
                    <li>Step-by-step walkthroughs</li>
                    <li>Form completion help</li>
                    <li>Account management</li>
                </ul>
            </div>

            <div class="service-card">
                <img src="https://images.unsplash.com/photo-1609619385002-f40f2a13a46c?w=600&h=400&fit=crop" alt="Person learning new technology" class="service-card-image">
                <div class="service-icon">🤖</div>
                <h3>AI & Productivity Coaching</h3>
                <p>Work smarter with modern tools</p>
                <ul>
                    <li>AI tools training (ChatGPT & more)</li>
                    <li>Workflow automation</li>
                    <li>Time-saving strategies</li>
                    <li>Personalized solutions</li>
                    <li>Ongoing support</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Pricing Section -->
    <section class="pricing" id="pricing">
        <div class="pricing-container">
            <h2 class="section-title">Simple, Fair Pricing</h2>
            <p class="section-subtitle">Choose the package that fits your needs</p>
            
            <div class="pricing-grid">
                <div class="pricing-card">
                    <h3>Hourly Support</h3>
                    <div class="price">€45<span>/hour</span></div>
                    <ul>
                        <li>Perfect for quick fixes</li>
                        <li>One-on-one assistance</li>
                        <li>Online or in-person</li>
                        <li>Pay as you go</li>
                    </ul>
                    <a href="#contact" class="btn btn-primary" style="width: 100%; text-align: center; margin-top: 2rem;">Book Session</a>
                </div>

                <div class="pricing-card featured">
                    <h3>Digital Confidence</h3>
                    <div class="price">€350<span>/10 hours</span></div>
                    <ul>
                        <li>Comprehensive training</li>
                        <li>Phone & computer mastery</li>
                        <li>guichet.lu support</li>
                        <li>Email help between sessions</li>
                        <li>Save €100</li>
                    </ul>
                    <a href="#contact" class="btn btn-primary" style="width: 100%; text-align: center; margin-top: 2rem;">Get Started</a>
                </div>

                <div class="pricing-card">
                    <h3>AI Coaching</h3>
                    <div class="price">€500<span>/8 sessions</span></div>
                    <ul>
                        <li>Master AI productivity tools</li>
                        <li>Custom workflow solutions</li>
                        <li>Professional development</li>
                        <li>Ongoing email support</li>
                        <li>Save €110</li>
                    </ul>
                    <a href="#contact" class="btn btn-primary" style="width: 100%; text-align: center; margin-top: 2rem;">Transform Your Work</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <h2 class="section-title">Let's Get Started</h2>
        <p class="section-subtitle">Free 15-minute consultation to understand your needs</p>
        
        <div class="contact-content">
            <div class="contact-info">
                <div class="contact-item">
                    <div class="contact-item-icon">📞</div>
                    <div>
                        <h3>Call Us</h3>
                        <p>+352 XX XX XX XX</p>
                        <p style="margin-top: 0.5rem; font-size: 0.9rem;">Mon-Fri, 9AM-6PM</p>
                    </div>
                </div>

                <div class="contact-item">
                    <div class="contact-item-icon">✉️</div>
                    <div>
                        <h3>Email</h3>
                        <p><a href="/cdn-cgi/l/email-protection" class="__cf_email__" data-cfemail="39515c55555679515c55494d5c5a5117554c">[email&#160;protected]</a></p>
                        <p style="margin-top: 0.5rem; font-size: 0.9rem;">We respond within 24 hours</p>
                    </div>
                </div>

                <div class="contact-item">
                    <div class="contact-item-icon">💬</div>
                    <div>
                        <h3>WhatsApp</h3>
                        <p>+352 XX XX XX XX</p>
                        <p style="margin-top: 0.5rem; font-size: 0.9rem;">Quick questions welcome</p>
                    </div>
                </div>

                <div class="contact-item">
                    <div class="contact-item-icon">📍</div>
                    <div>
                        <h3>Location</h3>
                        <p>Luxembourg City</p>
                        <p style="margin-top: 0.5rem; font-size: 0.9rem;">Serving all of Luxembourg</p>
                    </div>
                </div>
            </div>

            <form class="contact-form">
                <div class="form-group">
                    <label for="name">Your Name</label>
                    <input type="text" id="name" name="name" required>
                </div>

                <div class="form-group">
                    <label for="email">Email Address</label>
                    <input type="email" id="email" name="email" required>
                </div>

                <div class="form-group">
                    <label for="phone">Phone Number</label>
                    <input type="tel" id="phone" name="phone">
                </div>

                <div class="form-group">
                    <label for="message">How Can We Help?</label>
                    <textarea id="message" name="message" required></textarea>
                </div>

                <button type="submit" class="btn btn-primary" style="width: 100%;">Send Message</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 HelpTech Luxembourg. Making technology accessible for everyone.</p>
        <p style="margin-top: 1rem; font-size: 0.9rem;">Serving Luxembourg with patience, care, and expertise.</p>
    </footer>

    <script data-cfasync="false" src="/cdn-cgi/scripts/5c5dd728/cloudflare-static/email-decode.min.js"></script><script data-cfasync="false" src="/cdn-cgi/scripts/5c5dd728/cloudflare-static/email-decode.min.js"></script><script>
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
