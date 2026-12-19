
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Aimal Khan | Edge AI Engineer</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

    <style>
        :root {
            --bg: #050816;
            --card: #10172b;
            --blue: #38bdf8;
            --purple: #a78bfa;
            --white: #f8fafc;
            --muted: #94a3b8;
            --border: rgba(148,163,184,.15);
        }

        * {
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            margin: 0;
            background: var(--bg);
            color: var(--white);
            font-family: 'Space Grotesk', sans-serif;
            overflow-x: hidden;
        }

        a {
            text-decoration: none;
        }

        section {
            scroll-margin-top: 90px;
        }

        /* NAVIGATION */

        .navbar {
            background: rgba(5,8,22,.85);
            backdrop-filter: blur(18px);
            border-bottom: 1px solid var(--border);
            padding: 16px 0;
        }

        .navbar-brand {
            color: var(--white);
            font-weight: 700;
            font-size: 1.8rem;
        }

        .navbar-brand span {
            color: var(--blue);
        }

        .nav-link {
            color: var(--muted);
            margin: 0 8px;
            transition: .3s;
        }

        .nav-link:hover,
        .nav-link.active {
            color: var(--blue);
        }

        /* HERO */

        .hero {
            position: relative;
            min-height: 95vh;
            display: flex;
            align-items: center;
            padding: 130px 0 70px;
            overflow: hidden;
            background:
                radial-gradient(circle at 75% 40%,
                rgba(99,102,241,.18), transparent 40%),
                radial-gradient(circle at 10% 20%,
                rgba(56,189,248,.08), transparent 35%);
        }

        .hero::before {
            content: "";
            position: absolute;
            inset: 0;
            background-image:
                linear-gradient(rgba(56,189,248,.035) 1px, transparent 1px),
                linear-gradient(90deg, rgba(56,189,248,.035) 1px, transparent 1px);
            background-size: 45px 45px;
            pointer-events: none;
        }

        .hero .container {
            position: relative;
            z-index: 2;
        }

        .availability {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            padding: 8px 16px;
            border: 1px solid rgba(34,197,94,.3);
            border-radius: 50px;
            color: #86efac;
            background: rgba(34,197,94,.07);
            font-size: .85rem;
        }

        .status-dot {
            width: 9px;
            height: 9px;
            background: #4ade80;
            border-radius: 50%;
            animation: pulse 1.8s infinite;
        }

        .hero h1 {
            font-size: clamp(3.5rem, 7vw, 6rem);
            font-weight: 700;
            letter-spacing: -5px;
            line-height: 1;
            margin: 24px 0;
        }

        .gradient-text {
            background: linear-gradient(100deg, #38bdf8, #818cf8, #c084fc);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .role {
            font-size: clamp(1.2rem, 2.5vw, 1.8rem);
            font-weight: 600;
            color: var(--blue);
            min-height: 45px;
        }

        .cursor {
            animation: blink .8s infinite;
        }

        .hero-description {
            color: var(--muted);
            font-size: 1.05rem;
            line-height: 1.8;
            max-width: 570px;
        }

        .primary-btn {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background: linear-gradient(110deg, #38bdf8, #818cf8);
            color: #050816;
            font-weight: 700;
            padding: 13px 25px;
            border-radius: 12px;
            transition: .3s;
        }

        .primary-btn:hover {
            color: #050816;
            transform: translateY(-4px);
            box-shadow: 0 10px 35px rgba(56,189,248,.3);
        }

        .outline-btn {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            color: var(--white);
            border: 1px solid var(--border);
            border-radius: 12px;
            padding: 13px 25px;
            transition: .3s;
        }

        .outline-btn:hover {
            border-color: var(--blue);
            color: var(--blue);
            transform: translateY(-4px);
        }

        .socials {
            display: flex;
            gap: 12px;
            margin-top: 28px;
        }

        .socials a {
            width: 42px;
            height: 42px;
            display: grid;
            place-items: center;
            border: 1px solid var(--border);
            border-radius: 12px;
            color: var(--muted);
            font-size: 1.2rem;
            transition: .3s;
        }

        .socials a:hover {
            color: var(--blue);
            border-color: var(--blue);
            transform: translateY(-4px);
        }

        /* ANIMATED DEVELOPER */

        .developer-scene {
            position: relative;
            width: 100%;
            max-width: 550px;
            margin: auto;
        }

        .scene-glow {
            position: absolute;
            width: 75%;
            height: 75%;
            top: 10%;
            left: 12%;
            background: radial-gradient(circle,
                rgba(99,102,241,.3), transparent 70%);
            filter: blur(25px);
            animation: glow 4s ease-in-out infinite;
        }

        .developer-svg {
            position: relative;
            width: 100%;
            overflow: visible;
            animation: float 5s ease-in-out infinite;
        }

        .head {
            transform-origin: 245px 160px;
            animation: headMove 3s ease-in-out infinite;
        }

        .hand-left {
            animation: typingLeft .35s ease-in-out infinite alternate;
        }

        .hand-right {
            animation: typingRight .28s ease-in-out infinite alternate;
        }

        .screen-code {
            animation: codeGlow 2s ease-in-out infinite;
        }

        .float-icon {
            position: absolute;
            display: grid;
            place-items: center;
            width: 56px;
            height: 56px;
            border-radius: 16px;
            background: rgba(16,23,43,.85);
            border: 1px solid rgba(56,189,248,.3);
            box-shadow: 0 0 25px rgba(56,189,248,.12);
            color: var(--blue);
            font-size: 1.6rem;
            animation: float 4s ease-in-out infinite;
        }

        .icon-ai {
            top: 8%;
            left: 4%;
            color: var(--purple);
        }

        .icon-cloud {
            top: 12%;
            right: 2%;
            animation-delay: 1s;
        }

        .icon-code {
            bottom: 12%;
            left: 0;
            animation-delay: 2s;
        }

        .icon-iot {
            bottom: 15%;
            right: 0;
            color: var(--purple);
            animation-delay: 1.5s;
        }

        /* SECTIONS */

        .section {
            padding: 80px 0;
        }

        .section-label {
            color: var(--blue);
            font-size: .8rem;
            font-weight: 700;
            letter-spacing: 3px;
            text-transform: uppercase;
            margin-bottom: 10px;
        }

        .section-heading {
            font-size: clamp(2rem, 4vw, 3rem);
            font-weight: 700;
            letter-spacing: -1.5px;
            margin-bottom: 30px;
        }

        .glass-card {
            position: relative;
            background: linear-gradient(145deg,
                rgba(20,29,51,.95), rgba(10,16,32,.95));
            border: 1px solid var(--border);
            border-radius: 22px;
            padding: 26px;
            height: 100%;
            transition: transform .3s, border-color .3s, box-shadow .3s;
        }

        .glass-card:hover {
            transform: translateY(-7px);
            border-color: rgba(56,189,248,.6);
            box-shadow: 0 12px 35px rgba(56,189,248,.1);
        }

        .glass-card p {
            color: var(--muted);
            line-height: 1.7;
        }

        .card-icon {
            width: 52px;
            height: 52px;
            display: grid;
            place-items: center;
            background: rgba(56,189,248,.1);
            color: var(--blue);
            border: 1px solid rgba(56,189,248,.15);
            border-radius: 15px;
            font-size: 1.4rem;
            margin-bottom: 20px;
        }

        .tag {
            display: inline-block;
            padding: 6px 12px;
            border-radius: 8px;
            color: #bae6fd;
            background: rgba(56,189,248,.08);
            border: 1px solid rgba(56,189,248,.15);
            font-size: .8rem;
            margin: 3px;
        }

        /* STATS */

        .stats {
            display: grid;
            grid-template-columns: repeat(3,1fr);
            gap: 16px;
        }

        .stat {
            text-align: center;
            padding: 22px 12px;
            border-radius: 18px;
            background: var(--card);
            border: 1px solid var(--border);
        }

        .stat strong {
            display: block;
            font-size: 2.2rem;
            color: var(--blue);
        }

        .stat span {
            font-size: .85rem;
            color: var(--muted);
        }

        /* EXPERIENCE */

        .timeline {
            border-left: 2px solid rgba(56,189,248,.3);
            padding-left: 30px;
            margin-left: 8px;
        }

        .timeline-item {
            position: relative;
            padding-bottom: 28px;
        }

        .timeline-item::before {
            content: "";
            position: absolute;
            width: 13px;
            height: 13px;
            background: var(--blue);
            border-radius: 50%;
            left: -37px;
            top: 6px;
            box-shadow: 0 0 15px var(--blue);
        }

        .timeline-item h4 {
            font-size: 1.2rem;
            font-weight: 700;
        }

        .timeline-item small {
            color: var(--blue);
        }

        .timeline-item p {
            color: var(--muted);
            margin-top: 8px;
        }

        /* PROFILE */

        .profile-img {
            width: 150px;
            height: 150px;
            object-fit: cover;
            border-radius: 50%;
            border: 3px solid var(--blue);
            box-shadow: 0 0 30px rgba(56,189,248,.25);
        }

        /* PROJECTS */

        .project-number {
            font-size: .8rem;
            color: var(--purple);
            letter-spacing: 2px;
            margin-bottom: 12px;
        }

        .project-card {
            overflow: hidden;
        }

        .project-card::after {
            content: "";
            position: absolute;
            width: 120px;
            height: 120px;
            border-radius: 50%;
            right: -55px;
            top: -55px;
            background: rgba(129,140,248,.13);
            filter: blur(20px);
        }

        /* SCROLL ANIMATIONS */

        .reveal {
            opacity: 0;
            transform: translateY(35px);
            transition: opacity .7s ease, transform .7s ease;
        }

        .reveal.visible {
            opacity: 1;
            transform: translateY(0);
        }

        footer {
            padding: 40px 0;
            border-top: 1px solid var(--border);
            color: var(--muted);
            text-align: center;
        }

        /* KEYFRAMES */

        @keyframes float {
            0%,100% { transform: translateY(0); }
            50% { transform: translateY(-14px); }
        }

        @keyframes pulse {
            0%,100% { box-shadow: 0 0 0 0 rgba(74,222,128,.4); }
            50% { box-shadow: 0 0 0 7px rgba(74,222,128,0); }
        }

        @keyframes blink {
            50% { opacity: 0; }
        }

        @keyframes glow {
            50% { opacity: .55; transform: scale(1.1); }
        }

        @keyframes headMove {
            0%,100% { transform: rotate(0); }
            50% { transform: rotate(3deg); }
        }

        @keyframes typingLeft {
            from { transform: translateY(0); }
            to { transform: translateY(5px); }
        }

        @keyframes typingRight {
            from { transform: translateY(4px); }
            to { transform: translateY(0); }
        }

        @keyframes codeGlow {
            50% { opacity: .5; }
        }

        @media (max-width: 991px) {
            .hero {
                padding-top: 120px;
                text-align: center;
            }

            .hero-description {
                margin: auto;
            }

            .hero-actions,
            .socials {
                justify-content: center;
            }

            .developer-scene {
                max-width: 400px;
                margin-top: 30px;
            }

            .navbar-collapse {
                padding-top: 15px;
            }
        }

        @media (max-width: 576px) {
            .hero h1 {
                letter-spacing: -3px;
            }

            .section {
                padding: 50px 0;
            }

            .stats {
                gap: 8px;
            }

            .stat strong {
                font-size: 1.6rem;
            }

            .float-icon {
                width: 42px;
                height: 42px;
                font-size: 1.1rem;
            }
        }

        @media (prefers-reduced-motion: reduce) {
            *, *::before, *::after {
                animation-duration: .01ms !important;
                animation-iteration-count: 1 !important;
                transition-duration: .01ms !important;
                scroll-behavior: auto !important;
            }

            .reveal {
                opacity: 1;
                transform: none;
            }
        }
    </style>
</head>

<body>

<!-- NAVIGATION -->

<nav class="navbar navbar-expand-lg navbar-dark fixed-top">
    <div class="container">
        <a class="navbar-brand" href="#home">
            A<span>K.</span>
        </a>

        <button class="navbar-toggler" type="button"
                data-bs-toggle="collapse"
                data-bs-target="#menu"
                aria-label="Toggle navigation">
            <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="menu">
            <div class="navbar-nav ms-auto">
                <a class="nav-link" href="#home">Home</a>
                <a class="nav-link" href="#about">About</a>
                <a class="nav-link" href="#experience">Experience</a>
                <a class="nav-link" href="#projects">Projects</a>
                <a class="nav-link" href="#skills">Skills</a>
                <a class="nav-link" href="#contact">Contact</a>
            </div>
        </div>
    </div>
</nav>

<!-- HERO SECTION -->

<header class="hero" id="home">
    <div class="container">
        <div class="row align-items-center">

            <div class="col-lg-6">

                <div class="availability">
                    <span class="status-dot"></span>
                    Open to research & opportunities
                </div>

                <h1>
                    Aimal<br>
                    <span class="gradient-text">Khan.</span>
                </h1>

                <div class="role">
                    <span id="typing"></span><span class="cursor">|</span>
                </div>

                <p class="hero-description mt-3">
                    Computer Systems Engineering student building
                    intelligent systems at the intersection of
                    Edge AI, IoT, cloud computing and mobile
                    application development.
                </p>

                <div class="hero-actions d-flex flex-wrap gap-3 mt-4">
                    <a href="#projects" class="primary-btn">
                        Explore Projects
                        <i class="fas fa-arrow-right"></i>
                    </a>

                    <a href="#contact" class="outline-btn">
                        <i class="fas fa-paper-plane"></i>
                        Contact Me
                    </a>
                </div>

                <div class="socials">
                    <a href="https://github.com/cseaimal"
                       target="_blank" aria-label="GitHub">
                        <i class="fab fa-github"></i>
                    </a>

                    <a href="https://www.linkedin.com/in/cseaimal/"
                       target="_blank" aria-label="LinkedIn">
                        <i class="fab fa-linkedin-in"></i>
                    </a>

                    <a href="mailto:cseaimal@gmail.com"
                       aria-label="Email">
                        <i class="fas fa-envelope"></i>
                    </a>
                </div>

            </div>

            <!-- ANIMATED DEVELOPER ILLUSTRATION -->

            <div class="col-lg-6">
                <div class="developer-scene">

                    <div class="scene-glow"></div>

                    <div class="float-icon icon-ai">
                        <i class="fas fa-brain"></i>
                    </div>

                    <div class="float-icon icon-cloud">
                        <i class="fab fa-aws"></i>
                    </div>

                    <div class="float-icon icon-code">
                        <i class="fas fa-code"></i>
                    </div>

                    <div class="float-icon icon-iot">
                        <i class="fas fa-microchip"></i>
                    </div>

                    <svg class="developer-svg"
                         viewBox="0 0 500 440"
                         xmlns="http://www.w3.org/2000/svg"
                         role="img"
                         aria-label="Animated developer sitting at a laptop">

                        <defs>
                            <linearGradient id="hoodie"
                                            x1="0" y1="0"
                                            x2="1" y2="1">
                                <stop offset="0%" stop-color="#6366f1"/>
                                <stop offset="100%" stop-color="#312e81"/>
                            </linearGradient>

                            <linearGradient id="laptop"
                                            x1="0" y1="0"
                                            x2="1" y2="1">
                                <stop offset="0%" stop-color="#334155"/>
                                <stop offset="100%" stop-color="#0f172a"/>
                            </linearGradient>

                            <linearGradient id="desk"
                                            x1="0" y1="0"
                                            x2="1" y2="0">
                                <stop offset="0%" stop-color="#38bdf8"/>
                                <stop offset="100%" stop-color="#8b5cf6"/>
                            </linearGradient>
                        </defs>

                        <!-- Background halo -->
                        <circle cx="250" cy="205" r="158"
                                fill="#111b38"
                                stroke="#334b7a"
                                stroke-width="1"/>

                        <circle cx="250" cy="205" r="177"
                                fill="none"
                                stroke="#38bdf8"
                                stroke-dasharray="4 10"
                                opacity=".35"/>

                        <!-- Chair -->
                        <rect x="105" y="188" width="120"
                              height="160" rx="35"
                              fill="#1e293b" stroke="#475569"
                              stroke-width="3"/>

                        <!-- Body / hoodie -->
                        <path d="M150 300
                                 Q140 218 185 198
                                 Q220 180 260 202
                                 Q300 222 310 305
                                 L285 335 L155 335 Z"
                              fill="url(#hoodie)"/>

                        <!-- Neck -->
                        <path d="M215 170 L215 207
                                 Q235 229 255 204
                                 L252 170 Z"
                              fill="#d99a78"/>

                        <!-- Head -->
                        <g class="head">
                            <path d="M190 117
                                     Q185 77 230 71
                                     Q285 67 293 118
                                     L286 160
                                     Q279 194 249 197
                                     Q217 194 204 165
                                     Z"
                                  fill="#f4bb94"/>

                            <!-- Hair -->
                            <path d="M190 139
                                     Q171 116 185 89
                                     Q196 59 225 66
                                     Q250 44 278 66
                                     Q307 76 302 109
                                     L286 132
                                     L277 101
                                     Q244 124 213 106
                                     L209 142 Z"
                                  fill="#101525"/>

                            <!-- Ear -->
                            <ellipse cx="202" cy="145"
                                     rx="10" ry="14"
                                     fill="#e9a982"/>

                            <!-- Eye -->
                            <ellipse cx="265" cy="138"
                                     rx="4" ry="5"
                                     fill="#182032"/>

                            <!-- Eyebrow -->
                            <path d="M255 125 Q265 121 274 125"
                                  fill="none" stroke="#34231f"
                                  stroke-width="4"
                                  stroke-linecap="round"/>

                            <!-- Nose and smile -->
                            <path d="M277 140 L282 154 L273 156"
                                  fill="none" stroke="#ca8667"
                                  stroke-width="2.5"/>

                            <path d="M254 170 Q264 178 274 168"
                                  fill="none" stroke="#934e43"
                                  stroke-width="3"
                                  stroke-linecap="round"/>

                            <!-- Headphones -->
                            <path d="M186 130
                                     Q171 65 228 58
                                     Q284 52 299 104"
                                  fill="none"
                                  stroke="#38bdf8"
                                  stroke-width="9"
                                  stroke-linecap="round"/>

                            <rect x="180" y="121"
                                  width="24" height="43"
                                  rx="10" fill="#172554"
                                  stroke="#38bdf8"
                                  stroke-width="3"/>
                        </g>

                        <!-- Hoodie details -->
                        <path d="M204 200 L228 224 L245 207"
                              fill="none" stroke="#a5b4fc"
                              stroke-width="4"/>

                        <path d="M225 220 L222 256
                                 M242 216 L247 251"
                              stroke="#c7d2fe" stroke-width="3"/>

                        <!-- Arms -->
                        <path d="M171 225
                                 Q151 248 171 284
                                 L235 309 L251 286
                                 L199 255"
                              fill="#4f46e5"/>

                        <path d="M267 222
                                 Q291 231 307 271
                                 L341 292 L325 313
                                 L276 293 L252 259"
                              fill="#4338ca"/>

                        <!-- Desk -->
                        <rect x="55" y="320" width="390"
                              height="15" rx="7"
                              fill="url(#desk)"/>

                        <path d="M80 335 L70 395
                                 M420 335 L430 395"
                              stroke="#334155" stroke-width="12"
                              stroke-linecap="round"/>

                        <!-- Typing hands -->
                        <g class="hand-left">
                            <path d="M230 286
                                     Q246 279 264 291
                                     L278 303
                                     Q277 315 263 313
                                     L234 308 Z"
                                  fill="#f4bb94"/>
                        </g>

                        <g class="hand-right">
                            <path d="M319 288
                                     Q331 281 346 293
                                     L358 303
                                     Q358 313 345 313
                                     L321 308 Z"
                                  fill="#e9a982"/>
                        </g>

                        <!-- Laptop screen back -->
                        <path d="M278 218
                                 Q279 211 286 211
                                 L395 211
                                 Q404 211 402 220
                                 L387 309 L263 309 Z"
                              fill="url(#laptop)"
                              stroke="#64748b"
                              stroke-width="3"/>

                        <!-- Laptop logo -->
                        <g class="screen-code">
                            <path d="M318 253 L306 264 L318 275
                                     M344 253 L356 264 L344 275
                                     M337 247 L326 281"
                                  stroke="#38bdf8"
                                  stroke-width="4"
                                  stroke-linecap="round"
                                  stroke-linejoin="round"
                                  fill="none"/>
                        </g>

                        <!-- Laptop base -->
                        <path d="M253 309 L390 309
                                 L403 318 L245 318 Z"
                              fill="#64748b"/>

                        <!-- Coffee -->
                        <rect x="92" y="288" width="32" height="31"
                              rx="5" fill="#e2e8f0"/>

                        <path d="M124 293
                                 Q143 292 140 304
                                 Q139 314 124 312"
                              stroke="#e2e8f0"
                              stroke-width="5" fill="none"/>

                        <!-- Steam -->
                        <g stroke="#94a3b8" stroke-width="3"
                           fill="none" opacity=".7"
                           stroke-linecap="round">
                            <path d="M102 279 Q94 271 102 262"/>
                            <path d="M115 279 Q107 271 115 260"/>
                        </g>

                    </svg>
                </div>
            </div>

        </div>
    </div>
</header>

<!-- ABOUT -->

<section class="section" id="about">
    <div class="container">

        <div class="section-label reveal">01 / About Me</div>
        <h2 class="section-heading reveal">
            Building at the intersection of
            <span class="gradient-text">AI & Systems.</span>
        </h2>

        <div class="glass-card reveal">
            <div class="row align-items-center g-4">

                <div class="col-md-3 text-center">
                    <img src="mypic.jpg"
                         class="profile-img"
                         alt="Aimal Khan">
                </div>

                <div class="col-md-9">
                    <h3>Who I Am</h3>

                    <p>
                        I am a Computer Systems Engineering
                        undergraduate at UET Peshawar, with a
                        strong interest in Edge AI, intelligent
                        IoT systems, embedded computing and
                        software development.
                    </p>

                    <p>
                        I combine technical development with
                        community leadership as the AWS Student
                        Builder Group Leader and Hiking &
                        Trekking Club Captain at UET Peshawar.
                    </p>

                    <span class="tag">Edge AI</span>
                    <span class="tag">IoT</span>
                    <span class="tag">Flutter</span>
                    <span class="tag">Cloud Computing</span>
                    <span class="tag">Research</span>
                </div>

            </div>
        </div>

        <div class="stats mt-4 reveal">
            <div class="stat">
                <strong>800+</strong>
                <span>Community Day Attendees</span>
            </div>

            <div class="stat">
                <strong>1,000</strong>
                <span>Event Registrations</span>
            </div>

            <div class="stat">
                <strong>6+</strong>
                <span>AWS Community Events</span>
            </div>
        </div>

    </div>
</section>

<!-- EXPERIENCE -->

<section class="section" id="experience">
    <div class="container">

        <div class="section-label reveal">02 / Experience</div>
        <h2 class="section-heading reveal">
            Leadership & Research
        </h2>

        <div class="glass-card reveal">
            <div class="timeline">

                <div class="timeline-item">
                    <h4>AWS Student Builder Group Leader</h4>
                    <small>AWS SBG — UET Peshawar</small>
                    <p>
                        Leading cloud computing communities,
                        technical workshops, industry collaborations
                        and AWS Community Day initiatives.
                    </p>
                    <span class="tag">Cloud</span>
                    <span class="tag">Leadership</span>
                </div>

                <div class="timeline-item">
                    <h4>Captain — Hiking & Trekking Club</h4>
                    <small>UET Peshawar</small>
                    <p>
                        Leading outdoor activities, team management,
                        student engagement and club development.
                    </p>
                </div>

                <div class="timeline-item">
                    <h4>Undergraduate Research Assistant</h4>
                    <small>SID Lab — UET Peshawar</small>
                    <p>
                        Exploring embedded systems, intelligent
                        IoT and hardware-software integration.
                    </p>
                    <span class="tag">Research</span>
                    <span class="tag">Embedded Systems</span>
                </div>

                <div class="timeline-item">
                    <h4>Flutter Developer</h4>
                    <small>NeuroApp</small>
                    <p>
                        Developing responsive cross-platform
                        applications with Flutter and Dart.
                    </p>
                </div>

                <div class="timeline-item">
                    <h4>Apexian Campus Leader</h4>
                    <small>Apexa</small>
                    <p>
                        Supporting student engagement and
                        AI-powered learning initiatives.
                    </p>
                </div>

                <div class="timeline-item">
                    <h4>Module Lead</h4>
                    <small>Natives — USAID Initiative</small>
                    <p>
                        Designed sports-based mobilization
                        activities for community initiatives.
                    </p>
                </div>

            </div>
        </div>
    </div>
</section>

<!-- PROJECTS -->

<section class="section" id="projects">
    <div class="container">

        <div class="section-label reveal">03 / Portfolio</div>
        <h2 class="section-heading reveal">Selected Projects</h2>

        <div class="row g-4">

            <div class="col-md-6 col-lg-4 reveal">
                <div class="glass-card project-card">
                    <div class="card-icon">
                        <i class="fas fa-gauge-high"></i>
                    </div>
                    <div class="project-number">PROJECT 01</div>
                    <h4>Engine Telemetry Dashboard</h4>
                    <p>
                        Arduino-based engine telemetry and
                        real-time sensor data visualization.
                    </p>
                    <span class="tag">Arduino</span>
                    <span class="tag">IoT</span>
                    <span class="tag">Telemetry</span>
                </div>
            </div>

            <div class="col-md-6 col-lg-4 reveal">
                <div class="glass-card project-card">
                    <div class="card-icon">
                        <i class="fas fa-mobile-screen"></i>
                    </div>
                    <div class="project-number">PROJECT 02</div>
                    <h4>ToolPouch</h4>
                    <p>
                        A Flutter-based everyday tools application
                        with reusable utility modules.
                    </p>
                    <span class="tag">Flutter</span>
                    <span class="tag">Dart</span>
                </div>
            </div>

            <div class="col-md-6 col-lg-4 reveal">
                <div class="glass-card project-card">
                    <div class="card-icon">
                        <i class="fas fa-gamepad"></i>
                    </div>
                    <div class="project-number">PROJECT 03</div>
                    <h4>Pokémon Game</h4>
                    <p>
                        Interactive Flutter game featuring
                        character selection and responsive UI.
                    </p>
                    <span class="tag">Flutter</span>
                    <span class="tag">UI/UX</span>
                </div>
            </div>

            <div class="col-md-6 col-lg-4 reveal">
                <div class="glass-card project-card">
                    <div class="card-icon">
                        <i class="fas fa-microchip"></i>
                    </div>
                    <div class="project-number">PROJECT 04</div>
                    <h4>MIPS Calculator</h4>
                    <p>
                        MIPS assembly backend integrated
                        with a Python frontend.
                    </p>
                    <span class="tag">MIPS</span>
                    <span class="tag">Python</span>
                </div>
            </div>

            <div class="col-md-6 col-lg-4 reveal">
                <div class="glass-card project-card">
                    <div class="card-icon">
                        <i class="fas fa-terminal"></i>
                    </div>
                    <div class="project-number">PROJECT 05</div>
                    <h4>Task Scheduler</h4>
                    <p>
                        Terminal-based task scheduling
                        system using multithreading.
                    </p>
                    <span class="tag">C</span>
                    <span class="tag">Pthreads</span>
                    <span class="tag">Linux</span>
                </div>
            </div>

            <div class="col-md-6 col-lg-4 reveal">
                <div class="glass-card project-card">
                    <div class="card-icon">
                        <i class="fas fa-memory"></i>
                    </div>
                    <div class="project-number">PROJECT 06</div>
                    <h4>Embedded Systems</h4>
                    <p>
                        Microcontroller and FPGA-based
                        academic system implementations.
                    </p>
                    <span class="tag">MSP430</span>
                    <span class="tag">FPGA</span>
                </div>
            </div>

        </div>
    </div>
</section>

<!-- SKILLS -->

<section class="section" id="skills">
    <div class="container">

        <div class="section-label reveal">04 / Expertise</div>
        <h2 class="section-heading reveal">Technical Toolkit</h2>

        <div class="row g-4">

            <div class="col-md-4 reveal">
                <div class="glass-card">
                    <div class="card-icon">
                        <i class="fas fa-brain"></i>
                    </div>
                    <h4>AI & Embedded</h4>
                    <span class="tag">Edge AI</span>
                    <span class="tag">IoT</span>
                    <span class="tag">Arduino</span>
                    <span class="tag">Raspberry Pi</span>
                    <span class="tag">FPGA</span>
                    <span class="tag">Python</span>
                </div>
            </div>

            <div class="col-md-4 reveal">
                <div class="glass-card">
                    <div class="card-icon">
                        <i class="fas fa-code"></i>
                    </div>
                    <h4>Software Development</h4>
                    <span class="tag">Flutter</span>
                    <span class="tag">Dart</span>
                    <span class="tag">C</span>
                    <span class="tag">C++</span>
                    <span class="tag">HTML</span>
                    <span class="tag">CSS</span>
                    <span class="tag">Firebase</span>
                </div>
            </div>

            <div class="col-md-4 reveal">
                <div class="glass-card">
                    <div class="card-icon">
                        <i class="fas fa-cloud"></i>
                    </div>
                    <h4>Cloud & Tools</h4>
                    <span class="tag">AWS</span>
                    <span class="tag">Git</span>
                    <span class="tag">GitHub</span>
                    <span class="tag">Linux</span>
                    <span class="tag">Figma</span>
                    <span class="tag">Power BI</span>
                </div>
            </div>

        </div>
    </div>
</section>

<!-- EDUCATION & CERTIFICATIONS -->

<section class="section">
    <div class="container">

        <div class="section-label reveal">05 / Academic Profile</div>
        <h2 class="section-heading reveal">
            Education & Certifications
        </h2>

        <div class="row g-4">

            <div class="col-lg-5 reveal">
                <div class="glass-card">
                    <div class="card-icon">
                        <i class="fas fa-graduation-cap"></i>
                    </div>

                    <h4>UET Peshawar</h4>
                    <p>BS Computer Systems Engineering</p>
                    <span class="tag">Undergraduate</span>

                    <hr style="border-color:#475569">

                    <h5>Islamia College Peshawar</h5>
                    <p>FSc Pre-Engineering</p>
                </div>
            </div>

            <div class="col-lg-7 reveal">
                <div class="glass-card">

                    <h4 class="mb-4">Certifications</h4>

                    <div class="mb-3">
                        <i class="fas fa-award text-info me-2"></i>
                        Huawei HCIA-AI
                    </div>

                    <div class="mb-3">
                        <i class="fab fa-google text-info me-2"></i>
                        Google UX Design Foundations
                    </div>

                    <div class="mb-3">
                        <i class="fas fa-wave-square text-info me-2"></i>
                        MATLAB Signal Processing
                    </div>

                    <div class="mb-3">
                        <i class="fas fa-wifi text-info me-2"></i>
                        IoT for Everyone
                    </div>

                    <div class="mb-3">
                        <i class="fas fa-network-wired text-info me-2"></i>
                        Huawei HCIA-Datacom
                    </div>

                </div>
            </div>

        </div>
    </div>
</section>

<!-- CONTACT -->

<section class="section" id="contact">
    <div class="container">

        <div class="glass-card text-center reveal">

            <div class="section-label">06 / Contact</div>

            <h2 class="section-heading">
                Let's <span class="gradient-text">Build Together.</span>
            </h2>

            <p>
                Interested in research collaborations, Edge AI,
                Flutter development or cloud computing?
                Let's connect.
            </p>

            <a href="mailto:cseaimal@gmail.com"
               class="primary-btn">
                <i class="fas fa-envelope"></i>
                Send an Email
            </a>

            <div class="socials justify-content-center">
                <a href="https://github.com/cseaimal"
                   target="_blank" aria-label="GitHub">
                    <i class="fab fa-github"></i>
                </a>

                <a href="https://www.linkedin.com/in/cseaimal/"
                   target="_blank" aria-label="LinkedIn">
                    <i class="fab fa-linkedin-in"></i>
                </a>
            </div>

        </div>
    </div>
</section>

<footer>
    <div class="container">
        <h4 class="gradient-text">Aimal Khan</h4>
        <p>Edge AI · IoT · Cloud · Software Engineering</p>
        <small>© 2026 Aimal Khan. All rights reserved.</small>
    </div>
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

<script>
    // TYPEWRITER ANIMATION

    const roles = [
        "Edge AI Engineer",
        "IoT Researcher",
        "Flutter Developer",
        "AWS Student Builder Leader",
        "Computer Systems Engineer"
    ];

    const typingElement = document.getElementById("typing");

    let roleIndex = 0;
    let charIndex = 0;
    let deleting = false;

    function typeRole() {
        const current = roles[roleIndex];

        typingElement.textContent = current.substring(0, charIndex);

        let speed = deleting ? 40 : 85;

        if (!deleting && charIndex === current.length) {
            deleting = true;
            speed = 1800;
        } else if (deleting && charIndex === 0) {
            deleting = false;
            roleIndex = (roleIndex + 1) % roles.length;
            speed = 350;
        } else {
            charIndex += deleting ? -1 : 1;
        }

        setTimeout(typeRole, speed);
    }

    if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) {
        typingElement.textContent = roles[0];
    } else {
        typeRole();
    }

    // SCROLL REVEAL

    const revealObserver = new IntersectionObserver(
        (entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add("visible");
                    revealObserver.unobserve(entry.target);
                }
            });
        },
        { threshold: 0.1 }
    );

    document.querySelectorAll(".reveal").forEach(element => {
        revealObserver.observe(element);
    });

    // ACTIVE NAVIGATION

    const sections = document.querySelectorAll(
        "header[id], section[id]"
    );

    const navLinks = document.querySelectorAll(".nav-link");

    window.addEventListener("scroll", () => {
        let current = "home";

        sections.forEach(section => {
            if (window.scrollY >= section.offsetTop - 180) {
                current = section.id;
            }
        });

        navLinks.forEach(link => {
            link.classList.toggle(
                "active",
                link.getAttribute("href") === "#" + current
            );
        });
    });

    // CLOSE MOBILE MENU AFTER CLICK

    navLinks.forEach(link => {
        link.addEventListener("click", () => {
            const menu = document.getElementById("menu");

            if (menu.classList.contains("show")) {
                bootstrap.Collapse.getOrCreateInstance(menu).hide();
            }
        });
    });
</script>

</body>
</html>
