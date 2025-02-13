<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Abhishek Suruse - Portfolio</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }

        body {
            background-color: #f5f5f5;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        /* Navigation */
        nav {
            background: #fff;
            padding: 20px 0;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, #6366f1, #8b5cf6);
            color: white;
            padding: 100px 0;
            text-align: center;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 20px;
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 30px;
        }

        /* Skills Section */
        .skills {
            padding: 80px 0;
            background: white;
        }

        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .skill-item {
            text-align: center;
            padding: 20px;
            background: #f8f9fa;
            border-radius: 10px;
            transition: transform 0.3s ease;
        }

        .skill-item:hover {
            transform: translateY(-5px);
        }

        /* Projects Section */
        .projects {
            padding: 80px 0;
        }

        .project-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .project-card {
            background: white;
            border-radius: 10px;
            padding: 20px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        /* Contact Section */
        .contact {
            background: #1a1a1a;
            color: white;
            padding: 80px 0;
            text-align: center;
        }

        .btn {
            display: inline-block;
            padding: 12px 30px;
            background: #6366f1;
            color: white;
            text-decoration: none;
            border-radius: 25px;
            margin: 10px;
            transition: background 0.3s ease;
        }

        .btn:hover {
            background: #4f46e5;
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2rem;
            }
            
            .skills-grid {
                grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            }
        }
    </style>
</head>
<body>
    <nav>
        <div class="container">
            <h2>Abhishek Suruse</h2>
        </div>
    </nav>

    <section class="hero">
        <div class="container">
            <h1>Hi, I'm Abhishek Suruse</h1>
            <p>Passionate Frontend Developer | PHP | JavaScript | React Learner</p>
            <div class="skills-list">
                <span class="btn">Web Design</span>
                <span class="btn">JavaScript</span>
                <span class="btn">PHP</span>
                <span class="btn">React</span>
            </div>
        </div>
    </section>

    <section class="skills">
        <div class="container">
            <h2>Technical Skills</h2>
            <div class="skills-grid">
                <div class="skill-item">
                    <i class="fab fa-html5 fa-3x"></i>
                    <h3>HTML5</h3>
                </div>
                <div class="skill-item">
                    <i class="fab fa-css3-alt fa-3x"></i>
                    <h3>CSS3</h3>
                </div>
                <div class="skill-item">
                    <i class="fab fa-js-square fa-3x"></i>
                    <h3>JavaScript</h3>
                </div>
                <div class="skill-item">
                    <i class="fab fa-react fa-3x"></i>
                    <h3>React</h3>
                </div>
                <div class="skill-item">
                    <i class="fab fa-php fa-3x"></i>
                    <h3>PHP</h3>
                </div>
                <div class="skill-item">
                    <i class="fas fa-database fa-3x"></i>
                    <h3>MySQL</h3>
                </div>
            </div>
        </div>
    </section>

    <section class="projects">
        <div class="container">
            <h2>Projects</h2>
            <div class="project-grid">
                <div class="project-card">
                    <h3>Project 1</h3>
                    <p>E-commerce Website using PHP/MySQL</p>
                    <div class="tech-stack">
                        <span class="btn">PHP</span>
                        <span class="btn">MySQL</span>
                    </div>
                    <a href="#" class="btn">GitHub</a>
                    <a href="#" class="btn">Live Demo</a>
                </div>
                <!-- Add more project cards -->
            </div>
        </div>
    </section>

    <section class="contact">
        <div class="container">
            <h2>Get In Touch</h2>
            <p>Have a question or want to work together?</p>
            <a href="mailto:abhisheksuruse@gmail.com" class="btn">Send Email</a>
            <div class="resume-download">
                <a href="#" class="btn">Download Resume</a>
                <a href="file:///D:/Updated_resume.pdf" class="btn">View Certificates</a>
            </div>
        </div>
    </section>
</body>
</html>

