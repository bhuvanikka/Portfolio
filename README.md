# portfolio
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfolio</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { 
            font-family: 'Poppins', sans-serif; 
            background: linear-gradient(135deg, #f8fafc 0%, #e2e8f0 100%); 
            color: #2d3748; 
            line-height: 1.7; 
            overflow-x: hidden;
        }
        
        .navbar {
            position: fixed; top: 0; width: 100%; background: rgba(255,255,255,0.95); 
            backdrop-filter: blur(20px); box-shadow: 0 4px 30px rgba(0,0,0,0.1); 
            z-index: 1000; padding: 1rem 5%;
        }
        .nav-container {
            max-width: 1400px; margin: 0 auto; display: flex; justify-content: space-between; align-items: center;
        }
        .logo { font-size: 1.8rem; font-weight: 700; color: #d97706; } /* LIGHT BROWN */
        .nav-menu { display: flex; list-style: none; gap: 2rem; }
        .nav-menu a { color: #4a5568; text-decoration: none; font-weight: 500; transition: color 0.3s; }
        .nav-menu a:hover { color: #d97706; } /* LIGHT BROWN */
        .hamburger { display: none; flex-direction: column; cursor: pointer; }
        .hamburger span { width: 25px; height: 3px; background: #4a5568; margin: 3px 0; }

        .hero { 
            min-height: 100vh; display: flex; align-items: center; padding: 120px 5% 80px; 
            max-width: 1400px; margin: 0 auto; 
        }
        .hero-content { flex: 1; }
        .hero-image { flex: 1; text-align: center; }
        .hero-image img { 
            width: 300px; height: 300px; border-radius: 50%; 
            border: 6px solid rgba(217, 119, 6, 0.3); /* LIGHT BROWN BORDER */
            box-shadow: 0 20px 60px rgba(0,0,0,0.2);
        }
        
        .hero-title { 
            font-size: 4rem; font-weight: 700; color: #2d3748; margin-bottom: 1rem; 
            opacity: 1;
        }
        .name-animate {
            display: inline-block; opacity: 0; transform: translateY(30px); 
            background: linear-gradient(135deg, #d97706 0%, #b45309 100%); /* LIGHT BROWN GRADIENT */
            -webkit-background-clip: text; -webkit-text-fill-color: transparent;
            animation: slideInUp 1s ease 0.5s forwards;
        }
        .role-animate {
            font-size: 2rem; color: #d97706; font-weight: 500; margin: 1rem 0 2rem; /* LIGHT BROWN */
            opacity: 0; transform: translateY(30px); animation: slideInUp 1s ease 1.5s forwards;
        }
        @keyframes slideInUp {
            to { opacity: 1; transform: translateY(0); }
        }
        
        .social-links { 
            display: flex; gap: 1rem; margin-top: 2rem; 
        }
        .social-links a { 
            width: 50px; height: 50px; 
            background: linear-gradient(135deg, #d97706 0%, #b45309 100%); /* LIGHT BROWN */
            border-radius: 50%; display: flex; align-items: center; justify-content: center; 
            color: white; font-size: 1.2rem; transition: all 0.3s;
            box-shadow: 0 5px 15px rgba(217, 119, 6, 0.3);
        }
        .social-links a:hover { 
            transform: translateY(-5px) scale(1.1); 
            box-shadow: 0 10px 25px rgba(217, 119, 6, 0.4);
        }

        .section { padding: 100px 5%; max-width: 1400px; margin: 0 auto; text-align: center; }
        .section-title { 
            font-size: 3rem; margin-bottom: 3rem; color: #2d3748; 
            background: linear-gradient(135deg, #d97706 0%, #b45309 100%); /* LIGHT BROWN */
            -webkit-background-clip: text; -webkit-text-fill-color: transparent;
            font-weight: 700;
        }
        .grid { 
            display: grid; 
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr)); 
            gap: 2.5rem; 
            margin-top: 3rem; 
        }
        .card { 
            background: rgba(255,255,255,0.95); 
            padding: 2.5rem 2rem; 
            border-radius: 20px; 
            box-shadow: 0 15px 40px rgba(0,0,0,0.08);
            transition: all 0.3s ease;
            border: 2px solid rgba(217, 119, 6, 0.15); /* LIGHT BROWN BORDER */
            backdrop-filter: blur(10px);
            text-align: left;
        }
        .card:hover { 
            transform: translateY(-10px); 
            box-shadow: 0 25px 60px rgba(0,0,0,0.15);
            border-color: rgba(217, 119, 6, 0.3);
        }
        .card h3 { 
            color: #2d3748; 
            font-size: 1.6rem; 
            margin-bottom: 1rem; 
            display: flex; 
            align-items: center; 
            gap: 10px;
        }
        .card p { 
            color: #4a5568; 
            font-size: 1.1rem; 
            line-height: 1.7;
        }
        .skills-list { 
            display: flex; 
            flex-wrap: wrap; 
            gap: 8px; 
            margin-top: 1rem;
        }
        .skill-tag {
            background: rgba(217, 119, 6, 0.1);
            color: #d97706;
            padding: 6px 14px;
            border-radius: 20px;
            font-size: 0.9rem;
            font-weight: 500;
        }

        .about-text {
            font-size: 1.25rem;
            max-width: 900px;
            margin: 0 auto 3rem;
            color: #4a5568;
            line-height: 1.8;
        }
        .highlight {
            color: #d97706;
            font-weight: 600;
        }

        @media (max-width: 768px) {
            .hamburger { display: flex; }
            .nav-menu { 
                position: fixed; left: -100%; top: 80px; width: 100%; 
                background: white; flex-direction: column; padding: 2rem; 
                transition: 0.3s; box-shadow: 0 10px 30px rgba(0,0,0,0.1); 
            }
            .nav-menu.active { left: 0; }
            .hero { flex-direction: column; text-align: center; padding-top: 140px; }
            .hero-title { font-size: 2.8rem; }
            .name-animate { font-size: inherit !important; }
            .role-animate { font-size: 1.6rem; }
            .grid { grid-template-columns: 1fr; gap: 1.5rem; }
        }
    </style>
</head>
<body>
    <nav class="navbar">
        <div class="nav-container">
            <div class="logo">BHUVANIKKA'S PORTFOLIO</div>
            <ul class="nav-menu" id="nav-menu">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#skills">Skills</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#certifications">Certifications</a></li>
                <li><a href="#education">Education</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            <div class="hamburger" onclick="toggleMenu()">
                <span></span><span></span><span></span>
            </div>
        </div>
    </nav>

    <section id="home" class="hero">
        <div class="hero-content">
            <h1 class="hero-title">Hi, I'm <span class="name-animate">Bhuvanikka</span></h1>
            <h2 class="role-animate">Full Stack Developer</h2>
            <div class="social-links">
                <a href="https://linkedin.com" target="_blank"><i class="fab fa-linkedin"></i></a>
                <a href="https://github.com" target="_blank"><i class="fab fa-github"></i></a>
            </div>
        </div>
        <div class="hero-image">
            <img src="bhuvi1.jpeg" alt="Bhuvanikka">
        </div>
    </section>

    <section id="about" class="section">
        <h1 class="section-title">About Me</h1>
        <p class="about-text">
            Passionate <span class="highlight">Computer Science</span> student from 
            <span class="highlight">Chettinad College of Engineering & Technology, Karur</span> 
            with <span class="highlight">8.5 CGPA</span>. I specialize in crafting 
            <span class="highlight">responsive web applications</span> using modern technologies 
            and exploring <span class="highlight">AI solutions</span> for real-world challenges.
        </p>
    </section>

    <section id="skills" class="section" style="background: rgba(217, 119, 6, 0.03);">
        <h1 class="section-title">Technical Skills</h1>
        <div class="grid">
            <div class="card">
                <h3><i class="fas fa-desktop"></i> Frontend Development</h3>
                <div class="skills-list">
                    <span class="skill-tag">HTML5</span>
                    <span class="skill-tag">CSS3</span>
                    <span class="skill-tag">JavaScript</span>
                    <span class="skill-tag">React</span>
                </div>
            </div>
            <div class="card">
                <h3><i class="fas fa-server"></i> Backend Development</h3>
                <div class="skills-list">
                    <span class="skill-tag">PHP</span>
                    <span class="skill-tag">Node.js</span>
                    <span class="skill-tag">MongoDB</span>
                    <span class="skill-tag">MySQL</span>
                </div>
            </div>
            <div class="card">
                <h3><i class="fas fa-code"></i> Programming Languages</h3>
                <div class="skills-list">
                    <span class="skill-tag">C</span>
                    <span class="skill-tag">C++</span>
                    <span class="skill-tag">Java</span>
                    <span class="skill-tag">Python</span>
                </div>
            </div>
        </div>
    </section>

    <section id="projects" class="section">
        <h1 class="section-title">Featured Projects</h1>
        <div class="grid">
            <div class="card">
                <h3><i class="fas fa-leaf"></i> Ayursutra Panchakarma</h3>
                <p>
                    <strong>Digital healthcare platform</strong> for Ayurvedic medicine patients. 
                    Features user authentication, appointment scheduling, doctor profiles, 
                    and medicine inventory management system.
                </p>
            </div>
            <div class="card">
                <h3><i class="fas fa-tint"></i> Vehicle Assistance System</h3>
                <p>
                    <strong>Emergency application</strong> Designed an intelligent vehicle assistance system that helps users monitor vehicle details, maintenance schedules, fuel usage, and emergency support. The system provides timely service reminders and improves vehicle management through a user-friendly interface.
                </p>
            </div>
        </div>
    </section>
    <!-- Certifications Section -->
<section id="certifications" class="section" style="background: rgba(217, 119, 6, 0.03);">
    <h1 class="section-title">Certifications</h1>

    <div class="grid">

        <!-- MongoDB -->
        <div class="card">
            <h3><i class="fas fa-database"></i> MongoDB Aggregation</h3>
            <p><strong>MongoDB University</strong></p>
            <p>Completed a certification on MongoDB Aggregation Framework, covering data filtering, grouping, sorting, pipeline operations, and performance optimization for NoSQL databases.</p>

            <div class="skills-list">
                <span class="skill-tag">MongoDB</span>
                <span class="skill-tag">NoSQL</span>
                <span class="skill-tag">Database Queries</span>
            </div>
        </div>

        <!-- Power BI -->
        <div class="card">
            <h3><i class="fas fa-chart-bar"></i> Power BI for Business Applications</h3>
            <p><strong>Microsoft Power BI</strong></p>
            <p>Learned to create interactive dashboards, visualize business data, build reports, and analyze data using Power BI tools.</p>

            <div class="skills-list">
                <span class="skill-tag">Power BI</span>
                <span class="skill-tag">Data Visualization</span>
                <span class="skill-tag">Business Analytics</span>
            
            </div>
        </div>

        <!-- Claude AI -->
        <div class="card">
            <h3><i class="fas fa-robot"></i> Claude AI 101</h3>
            <p><strong>Anthropic Learning Platform</strong></p>
            <p>Completed introductory training on Claude AI, covering prompt engineering, AI-assisted workflows, content generation, and productivity enhancement using generative AI.</p>

            <div class="skills-list">
                <span class="skill-tag">Claude AI</span>
                <span class="skill-tag">Generative AI</span>
            </div>
        </div>

    </div>
</section>

    <section id="education" class="section" style="background: rgba(217, 119, 6, 0.03);">
        <h1 class="section-title">Education</h1>
        <div class="grid">
            <div class="card" style="max-width: 700px; margin: 0 auto;">
                <h3><i class="fas fa-graduation-cap"></i> Chettinad College of Engineering & Technology</h3>
                <p><strong>B.E. Computer Science & Engineering</strong></p>
                <p><strong>📅 2023 - Present | CGPA: 8.5/10</strong></p>
                <p style="margin-top: 1.5rem; font-size: 1.1rem; color: #d97706;">
                    Full Stack Developer | AI Enthusiast | Competitive Programmer
                </p>
            </div>
        </div>
    </section>

    <section id="contact" class="section">
        <h1 class="section-title">Get In Touch</h1>
        <div class="grid">
            <div class="card">
                <i class="fas fa-envelope" style="font-size: 2.5rem; color: #d97706; margin-bottom: 1.5rem; display: block;"></i>
                <h3>bhuvanikka5@gmail.com</h3>
                <p style="color: #6b7280;">Click to send email</p>
            </div>
            <div class="card">
                <i class="fas fa-phone" style="font-size: 2.5rem; color: #d97706; margin-bottom: 1.5rem; display: block;"></i>
                <h3>+91 8610785970</h3>
                <p style="color: #6b7280;">Available for calls</p>
            </div>
        </div>
    </section>

    <script>
        function toggleMenu() {
            document.getElementById('nav-menu').classList.toggle('active');
        }
        document.querySelectorAll('a[href^="#"]').forEach(a => {
            a.addEventListener('click', e => {
                e.preventDefault();
                document.querySelector(a.getAttribute('href')).scrollIntoView({behavior: 'smooth'});
                if(window.innerWidth <= 768) toggleMenu();
            });
        });
    </script>
</body>
</html>
