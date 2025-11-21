
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>G-H TECH CEO Portfolio | Digital Solutions Hub</title>
     <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    
    
    <style>
        
/* Define the colors for Dark Mode as default */
        :root {
            --color-bg-primary: #121212; /* Very Dark Background */
            --color-bg-secondary: #1e1e1e; /* Card/Navbar Background */
            --color-text-primary: #f0f0f0; /* White/Light Text */
            --color-text-secondary: #aaa; /* Gray Subdued Text */
            --color-accent: #6c63ff; /* Your key brand color (Modern Purple/Blue) */
            --color-accent-hover: #8d85ff;
        }
    
    
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--color-bg-primary);
            color: var(--color-text-primary);
            line-height: 1.6;
            transition: background-color 0.3s, color 0.3s;
        }

        /* Base Link Styling */
        a {
            color: var(--color-accent);
            text-decoration: none;
            transition: color 0.3s;
        }

        a:hover {
            color: var(--color-accent-hover);
        }

        /* GLOBAL LAYOUT & UTILITIES */
        .section {
            padding: 80px 5%;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            margin-bottom: 50px;
            font-size: 2.5rem;
            color: var(--color-accent);
        }

        /* HEADER & NAVIGATION */
        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 5%;
            background-color: var(--color-bg-secondary);
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.5);
        }

        .navbar .logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--color-accent);
        }

        .navbar nav a {
            color: var(--color-text-primary);
            margin-left: 25px;
            font-weight: 500;
            padding: 0.5rem 0;
        }
        
        /* Theme Toggle Button */
        .theme-toggle-btn {
            background: none;
            border: none;
            cursor: pointer;
            font-size: 1.2rem;
            margin-left: 15px;
            color: var(--color-text-primary);
        }

        /* HOME/HERO SECTION STYLING */
        .hero {
            min-height: 80vh;
            display: flex;
            align-items: center;
            gap: 60px;
            padding-top: 100px;
        }

        .hero .content {
            max-width: 60%;
        }

        .hero .section-tag {
            color: var(--color-accent);
            font-weight: bold;
            letter-spacing: 2px;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 10px;
        }

        .hero h2 {
            font-size: 1.5rem;
            color: var(--color-text-secondary);
            margin-bottom: 25px;
            font-weight: 300;
        }

        .hero .bio {
            margin-bottom: 30px;
            max-width: 90%;
        }

        .profile-card {
            /* Placeholder for your image/logo */
            min-width: 300px; 
            height: 300px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--color-accent-hover), var(--color-accent));
            box-shadow: 0 0 30px rgba(108, 99, 255, 0.6); /* Subtle glow */
            display: flex; 
            align-items: center;
            justify-content: center;
            color: var(--color-bg-primary);
            font-size: 1.5rem;
            text-align: center;
            font-weight: bold;
            text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.4);
        }

        /* BUTTON STYLING */
        .btn {
            padding: 12px 25px;
            border: none;
            cursor: pointer;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
            transition: background-color 0.3s, transform 0.2s;
            margin-right: 15px; 
            display: inline-flex;
            align-items: center;
            gap: 8px;
        }

        .btn.primary {
            background-color: var(--color-accent);
            color: var(--color-text-primary);
        }

        .btn.secondary {
            background-color: transparent;
            border: 2px solid var(--color-accent);
            color: var(--color-accent);
        }

        .btn:hover {
            transform: translateY(-2px);
        }

        /* SKILLS SECTION */
        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
            text-align: center;
        }

        .skill-card {
            background-color: var(--color-bg-secondary);
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
            border-top: 4px solid var(--color-accent); 
            transition: transform 0.3s, background-color 0.3s;
        }

        .skill-card:hover {
            transform: translateY(-5px);
            background-color: #252525;
        }

        .skill-card h3 {
            margin-top: 10px;
        }

        .skill-icon {
            font-size: 2.5rem;
            color: var(--color-accent);
        }

        /* PROJECTS SECTION */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .project-card {
            background-color: var(--color-bg-secondary);
            border-radius: 8px;
            overflow: hidden; /* Ensures image fits card shape */
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
            transition: transform 0.3s;
        }
        
        .project-card:hover {
            transform: scale(1.02);
        }

        .project-card img {
            width: 100%;
            height: 200px;
            object-fit: cover; /* Ensures image covers the area without distortion */
        }

        .project-card h3 {
            color: var(--color-accent);
            padding: 15px 15px 5px;
        }

        .project-card p {
            padding: 0 15px 15px;
            color: var(--color-text-secondary);
        }

        .btn.project-btn {
            margin: 0 15px 15px;
            background-color: transparent;
            border: 1px solid var(--color-accent);
            padding: 8px 15px;
            font-size: 0.9rem;
            display: inline-block; /* Fix for positioning */
        }


        /* CONTACT SECTION */
        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1.5fr; 
            gap: 50px;
            align-items: start;
            background-color: var(--color-bg-secondary);
            padding: 40px;
            border-radius: 8px;
        }

        .contact-info h3, .contact-form h3 {
            color: var(--color-accent);
            margin-bottom: 25px;
            font-size: 1.8rem;
        }

        .contact-info p {
            margin-bottom: 15px;
            font-size: 1.1rem;
        }

        .social-links {
            margin-top: 30px;
        }

        .social-links a {
            margin-right: 20px;
            color: var(--color-text-primary);
        }

        .social-links a:hover {
            color: var(--color-accent);
        }

        .contact-form input, .contact-form textarea {
            width: 100%;
            padding: 15px;
            margin-bottom: 20px;
            border: 1px solid #444;
            border-radius: 5px;
            background-color: #2a2a2a;
            color: var(--color-text-primary);
            font-size: 1rem;
        }

        .contact-form textarea {
            resize: vertical;
        }


        /* FOOTER */
        footer {
            text-align: center;
            padding: 25px;
            background-color: var(--color-bg-secondary);
            border-top: 1px solid #333;
            color: var(--color-text-secondary);
        }

        /* MEDIA QUERIES (RESPONSIVENESS) */
        @media (max-width: 900px) {
            .hero {
                flex-direction: column;
                text-align: center;
            }

            .hero .content {
                max-width: 100%;
            }

            .profile-card {
                margin-top: 40px;
            }

            .contact-grid {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 600px) {
            .navbar {
                flex-direction: column;
                align-items: flex-start;
            }
            
            .navbar nav {
                margin-top: 10px;
            }

            .navbar nav a {
                margin-left: 0;
                margin-right: 15px;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .cta-group {
                display: flex;
                flex-direction: column;
                gap: 10px;
            }
        }
    </style>
</head>
<body>

    <header class="navbar">
        <div class="logo">G-H TECH</div>
        <nav>
            <a href="#home">Home</a>
            <a href="#skills">Skills</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
            <button id="theme-toggle" class="theme-toggle-btn">🌙</button> 
        </nav>
    </header>

    <main>
        <section id="home" class="hero">
            <div class="content">
                <p class="section-tag">Portfolio</p>
                <h1>Hi, I'm Abdulrahman Salisu Galadima CEO at (G-H TECH) Galadima Home of Technology</h1>
                <h2>Web Developer | Project Consultant | Graphic Designer | Mobile App Developer</h2>
                <p class="bio">
                    Galadima Home of Technology is a modern digital solutions hub dedicated to providing innovative, reliable, and efficient technology services. We specialize in creating high-quality websites, software products, mobile applications, and professional graphic designs. With a strong passion for problem-solving and digital transformation, G-H TECH delivers services that help individuals, startups, and businesses grow in today’s technology-driven world.
                </p>
                <div class="cta-group">
                    <a href="#contact" class="btn primary">Get in Touch</a>
                    <a href="#" download class="btn secondary">
                        <i class="fas fa-download"></i> Download CV
                    </a>
                </div>
            </div>
            <div class="profile-card">
                <img src=" content://media/external/downloads/1000055356 " alt="G-H TECH Logo" style="width: 100%; height: 100%; border-radius: 50%; object-fit: cover;">
            </div>
        </section>

        <section id="skills" class="section">
            <h2 class="section-title">🛠️ Our Core Skills</h2>
            <div class="skills-grid">
                <div class="skill-card">
                    <i class="fab fa-html5 skill-icon"></i><h3>Frontend</h3>
                    <p>HTML, CSS, JavaScript, and advanced library integration like React.js.</p>
                </div>
                <div class="skill-card">
                    <i class="fas fa-server skill-icon"></i><h3>Backend / Full-Stack</h3>
                    <p>Building robust server-side logic and database solutions with **Node.js** and **MongoDB**.</p>
                </div>
                <div class="skill-card">
                    <i class="fas fa-mobile-alt skill-icon"></i><h3>Mobile App Development</h3>
                    <p>Cross-platform application development using **React Native** (React Netib).</p>
                </div>
                <div class="skill-card">
                    <i class="fas fa-drafting-compass skill-icon"></i><h3>Design & Consultation</h3>
                    <p>**UI/UX Graphic Design** and professional **Project Consultancy** & Digital Support.</p>
                </div>
            </div>
        </section>

        <section id="projects" class="section">
            <h2 class="section-title">💼 Featured Projects</h2>
            <div class="projects-grid">
                <div class="project-card">
                    <img src=" content://media/external/downloads/1000055633 " alt="G-H TECH E-Commerce Platform">
                    <h3>G-H TECH E-Commerce Platform</h3>
                    <p>A modern online shopping platform built with React.js and MongoDB. Includes secure checkout, user accounts, and mobile-friendly design.</p>
                    <a href="#" class="btn project-btn">View Project</a>
                </div>
                <div class="project-card">
                    <img src=" content://media/external/downloads/1000055746 " alt="Smart School Management System">
                    <h3>Smart School Management System</h3>
                    <p>A comprehensive school portal that manages students, teachers, attendance, fees, exams, and communication. Built for schools wanting to go fully digital.</p>
                    <a href="#" class="btn project-btn">View Project</a>
                </div>
                <div class="project-card">
                    <img src=" content://media/external/downloads/1000055727 " alt="Mobile Banking Mini-App">
                    <h3>Mobile Banking Mini-App</h3>
                    <p>A React Native mobile app that allows users to send money, buy airtime, view transactions, and manage accounts securely.</p>
                    <a href="#" class="btn project-btn">View Project</a>
                </div>
                <div class="project-card">
                    <img src=" content://media/external/downloads/1000044308 " alt="SUG Election Portal">
                    <h3>Online Voting Portal (SUG Election)</h3>
                    <p>A secure and reliable platform for student union (SUG) presidential elections (Olline voting for SUG ELECTION PORTAL).</p>
                    <a href="#" class="btn project-btn">View Project</a>
                </div>
                 <div class="project-card">
                    <img src=" content://media/external/downloads/1000055728 " alt="Digital Graphic Branding Pack">
                    <h3>Digital Graphic Branding Pack</h3>
                    <p>A professional branding package including logos, flyers, banners, posters, and social media templates.</p>
                    <a href="#" class="btn project-btn">View Project</a>
                </div>
            </div>
        </section>

        <section id="contact" class="section">
            <h2 class="section-title">🤝 Get In Touch</h2>
            <div class="contact-grid">
                <div class="contact-info">
                    <h3>Contact Information</h3>
                    <p><i class="fas fa-map-marker-alt"></i> **Location:** No. 115 Galadima Road, Tukur Tukur, Zaria, Kaduna State, Nigeria</p>
                    <p><i class="fas fa-envelope"></i> **Email:** abdulrahmansgaladima404@gmail.com</p>
                    <p><i class="fas fa-phone"></i> **Phone/WhatsApp:** 09067087865</p>
                    <div class="social-links">
                        <a href="  https://www.linkedin.com/in/abdulrahman-s-galadima-aa0ba2396?trk=contact-info" target="_blank"><i class="fab fa-linkedin fa-2x"></i></a>
                        <a href=" https://www.facebook.com/profile.php?id=61569961392210 " target="_blank"><i class="fab fa-facebook fa-2x"></i></a>
                        <a href=" https://github.com/jdjdjjfjjjs " target="_blank"><i class="fab fa-github fa-2x"></i></a>
                    </div>
                </div>
                <form class="contact-form">
                    <h3>Send a Message</h3>
                    <input type="text" name="name" placeholder="Name" required>
                    <input type="email" name="email" placeholder="Email" required>
                    <textarea name="message" rows="6" placeholder="Message" required></textarea>
                    <button type="submit" class="btn primary">Send Message</button>
                </form>
            </div>
        </section>
    </main>

    <footer>
        <p>© 2025 G-H TECH. All Rights Reserved.</p>
    </footer>

</body>
</html>
