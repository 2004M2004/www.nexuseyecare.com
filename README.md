<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nexus Eye Care - AI-Powered Ophthalmology Platform</title>
    <style>
        :root {
            --color-primary: #2080a0;
            --color-primary-dark: #1a6680;
            --color-accent: #00d4ff;
            --color-bg: #0f1419;
            --color-surface: #1a2332;
            --color-text: #e8ecf1;
            --color-text-secondary: #a0aab8;
            --color-success: #10b981;
            --color-warning: #f59e0b;
            --color-error: #ef4444;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
            background-color: var(--color-bg);
            color: var(--color-text);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Navigation */
        nav {
            position: sticky;
            top: 0;
            z-index: 1000;
            background: rgba(15, 20, 25, 0.95);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(32, 128, 160, 0.2);
            padding: 1rem 2rem;
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--color-accent);
            letter-spacing: -0.5px;
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
        }

        .nav-links a {
            color: var(--color-text-secondary);
            text-decoration: none;
            font-size: 0.95rem;
            transition: color 0.3s ease;
        }

        .nav-links a:hover {
            color: var(--color-accent);
        }

        .cta-button {
            background: linear-gradient(135deg, var(--color-primary), var(--color-accent));
            color: white;
            padding: 0.75rem 1.5rem;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-size: 0.95rem;
            font-weight: 600;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .cta-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(32, 128, 160, 0.4);
        }

        /* Hero Section */
        .hero {
            padding: 6rem 2rem;
            background: linear-gradient(135deg, rgba(32, 128, 160, 0.1), rgba(0, 212, 255, 0.05));
            border-bottom: 1px solid rgba(32, 128, 160, 0.2);
            text-align: center;
        }

        .hero-container {
            max-width: 900px;
            margin: 0 auto;
        }

        .hero h1 {
            font-size: 3.5rem;
            font-weight: 800;
            margin-bottom: 1.5rem;
            background: linear-gradient(135deg, var(--color-accent), var(--color-primary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            line-height: 1.2;
        }

        .hero p {
            font-size: 1.2rem;
            color: var(--color-text-secondary);
            margin-bottom: 2rem;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
        }

        .hero-buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--color-primary), var(--color-accent));
            color: white;
            padding: 1rem 2.5rem;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: 600;
            transition: all 0.3s ease;
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 12px 30px rgba(32, 128, 160, 0.4);
        }

        .btn-secondary {
            background: transparent;
            color: var(--color-accent);
            padding: 1rem 2.5rem;
            border: 2px solid var(--color-accent);
            border-radius: 8px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: 600;
            transition: all 0.3s ease;
        }

        .btn-secondary:hover {
            background: rgba(0, 212, 255, 0.1);
        }

        /* Products Section */
        .products {
            padding: 6rem 2rem;
            background-color: var(--color-bg);
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            font-weight: 800;
            margin-bottom: 3rem;
            color: var(--color-text);
        }

        .products-grid {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }

        .product-card {
            background: linear-gradient(135deg, rgba(32, 128, 160, 0.1), rgba(26, 35, 50, 1));
            border: 1px solid rgba(32, 128, 160, 0.3);
            border-radius: 12px;
            padding: 2rem;
            transition: all 0.3s ease;
            cursor: pointer;
        }

        .product-card:hover {
            border-color: var(--color-accent);
            box-shadow: 0 12px 40px rgba(0, 212, 255, 0.15);
            transform: translateY(-5px);
        }

        .product-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .product-card h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: var(--color-accent);
        }

        .product-card p {
            color: var(--color-text-secondary);
            margin-bottom: 1.5rem;
            font-size: 0.95rem;
        }

        .product-features {
            list-style: none;
            margin-bottom: 1.5rem;
        }

        .product-features li {
            color: var(--color-text-secondary);
            font-size: 0.9rem;
            margin-bottom: 0.5rem;
            padding-left: 1.5rem;
            position: relative;
        }

        .product-features li:before {
            content: "✓";
            position: absolute;
            left: 0;
            color: var(--color-success);
            font-weight: bold;
        }

        /* Roadmap Section */
        .roadmap {
            padding: 6rem 2rem;
            background: linear-gradient(135deg, rgba(32, 128, 160, 0.05), rgba(26, 35, 50, 0.5));
            border-top: 1px solid rgba(32, 128, 160, 0.2);
        }

        .roadmap-container {
            max-width: 1000px;
            margin: 0 auto;
        }

        .roadmap-timeline {
            position: relative;
            padding: 2rem 0;
        }

        .roadmap-item {
            display: flex;
            gap: 2rem;
            margin-bottom: 2rem;
            position: relative;
        }

        .roadmap-item:not(:last-child)::before {
            content: '';
            position: absolute;
            left: 30px;
            top: 80px;
            width: 2px;
            height: 60px;
            background: linear-gradient(180deg, var(--color-primary), transparent);
        }

        .timeline-dot {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--color-primary), var(--color-accent));
            flex-shrink: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-weight: bold;
            font-size: 0.8rem;
        }

        .roadmap-content {
            flex: 1;
            background: rgba(26, 35, 50, 0.6);
            border: 1px solid rgba(32, 128, 160, 0.2);
            border-radius: 8px;
            padding: 1.5rem;
        }

        .roadmap-content h4 {
            color: var(--color-accent);
            margin-bottom: 0.5rem;
        }

        .roadmap-content p {
            color: var(--color-text-secondary);
            font-size: 0.95rem;
            margin-bottom: 0.5rem;
        }

        .phase-badge {
            display: inline-block;
            background: rgba(0, 212, 255, 0.1);
            color: var(--color-accent);
            padding: 0.4rem 0.8rem;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 600;
            border: 1px solid rgba(0, 212, 255, 0.3);
        }

        /* Stats Section */
        .stats {
            padding: 6rem 2rem;
            background-color: var(--color-bg);
        }

        .stats-grid {
            max-width: 1000px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
        }

        .stat-card {
            text-align: center;
            padding: 2rem;
            border: 1px solid rgba(32, 128, 160, 0.2);
            border-radius: 8px;
            background: rgba(32, 128, 160, 0.05);
        }

        .stat-number {
            font-size: 2.5rem;
            font-weight: 800;
            color: var(--color-accent);
            margin-bottom: 0.5rem;
        }

        .stat-label {
            color: var(--color-text-secondary);
            font-size: 0.95rem;
        }

        /* Team Section */
        .team {
            padding: 6rem 2rem;
            background: linear-gradient(135deg, rgba(32, 128, 160, 0.05), rgba(26, 35, 50, 0.5));
            border-top: 1px solid rgba(32, 128, 160, 0.2);
        }

        .team-container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .team-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .team-member {
            background: rgba(26, 35, 50, 0.6);
            border: 1px solid rgba(32, 128, 160, 0.2);
            border-radius: 8px;
            padding: 2rem;
            text-align: center;
        }

        .member-avatar {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--color-primary), var(--color-accent));
            margin: 0 auto 1rem;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
        }

        .team-member h4 {
            color: var(--color-accent);
            margin-bottom: 0.3rem;
        }

        .team-member p {
            color: var(--color-text-secondary);
            font-size: 0.9rem;
        }

        /* Footer */
        footer {
            background: rgba(15, 20, 25, 0.95);
            border-top: 1px solid rgba(32, 128, 160, 0.2);
            padding: 3rem 2rem;
            margin-top: 6rem;
        }

        .footer-container {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
            border-bottom: 1px solid rgba(32, 128, 160, 0.1);
            padding-bottom: 2rem;
        }

        .footer-section h5 {
            color: var(--color-accent);
            margin-bottom: 1rem;
        }

        .footer-section a {
            color: var(--color-text-secondary);
            text-decoration: none;
            display: block;
            margin-bottom: 0.5rem;
            transition: color 0.3s ease;
        }

        .footer-section a:hover {
            color: var(--color-accent);
        }

        .footer-bottom {
            text-align: center;
            color: var(--color-text-secondary);
            font-size: 0.9rem;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2rem;
            }

            .nav-links {
                gap: 1rem;
                font-size: 0.85rem;
            }

            .hero-buttons {
                flex-direction: column;
            }

            .btn-primary, .btn-secondary {
                width: 100%;
            }

            .roadmap-item {
                gap: 1rem;
            }
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav>
        <div class="nav-container">
            <div class="logo">NEXUS</div>
            <ul class="nav-links">
                <li><a href="#products">Products</a></li>
                <li><a href="#roadmap">Roadmap</a></li>
                <li><a href="#team">Team</a></li>
                <li><button class="cta-button">Contact</button></li>
            </ul>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-container">
            <h1>AI-Powered Ophthalmology Platform</h1>
            <p>Nexus Eye Care delivers clinical-grade AI diagnostics, surgical planning, and intelligent wearables for ophthalmologists and patients worldwide.</p>
            <div class="hero-buttons">
                <button class="btn-primary">Get Started</button>
                <button class="btn-secondary">Learn More</button>
            </div>
        </div>
    </section>

    <!-- Products Section -->
    <section class="products" id="products">
        <h2 class="section-title">Our Products</h2>
        <div class="products-grid">
            <!-- OCT Diagnostic AI -->
            <div class="product-card">
                <div class="product-icon">🔍</div>
                <h3>OCT Diagnostic AI</h3>
                <p>Automated multi-pathology detection from retinal imaging with 89% accuracy.</p>
                <ul class="product-features">
                    <li>Diabetic Macular Edema Detection</li>
                    <li>AMD & CNV Classification</li>
                    <li>Glaucoma Screening</li>
                    <li>Real-time Alerts</li>
                </ul>
                <span class="phase-badge">Phase 2-3</span>
            </div>

            <!-- IOL Calculator -->
            <div class="product-card">
                <div class="product-icon">🔬</div>
                <h3>IOL Power Calculator</h3>
                <p>AI-powered lens selection optimizing refractive outcomes for cataract surgery.</p>
                <ul class="product-features">
                    <li>Ensemble AI Methods</li>
                    <li>82% Accuracy ±0.50D</li>
                    <li>Multi-Formula Integration</li>
                    <li>Real-time Biometry</li>
                </ul>
                <span class="phase-badge">Phase 3</span>
            </div>

            <!-- ICL Vault Prediction -->
            <div class="product-card">
                <div class="product-icon">👁️</div>
                <h3>ICL Vault Prediction</h3>
                <p>Deep learning model for ICL positioning in refractive myopia correction.</p>
                <ul class="product-features">
                    <li>Vault Precision <332µm</li>
                    <li>UBM Analysis</li>
                    <li>Surgical Simulation</li>
                    <li>Risk Assessment</li>
                </ul>
                <span class="phase-badge">Phase 3 (Alpha)</span>
            </div>

            <!-- Smart Contact Lens -->
            <div class="product-card">
                <div class="product-icon">💎</div>
                <h3>Smart Contact Lens</h3>
                <p>Integrated IOP monitoring and tear-fluid biomarker detection through wearables.</p>
                <ul class="product-features">
                    <li>Continuous IOP Tracking</li>
                    <li>Biosensor Integration</li>
                    <li>AR Microdisplays</li>
                    <li>Real-time Alerts</li>
                </ul>
                <span class="phase-badge">Phase 4 (Future)</span>
            </div>

            <!-- Smart Glasses -->
            <div class="product-card">
                <div class="product-icon">👓</div>
                <h3>Smart Glasses</h3>
                <p>AI-powered visual assistance for low-vision rehabilitation and daily accessibility.</p>
                <ul class="product-features">
                    <li>Real-time Scene Description</li>
                    <li>Object Detection</li>
                    <li>Face Recognition</li>
                    <li>Navigation Assistance</li>
                </ul>
                <span class="phase-badge">Phase 4 (Concept)</span>
            </div>

            <!-- Analytics Dashboard -->
            <div class="product-card">
                <div class="product-icon">📊</div>
                <h3>Analytics Dashboard</h3>
                <p>Comprehensive clinician dashboard for patient tracking and outcomes monitoring.</p>
                <ul class="product-features">
                    <li>Real-time Diagnostics</li>
                    <li>Patient History</li>
                    <li>Outcome Tracking</li>
                    <li>HIPAA Compliant</li>
                </ul>
                <span class="phase-badge">Phase 2</span>
            </div>
        </div>
    </section>

    <!-- Roadmap Section -->
    <section class="roadmap" id="roadmap">
        <div class="roadmap-container">
            <h2 class="section-title">18-Month Roadmap</h2>
            <div class="roadmap-timeline">
                <div class="roadmap-item">
                    <div class="timeline-dot">M1</div>
                    <div class="roadmap-content">
                        <h4>Seed Funding Closed</h4>
                        <p>Secured pre-seed investment and confirmed founding team with clinical advisors.</p>
                        <span class="phase-badge">Pre-Phase 0</span>
                    </div>
                </div>

                <div class="roadmap-item">
                    <div class="timeline-dot">M1-2</div>
                    <div class="roadmap-content">
                        <h4>Clinical Partnership Agreements Signed</h4>
                        <p>Finalized partnerships with 5+ ophthalmology practices for data and validation.</p>
                        <span class="phase-badge">Phase 0</span>
                    </div>
                </div>

                <div class="roadmap-item">
                    <div class="timeline-dot">M4</div>
                    <div class="roadmap-content">
                        <h4>OCT-AI Model Trained & Validated</h4>
                        <p>Achieved 89% accuracy on 5,000+ OCT images with multi-pathology detection.</p>
                        <span class="phase-badge">Phase 1</span>
                    </div>
                </div>

                <div class="roadmap-item">
                    <div class="timeline-dot">M5</div>
                    <div class="roadmap-content">
                        <h4>Pilot Program Launches (3-5 sites)</h4>
                        <p>OCT-AI deployed at first clinical pilot sites with real-world validation.</p>
                        <span class="phase-badge">Phase 2</span>
                    </div>
                </div>

                <div class="roadmap-item">
                    <div class="timeline-dot">M7</div>
                    <div class="roadmap-content">
                        <h4>Pilot Clinical Data Complete</h4>
                        <p>250+ validated OCT studies collected with ground-truth physician annotations.</p>
                        <span class="phase-badge">Phase 2</span>
                    </div>
                </div>

                <div class="roadmap-item">
                    <div class="timeline-dot">M8</div>
                    <div class="roadmap-content">
                        <h4>510(k) Submission to FDA</h4>
                        <p>Formal regulatory submission with complete clinical validation evidence.</p>
                        <span class="phase-badge">Phase 2</span>
                    </div>
                </div>

                <div class="roadmap-item">
                    <div class="timeline-dot">M10</div>
                    <div class="roadmap-content">
                        <h4>IOL/ICL Modules Launch</h4>
                        <p>Surgical planning products enter beta testing at pilot sites.</p>
                        <span class="phase-badge">Phase 3</span>
                    </div>
                </div>

                <div class="roadmap-item">
                    <div class="timeline-dot">M11</div>
                    <div class="roadmap-content">
                        <h4>FDA 510(k) Clearance Received</h4>
                        <p>OCT-AI receives FDA approval for commercial diagnostic use.</p>
                        <span class="phase-badge">Phase 2-3 Boundary</span>
                    </div>
                </div>

                <div class="roadmap-item">
                    <div class="timeline-dot">M15</div>
                    <div class="roadmap-content">
                        <h4>Series A Funding Closed</h4>
                        <p>Raised $15-20M for commercial scale and product expansion.</p>
                        <span class="phase-badge">Phase 3</span>
                    </div>
                </div>

                <div class="roadmap-item">
                    <div class="timeline-dot">M14</div>
                    <div class="roadmap-content">
                        <h4>National Commercial Launch</h4>
                        <p>Sales team deploys products across 10-15 customer sites nationally.</p>
                        <span class="phase-badge">Phase 4</span>
                    </div>
                </div>

                <div class="roadmap-item">
                    <div class="timeline-dot">M18</div>
                    <div class="roadmap-content">
                        <h4>International CE Marking Achieved</h4>
                        <p>European regulatory approval and launch in EU markets.</p>
                        <span class="phase-badge">Phase 4</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Stats Section -->
    <section class="stats">
        <div class="stats-grid">
            <div class="stat-card">
                <div class="stat-number">89%</div>
                <div class="stat-label">OCT-AI Accuracy</div>
            </div>
            <div class="stat-card">
                <div class="stat-number">5000+</div>
                <div class="stat-label">Training Images</div>
            </div>
            <div class="stat-card">
                <div class="stat-number">3</div>
                <div class="stat-label">Pilot Sites Active</div>
            </div>
            <div class="stat-card">
                <div class="stat-number">$15-20M</div>
                <div class="stat-label">Series A Target</div>
            </div>
        </div>
    </section>

    <!-- Team Section -->
    <section class="team" id="team">
        <div class="team-container">
            <h2 class="section-title">Leadership Team</h2>
            <div class="team-grid">
                <div class="team-member">
                    <div class="member-avatar">👨‍⚕️</div>
                    <h4>Dr. Ahmed Hassan</h4>
                    <p>Founder & CEO<br><span style="font-size: 0.8rem; color: var(--color-text-secondary);">Board-certified Ophthalmologist</span></p>
                </div>
                <div class="team-member">
                    <div class="member-avatar">👨‍💻</div>
                    <h4>Karim Al-Rashid</h4>
                    <p>CTO<br><span style="font-size: 0.8rem; color: var(--color-text-secondary);">Deep Learning Engineer</span></p>
                </div>
                <div class="team-member">
                    <div class="member-avatar">👩‍📋</div>
                    <h4>Sarah Chen</h4>
                    <p>Head of Regulatory Affairs<br><span style="font-size: 0.8rem; color: var(--color-text-secondary);">FDA Compliance Expert</span></p>
                </div>
                <div class="team-member">
                    <div class="member-avatar">👩‍💼</div>
                    <h4>Layla Al-Mansouri</h4>
                    <p>VP Commercial Strategy<br><span style="font-size: 0.8rem; color: var(--color-text-secondary);">Healthcare Business Development</span></p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-container">
            <div class="footer-section">
                <h5>Product</h5>
                <a href="#products">Features</a>
                <a href="#roadmap">Roadmap</a>
                <a href="#">Pricing</a>
                <a href="#">Documentation</a>
            </div>
            <div class="footer-section">
                <h5>Company</h5>
                <a href="#">About</a>
                <a href="#">Blog</a>
                <a href="#">Careers</a>
                <a href="#">Press</a>
            </div>
            <div class="footer-section">
                <h5>Legal</h5>
                <a href="#">Privacy Policy</a>
                <a href="#">Terms of Service</a>
                <a href="#">HIPAA Compliance</a>
                <a href="#">Security</a>
            </div>
            <div class="footer-section">
                <h5>Connect</h5>
                <a href="#">LinkedIn</a>
                <a href="#">Twitter</a>
                <a href="#">GitHub</a>
                <a href="#">Email</a>
            </div>
        </div>
        <div class="footer-bottom">
            <p>&copy; 2025 Nexus Eye Care. All rights reserved. Advancing ophthalmology through AI.</p>
        </div>
    </footer>

    <script>
        // Smooth scroll behavior for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth' });
                }
            });
        });

        // Button interactions
        document.querySelectorAll('.cta-button, .btn-primary, .btn-secondary').forEach(button => {
            button.addEventListener('click', function() {
                console.log('Button clicked:', this.textContent);
            });
        });

        // Add scroll animation for product cards
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -100px 0px'
        };

        const observer = new IntersectionObserver(function(entries) {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        document.querySelectorAll('.product-card, .roadmap-item, .team-member').forEach(el => {
            el.style.opacity = '0';
            el.style.transform = 'translateY(20px)';
            el.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            observer.observe(el);
        });
    </script>
</body>
</html>
