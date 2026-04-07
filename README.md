<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WebSphere | Future-Ready Web Solutions</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;700&display=swap" rel="stylesheet">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Inter', sans-serif; background-color: #f9f9f9; color: #1a1a1a; line-height: 1.6; overflow-x: hidden; }
        nav { padding: 20px 50px; display: flex; justify-content: space-between; align-items: center; background: #fff; position: sticky; top: 0; z-index: 1000; box-shadow: 0 2px 10px rgba(0,0,0,0.05); }
        .logo { font-weight: 700; font-size: 1.5rem; display: flex; align-items: center; gap: 10px; }
        .nav-links a { margin-left: 20px; text-decoration: none; color: #555; font-size: 0.9rem; font-weight: 500; }
        header { height: 80vh; display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center; padding: 0 20px; background: linear-gradient(to bottom, #fff, #f0f0f0); }
        header h1 { font-size: 3.5rem; font-weight: 700; margin-bottom: 15px; letter-spacing: -2px; }
        header p { font-size: 1.2rem; color: #666; max-width: 600px; margin-bottom: 30px; }
        .btn { padding: 12px 30px; background: #000; color: #fff; text-decoration: none; border-radius: 5px; font-weight: 500; transition: 0.3s; }
        .btn:hover { background: #333; }
        .section { padding: 80px 50px; }
        .section-title { font-size: 2.2rem; margin-bottom: 50px; text-align: center; font-weight: 700; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 30px; max-width: 1200px; margin: 0 auto; }
        .card { background: #fff; padding: 40px; border: 1px solid #eee; border-radius: 15px; transition: 0.4s; position: relative; }
        .card:hover { transform: translateY(-10px); box-shadow: 0 20px 40px rgba(0,0,0,0.05); border-color: #000; }
        .skill-container { max-width: 700px; margin: 0 auto; }
        .skill-bar { margin-bottom: 25px; }
        .bar-bg { background: #eee; height: 10px; border-radius: 10px; margin-top: 8px; overflow: hidden; }
        .bar-fill { background: #000; height: 100%; border-radius: 10px; width: 0; transition: 2s ease-out; }
        footer { background: #fff; padding: 60px 50px; border-top: 1px solid #eee; display: flex; justify-content: space-between; flex-wrap: wrap; align-items: center; }
        #contactForm input, #contactForm textarea { padding: 15px; border-radius: 8px; border: 1px solid #333; background: #111; color: #fff; width: 100%; margin-bottom: 15px; }
        .whatsapp-btn { position: fixed; bottom: 20px; right: 20px; background: #25D366; width: 60px; height: 60px; border-radius: 50%; display: flex; align-items: center; justify-content: center; box-shadow: 0 4px 15px rgba(0,0,0,0.2); z-index: 1000; transition: 0.3s; }
        .whatsapp-btn:hover { transform: scale(1.1); }
        @media (max-width: 768px) { header h1 { font-size: 2.5rem; } nav { padding: 20px; } .section { padding: 50px 20px; } }
    </style>
</head>
<body>

    <nav>
        <div class="logo">
            <svg width="35" height="35" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
                <circle cx="50" cy="50" r="45" stroke="black" stroke-width="4"/>
                <circle cx="50" cy="50" r="15" fill="black"/>
                <path d="M20 20 L80 80 M80 20 L20 80" stroke="black" stroke-width="2"/>
            </svg>
            <span>WEBSPHERE</span>
        </div>
        <div class="nav-links">
            <a href="#about">About</a>
            <a href="#services">Services</a>
            <a href="#work">Work</a>
            <a href="#contact">Contact</a>
        </div>
    </nav>

    <header>
        <h1>Building Digital Ecosystems.</h1>
        <p>Modern web identities and Python-driven solutions for the next generation of students and businesses in Jharkhand.</p>
        <a href="#work" class="btn">View My Projects</a>
    </header>

    <section id="about" class="section">
        <h2 class="section-title">Computer Science & Innovation</h2>
        <div style="max-width: 800px; margin: 0 auto; text-align: center;">
            <p>I am a CS student based in Jharkhand, building <strong>WebSphere</strong> to bridge the gap between technology and local communities. From Python automation to sleek web interfaces, I focus on minimalist design and high performance.</p>
        </div>
    </section>

    <section id="services" class="section" style="background: #f1f1f1;">
        <h2 class="section-title">What WebSphere Does</h2>
        <div class="grid">
            <div class="card">
                <h3>Web Development</h3>
                <p>Clean, responsive layouts that work perfectly on all devices.</p>
            </div>
            <div class="card">
                <h3>Python Solutions</h3>
                <p>Developing tools for data management and task automation.</p>
            </div>
            <div class="card">
                <h3>Networking</h3>
                <p>Fundamental setup and troubleshooting for small digital infrastructures.</p>
            </div>
        </div>
    </section>

    <section id="work" class="section">
        <h2 class="section-title">Featured Projects</h2>
        <div class="grid">
            <div class="card">
                <div style="background: #f0f0f0; height: 180px; margin-bottom: 20px; border-radius: 10px; display: flex; align-items: center; justify-content: center; color: #aaa;">Project Screenshot</div>
                <h3>S.D. Public School</h3>
                <p>A concept website designed to digitalize school management in Giridih.</p>
            </div>
            <div class="card">
                <div style="background: #f0f0f0; height: 180px; margin-bottom: 20px; border-radius: 10px; display: flex; align-items: center; justify-content: center; color: #aaa;">Code Mockup</div>
                <h3>Python Data Manager</h3>
                <p>Using advanced dictionaries and file handling for secure storage.</p>
            </div>
        </div>
    </section>

    <section class="section" style="background: #fafafa;">
        <h2 class="section-title">Technical Expertise</h2>
        <div class="skill-container">
            <div class="skill-bar">
                <div style="display: flex; justify-content: space-between;"><span>Python Programming</span><span>85%</span></div>
                <div class="bar-bg"><div class="bar-fill" style="width: 85%;"></div></div>
            </div>
            <div class="skill-bar">
                <div style="display: flex; justify-content: space-between;"><span>Web Development</span><span>90%</span></div>
                <div class="bar-bg"><div class="bar-fill" style="width: 90%;"></div></div>
            </div>
            <div class="skill-bar">
                <div style="display: flex; justify-content: space-between;"><span>UI/UX Design</span><span>80%</span></div>
                <div class="bar-bg"><div class="bar-fill" style="width: 80%;"></div></div>
            </div>
        </div>
    </section>

    <section id="contact" class="section" style="background: #000; color: #fff;">
        <h2 class="section-title" style="color: #fff;">Connect With WebSphere</h2>
        <div style="max-width: 600px; margin: 0 auto;">
            <form id="contactForm">
                <input type="text" placeholder="Your Name" required>
                <input type="email" placeholder="Your Email" required>
                <textarea placeholder="Your Message" rows="5" required></textarea>
                <button type="submit" class="btn" style="background: #fff; color: #000; width: 100%;">Send Message</button>
            </form>
            <p id="msg" style="display:none; color: #25D366; text-align: center; margin-top: 20px;">Message Sent Successfully!</p>
        </div>
    </section>

    <footer>
        <div>
            <div class="logo">WEBSPHERE</div>
            <p style="color: #888; font-size: 0.9rem;">Empowering Jharkhand's Digital Future.</p>
        </div>
        <div class="nav-links">
            <a href="#">GitHub</a>
            <a href="#">LinkedIn</a>
        </div>
    </footer>

    <a href="https://wa.me/91XXXXXXXXXX" class="whatsapp-btn" target="_blank">
        <svg width="30" height="30" fill="white" viewBox="0 0 24 24"><path d="M.057 24l1.687-6.163c-1.041-1.804-1.588-3.849-1.588-5.946 0-6.556 5.332-11.888 11.888-11.888 3.176 0 6.161 1.237 8.404 3.48s3.481 5.229 3.481 8.404c0 6.557-5.331 11.888-11.887 11.888-2.008 0-3.98-.507-5.732-1.47l-6.253 1.695zm6.138-3.414l.366.216c1.399.831 3.013 1.27 4.673 1.27 4.89 0 8.867-3.977 8.867-8.867 0-2.368-.922-4.595-2.595-6.268s-3.9-2.596-6.272-2.596c-4.89 0-8.867 3.977-8.867 8.867 0 1.771.526 3.498 1.521 5.004l.237.357-1.002 3.658 3.745-.941z"/></svg>
    </a>

    <script>
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({ behavior: 'smooth' });
            });
        });

        const form = document.getElementById('contactForm');
        form.addEventListener('submit', (e) => {
            e.preventDefault();
            form.style.display = 'none';
            document.getElementById('msg').style.display = 'block';
        });
    </script>
</body>
</html>
