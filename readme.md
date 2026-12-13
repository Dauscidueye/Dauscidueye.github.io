<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>DATAFLOW | My E-Portfolio</title>

<meta name="description" content="My Computer Science and Data Engineering learning journey.">

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&display=swap');

:root {
    --blue: #3678F6;
    --dark-blue: #173B78;
    --light-blue: #EAF2FF;
    --cyan: #48C9D5;
    --ink: #172B4D;
    --grey: #728198;
    --white: #FFFFFF;
    --bg: #F8FAFF;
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
    font-family: 'DM Sans', sans-serif;
    background: var(--white);
    color: var(--ink);
    overflow-x: hidden;
}

a {
    text-decoration: none;
}

/* NAVIGATION */

nav {
    height: 85px;
    padding: 0 9%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px solid #EDF1F8;
    background: rgba(255,255,255,.95);
}

.logo {
    font-size: 21px;
    font-weight: 800;
    letter-spacing: -1px;
    color: var(--ink);
}

.logo span {
    color: var(--blue);
}

.nav-links {
    display: flex;
    gap: 32px;
}

.nav-links a {
    color: var(--grey);
    font-size: 12px;
    font-weight: 600;
    transition: .3s;
}

.nav-links a:hover {
    color: var(--blue);
}

.nav-button {
    background: var(--blue);
    color: white;
    padding: 12px 20px;
    border-radius: 7px;
    font-size: 12px;
    font-weight: 600;
}

/* HERO SECTION */

.hero {
    min-height: 680px;
    padding: 75px 9%;
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    gap: 35px;
    background:
        radial-gradient(circle at 85% 45%,
        #EAF2FF 0%, transparent 40%),
        white;
    overflow: hidden;
}

.hero-content {
    max-width: 560px;
    animation: appear 1s ease;
}

.eyebrow {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    background: var(--light-blue);
    color: var(--blue);
    padding: 10px 15px;
    border-radius: 30px;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 1.5px;
    margin-bottom: 28px;
}

.eyebrow-dot {
    width: 7px;
    height: 7px;
    background: var(--cyan);
    border-radius: 50%;
}

h1 {
    font-size: clamp(43px, 5.5vw, 72px);
    line-height: 1.13;
    letter-spacing: -3px;
    font-weight: 800;
    margin-bottom: 25px;
}

h1 span {
    color: var(--blue);
}

.hero-description {
    color: var(--grey);
    font-size: 15px;
    line-height: 1.9;
    max-width: 460px;
    margin-bottom: 32px;
}

.hero-buttons {
    display: flex;
    align-items: center;
    gap: 22px;
}

.primary-btn {
    display: inline-block;
    padding: 15px 24px;
    background: var(--blue);
    color: white;
    border-radius: 7px;
    font-size: 12px;
    font-weight: 700;
    box-shadow: 0 8px 20px #3678F633;
    transition: .3s;
}

.primary-btn:hover {
    background: var(--dark-blue);
    transform: translateY(-3px);
}

.secondary-btn {
    color: var(--ink);
    font-size: 12px;
    font-weight: 700;
}

.hero-caption {
    margin-top: 55px;
    font-size: 10px;
    color: #98A5B8;
    letter-spacing: 2px;
}

/* DATA FLOW ILLUSTRATION */

.visual {
    position: relative;
    display: flex;
    justify-content: center;
    align-items: center;
    min-width: 0;
}

.visual svg {
    width: 100%;
    max-width: 510px;
    overflow: visible;
}

.flow-line {
    fill: none;
    stroke: #3678F6;
    stroke-width: 3;
    stroke-linecap: round;
    stroke-dasharray: 8 10;
    animation: flow 12s linear infinite;
}

.soft-line {
    fill: none;
    stroke: #B9D6FF;
    stroke-width: 2;
}

.node {
    fill: white;
    stroke: #3678F6;
    stroke-width: 3;
}

.node-dot {
    fill: #48C9D5;
}

@keyframes flow {
    to {
        stroke-dashoffset: -180;
    }
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* GENERAL SECTIONS */

.section {
    padding: 100px 9%;
}

.section-label {
    color: var(--blue);
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 2px;
    margin-bottom: 15px;
}

.section-title {
    font-size: clamp(30px, 4vw, 43px);
    letter-spacing: -1.5px;
    margin-bottom: 20px;
}

.section-text {
    color: var(--grey);
    line-height: 1.9;
    font-size: 14px;
    max-width: 650px;
}

/* ABOUT */

.about {
    background: var(--bg);
}

.about-card {
    margin-top: 35px;
    background: white;
    border: 1px solid #E9EFF8;
    border-radius: 15px;
    padding: 35px;
    max-width: 800px;
}

.about-card p {
    color: var(--grey);
    line-height: 1.9;
    font-size: 14px;
}

/* DATA ENGINEERING */

.pipeline {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 15px;
    margin-top: 45px;
}

.pipeline-card {
    background: #F5F8FF;
    border: 1px solid #E6EDFA;
    border-radius: 12px;
    padding: 22px 14px;
    text-align: center;
    transition: .3s;
}

.pipeline-card:hover {
    transform: translateY(-5px);
    border-color: var(--blue);
}

.pipeline-number {
    color: var(--blue);
    font-size: 12px;
    font-weight: 800;
}

.pipeline-card h3 {
    font-size: 13px;
    margin: 14px 0 8px;
}

.pipeline-card p {
    font-size: 11px;
    line-height: 1.6;
    color: var(--grey);
}

/* PROJECTS */

.projects {
    background: var(--bg);
}

.project-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
    margin-top: 35px;
}

.project-card {
    background: white;
    padding: 28px;
    border-radius: 13px;
    border: 1px solid #E9EFF8;
    transition: .3s;
}

.project-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 12px 30px #173B7810;
}

.project-card h3 {
    font-size: 17px;
    margin-bottom: 12px;
}

.project-card p {
    color: var(--grey);
    font-size: 13px;
    line-height: 1.8;
}

.project-tag {
    display: inline-block;
    margin-top: 18px;
    color: var(--blue);
    background: var(--light-blue);
    padding: 7px 11px;
    border-radius: 20px;
    font-size: 10px;
    font-weight: 700;
}

/* CONTACT */

.contact {
    text-align: center;
    background: white;
}

.contact .section-text {
    margin: 0 auto 30px;
}

/* FOOTER */

footer {
    padding: 28px 9%;
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 15px;
    border-top: 1px solid #E9EFF8;
    color: #94A1B2;
    font-size: 11px;
}

/* RESPONSIVE */

@media(max-width: 850px) {
    .hero {
        grid-template-columns: 1fr;
        text-align: center;
        padding: 65px 7%;
    }

    .hero-description {
        margin-left: auto;
        margin-right: auto;
    }

    .hero-buttons {
        justify-content: center;
    }

    .visual svg {
        max-width: 430px;
    }

    .hero-caption {
        margin-top: 20px;
    }

    .pipeline {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media(max-width: 600px) {
    nav {
        height: auto;
        padding: 20px 5%;
        flex-wrap: wrap;
        gap: 18px;
    }

    .nav-links {
        order: 3;
        width: 100%;
        justify-content: space-between;
        gap: 8px;
    }

    .nav-links a {
        font-size: 10px;
    }

    .nav-button {
        font-size: 10px;
        padding: 10px 13px;
    }

    .hero {
        padding: 55px 7%;
    }

    h1 {
        letter-spacing: -2px;
    }

    .section {
        padding: 75px 7%;
    }

    .pipeline {
        grid-template-columns: 1fr;
    }

    .project-grid {
        grid-template-columns: 1fr;
    }

    .about-card {
        padding: 24px;
    }

    footer {
        justify-content: center;
        text-align: center;
    }
}
</style>
</head>

<body>

<!-- NAVIGATION -->

<nav>
    <a href="#home" class="logo">
        DATA<span>FLOW.</span>
    </a>

    <div class="nav-links">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#data">Data Engineering</a>
        <a href="#projects">Projects</a>
    </div>

    <a href="#contact" class="nav-button">
        Contact Me →
    </a>
</nav>


<!-- HOMEPAGE -->

<section class="hero" id="home">

    <div class="hero-content">

        <div class="eyebrow">
            <span class="eyebrow-dot"></span>
            COMPUTER SCIENCE STUDENT
        </div>

        <h1>
            Transforming<br>
            Data Into<br>
            <span>Possibilities.</span>
        </h1>

        <p class="hero-description">
            Welcome to my digital portfolio.

            Discover my journey into the world of
            Data Engineering, where technology,
            creativity and information come together
            to create meaningful insights.
        </p>

        <div class="hero-buttons">
            <a href="#about" class="primary-btn">
                EXPLORE MY JOURNEY →
            </a>

            <a href="#projects" class="secondary-btn">
                View Projects ↗
            </a>
        </div>

        <p class="hero-caption">
            DATA · TECHNOLOGY · INNOVATION
        </p>

    </div>


    <!-- FLOWING DATA ILLUSTRATION -->

    <div class="visual">

        <svg viewBox="0 0 500 430"
             xmlns="http://www.w3.org/2000/svg">

            <!-- Background circles -->

            <circle cx="250" cy="210" r="170"
                fill="#F0F6FF"/>

            <circle cx="250" cy="210" r="125"
                fill="#E5F1FF"/>

            <!-- Data flow paths -->

            <path class="soft-line"
                d="M30 210 C110 210 100 90 190 90
                S320 300 470 120"/>

            <path class="flow-line"
                d="M30 210 C110 210 100 90 190 90
                S320 300 470 120"/>

            <path class="flow-line"
                d="M30 320 C120 320 140 210 250 210
                S350 90 470 280"/>

            <path class="soft-line"
                d="M30 320 C120 320 140 210 250 210
                S350 90 470 280"/>

            <path class="flow-line"
                d="M80 70 C160 70 150 160 250 210
                S340 350 420 350"/>

            <!-- Main data nodes -->

            <circle class="node" cx="190" cy="90" r="15"/>
            <circle class="node-dot" cx="190" cy="90" r="5"/>

            <circle class="node" cx="250" cy="210" r="23"/>
            <circle class="node-dot" cx="250" cy="210" r="8"/>

            <circle class="node" cx="350" cy="285" r="16"/>
            <circle class="node-dot" cx="350" cy="285" r="5"/>

            <circle class="node" cx="80" cy="70" r="11"/>
            <circle class="node-dot" cx="80" cy="70" r="4"/>

            <circle class="node" cx="420" cy="350" r="12"/>
            <circle class="node-dot" cx="420" cy="350" r="4"/>

            <!-- Small data points -->

            <circle cx="110" cy="210" r="5" fill="#48C9D5"/>
            <circle cx="400" cy="145" r="5" fill="#48C9D5"/>
            <circle cx="150" cy="320" r="5" fill="#3678F6"/>
            <circle cx="470" cy="120" r="5" fill="#3678F6"/>

            <!-- Database icon -->

            <ellipse cx="250" cy="185" rx="25" ry="9"
                fill="#3678F6"/>

            <path d="M225 185 V235
                C225 247 275 247 275 235 V185"
                fill="#3678F6"/>

            <path d="M225 210
                C225 222 275 222 275 210"
                fill="none" stroke="white" stroke-width="2"/>

            <ellipse cx="250" cy="235" rx="25" ry="9"
                fill="#3678F6"/>

            <path d="M225 185
                C225 197 275 197 275 185"
                fill="none" stroke="#B8D3FF" stroke-width="2"/>

            <!-- Floating decorative dots -->

            <circle cx="120" cy="130" r="4" fill="#FFB86C"/>
            <circle cx="380" cy="80" r="5" fill="#48C9D5"/>
            <circle cx="390" cy="220" r="4" fill="#A88BEB"/>

        </svg>

    </div>

</section>


<!-- ABOUT ME -->

<section class="section" id="about">

    <p class="section-label">01 / ABOUT ME</p>

    <h2 class="section-title">
        A Little About Me.
    </h2>

    <p class="section-text">
        I am a Computer Science student at Universiti
        Teknologi Malaysia (UTM), passionate about
        learning how technology works and how data
        can be transformed into useful information.

        This portfolio documents my academic journey,
        technical development, projects and experiences.
    </p>

    <div class="about-card">
        <p>
            My goal is to continuously improve my
            technical knowledge, develop problem-solving
            skills and explore the exciting field of
            Data Engineering.
        </p>
    </div>

</section>


<!-- DATA ENGINEERING -->

<section class="section" id="data">

    <p class="section-label">02 / MY INTEREST</p>

    <h2 class="section-title">
        Understanding Data Engineering.
    </h2>

    <p class="section-text">
        Data Engineering involves building systems
        that collect, store, process and deliver data
        so that it can be used effectively.
    </p>

    <div class="pipeline">

        <div class="pipeline-card">
            <span class="pipeline-number">01</span>
            <h3>Generation</h3>
            <p>Data is created from different sources.</p>
        </div>

        <div class="pipeline-card">
            <span class="pipeline-number">02</span>
            <h3>Ingestion</h3>
            <p>Data is collected and transferred.</p>
        </div>

        <div class="pipeline-card">
            <span class="pipeline-number">03</span>
            <h3>Storage</h3>
            <p>Data is organised and stored.</p>
        </div>

        <div class="pipeline-card">
            <span class="pipeline-number">04</span>
            <h3>Transformation</h3>
            <p>Data is cleaned and processed.</p>
        </div>

        <div class="pipeline-card">
            <span class="pipeline-number">05</span>
            <h3>Serving</h3>
            <p>Data is delivered for analysis.</p>
        </div>

    </div>

</section>


<!-- PROJECTS -->

<section class="section projects" id="projects">

    <p class="section-label">03 / MY WORK</p>

    <h2 class="section-title">
        Projects & Learning.
    </h2>

    <p class="section-text">
        A collection of my academic work,
        assignments and practical experiences.
    </p>

    <div class="project-grid">

        <div class="project-card">
            <h3>Project 01 — [Project Name]</h3>
            <p>
                Add a description of your university
                project, the problem you solved and
                the technologies you used.
            </p>
            <span class="project-tag">COMPUTER SCIENCE</span>
        </div>

        <div class="project-card">
            <h3>Project 02 — [Project Name]</h3>
            <p>
                Add details about your programming,
                data or other technical assignments.
            </p>
            <span class="project-tag">DATA & TECHNOLOGY</span>
        </div>

    </div>

</section>


<!-- CONTACT -->

<section class="section contact" id="contact">

    <p class="section-label">04 / GET IN TOUCH</p>

    <h2 class="section-title">
        Let's Connect.
    </h2>

    <p class="section-text">
        Thank you for exploring my e-Portfolio.
        Feel free to connect with me.
    </p>

    <!-- Replace with your actual email -->
    <a href="mailto:your-email@example.com"
       class="primary-btn">
        CONTACT ME →
    </a>

</section>


<!-- FOOTER -->

<footer>
    <p>© 2026 DATAFLOW · MY E-PORTFOLIO</p>
    <p>UNIVERSITI TEKNOLOGI MALAYSIA</p>
</footer>

</body>
</html>
