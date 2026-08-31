<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ritika Bobhate · GitHub Profile</title>
    <style>
        /* ── global reset & base ── */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: #0d0f14;
            display: flex;
            justify-content: center;
            padding: 3rem 1rem;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            color: #e8edf5;
            line-height: 1.6;
        }

        .readme {
            max-width: 880px;
            width: 100%;
            background: #13181f;
            border-radius: 2rem;
            padding: 2.8rem 3rem;
            box-shadow: 0 25px 60px rgba(0, 0, 0, 0.7), inset 0 1px 0 rgba(255, 255, 255, 0.04);
            border: 1px solid rgba(255, 255, 255, 0.05);
            transition: all 0.2s;
        }

        /* ── scrollbar ── */
        .readme::-webkit-scrollbar {
            width: 6px;
        }
        .readme::-webkit-scrollbar-track {
            background: #1a212a;
            border-radius: 8px;
        }
        .readme::-webkit-scrollbar-thumb {
            background: #3b4a5c;
            border-radius: 8px;
        }

        /* ── typography ── */
        h1,
        h2,
        h3,
        h4 {
            font-weight: 600;
            letter-spacing: -0.01em;
        }

        h1 {
            font-size: 2.6rem;
            background: linear-gradient(135deg, #f0f6ff 0%, #a0c0ff 80%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            display: inline-block;
            margin-bottom: 0.2rem;
        }

        .subhead {
            font-size: 1.1rem;
            color: #a8b9d1;
            font-weight: 400;
            margin-top: -0.2rem;
            margin-bottom: 1.8rem;
            border-left: 3px solid #4f7fff;
            padding-left: 1rem;
        }

        .subhead strong {
            color: #d6e4ff;
            font-weight: 500;
        }

        h2 {
            font-size: 1.5rem;
            margin-top: 2.8rem;
            margin-bottom: 1.2rem;
            color: #dce6f5;
            display: flex;
            align-items: center;
            gap: 0.6rem;
            border-bottom: 1px solid rgba(255, 255, 255, 0.06);
            padding-bottom: 0.6rem;
        }

        h2 span {
            background: rgba(79, 127, 255, 0.15);
            padding: 0.1rem 0.8rem;
            border-radius: 40px;
            font-size: 0.75rem;
            font-weight: 500;
            color: #7fa3ff;
            letter-spacing: 0.3px;
            -webkit-text-fill-color: #7fa3ff;
        }

        /* ── badges / tags ── */
        .badge-row {
            display: flex;
            flex-wrap: wrap;
            gap: 0.6rem 0.9rem;
            margin: 1.2rem 0 1.8rem 0;
        }

        .badge {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.08);
            padding: 0.3rem 1.2rem;
            border-radius: 40px;
            font-size: 0.8rem;
            font-weight: 500;
            color: #bccde6;
            letter-spacing: 0.2px;
            backdrop-filter: blur(4px);
            transition: 0.2s;
        }

        .badge:hover {
            background: rgba(79, 127, 255, 0.12);
            border-color: rgba(79, 127, 255, 0.25);
            color: #d6e4ff;
        }

        .badge .emoji {
            margin-right: 0.4rem;
        }

        /* ── about grid ── */
        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 0.8rem 2rem;
            margin: 1.2rem 0 0.4rem 0;
        }

        .about-item {
            display: flex;
            align-items: center;
            gap: 0.7rem;
            font-size: 0.95rem;
            color: #c8d6ec;
            padding: 0.25rem 0;
        }

        .about-item .icon {
            font-size: 1.2rem;
            width: 1.8rem;
            text-align: center;
            flex-shrink: 0;
            opacity: 0.8;
        }

        .about-item a {
            color: #7fa3ff;
            text-decoration: none;
            border-bottom: 1px dotted rgba(127, 163, 255, 0.2);
            transition: 0.2s;
        }

        .about-item a:hover {
            color: #a8c0ff;
            border-bottom-color: rgba(127, 163, 255, 0.5);
        }

        /* ── tech stack ── */
        .tech-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
            gap: 0.8rem;
            margin: 1rem 0 0.2rem 0;
        }

        .tech-item {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.06);
            border-radius: 12px;
            padding: 0.6rem 0.4rem;
            text-align: center;
            font-size: 0.75rem;
            font-weight: 500;
            color: #b0c4e0;
            transition: 0.2s;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 0.2rem;
        }

        .tech-item .tech-icon {
            font-size: 1.6rem;
            line-height: 1.2;
        }

        .tech-item:hover {
            background: rgba(79, 127, 255, 0.06);
            border-color: rgba(79, 127, 255, 0.15);
            transform: translateY(-2px);
        }

        .tech-category {
            font-size: 0.7rem;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            color: #6a7f9e;
            margin-top: 0.8rem;
            margin-bottom: 0.2rem;
            border-left: 2px solid #2a3a4e;
            padding-left: 0.6rem;
        }

        /* ── stats cards ── */
        .stats-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1.2rem;
            margin: 1.2rem 0 0.6rem 0;
        }

        .stat-card {
            background: rgba(255, 255, 255, 0.02);
            border: 1px solid rgba(255, 255, 255, 0.06);
            border-radius: 16px;
            padding: 1.2rem 1.4rem;
            transition: 0.2s;
        }

        .stat-card:hover {
            border-color: rgba(79, 127, 255, 0.15);
            background: rgba(255, 255, 255, 0.03);
        }

        .stat-number {
            font-size: 2.2rem;
            font-weight: 700;
            background: linear-gradient(135deg, #e0ecff, #8ab0ff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            line-height: 1.2;
        }

        .stat-label {
            font-size: 0.8rem;
            color: #889bb8;
            margin-top: 0.1rem;
        }

        .stat-sub {
            font-size: 0.7rem;
            color: #5a6f8c;
            margin-top: 0.3rem;
            border-top: 1px solid rgba(255, 255, 255, 0.04);
            padding-top: 0.4rem;
        }

        /* ── projects ── */
        .project-list {
            display: flex;
            flex-direction: column;
            gap: 1.2rem;
            margin: 1.2rem 0 0.2rem 0;
        }

        .project-card {
            background: rgba(255, 255, 255, 0.02);
            border: 1px solid rgba(255, 255, 255, 0.05);
            border-radius: 14px;
            padding: 1.2rem 1.6rem;
            transition: 0.2s;
        }

        .project-card:hover {
            border-color: rgba(79, 127, 255, 0.12);
            background: rgba(255, 255, 255, 0.03);
        }

        .project-title {
            font-size: 1.1rem;
            font-weight: 600;
            color: #d6e4ff;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .project-title .lang-tag {
            font-size: 0.6rem;
            background: rgba(79, 127, 255, 0.15);
            color: #7fa3ff;
            padding: 0.1rem 0.7rem;
            border-radius: 30px;
            font-weight: 500;
            -webkit-text-fill-color: #7fa3ff;
        }

        .project-desc {
            font-size: 0.9rem;
            color: #b0c4e0;
            margin-top: 0.3rem;
            padding-left: 0.1rem;
        }

        .project-desc ul {
            list-style: none;
            padding: 0;
            margin: 0.3rem 0 0 0;
        }

        .project-desc ul li {
            padding: 0.1rem 0 0.1rem 1.2rem;
            position: relative;
            font-size: 0.85rem;
            color: #a8b9d1;
        }

        .project-desc ul li::before {
            content: "▹";
            position: absolute;
            left: 0;
            color: #4f7fff;
        }

        /* ── code block (current focus) ── */
        .focus-code {
            background: #0d1117;
            border-radius: 14px;
            padding: 1.2rem 1.6rem;
            margin: 1rem 0 0.4rem 0;
            border: 1px solid rgba(255, 255, 255, 0.05);
            font-family: 'JetBrains Mono', 'Fira Code', monospace;
            font-size: 0.85rem;
            line-height: 1.7;
            color: #c8d6ec;
            overflow-x: auto;
            white-space: pre;
        }

        .focus-code .kw {
            color: #ff7b72;
        }
        .focus-code .str {
            color: #a5d6ff;
        }
        .focus-code .fn {
            color: #d2a8ff;
        }
        .focus-code .cmt {
            color: #4a6a7f;
            font-style: italic;
        }
        .focus-code .var {
            color: #ffa657;
        }

        /* ── connect & footer ── */
        .connect-row {
            display: flex;
            flex-wrap: wrap;
            gap: 0.8rem 1.6rem;
            margin: 1.6rem 0 0.8rem 0;
            padding-top: 0.8rem;
            border-top: 1px solid rgba(255, 255, 255, 0.05);
        }

        .connect-link {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            color: #b0c4e0;
            text-decoration: none;
            font-size: 0.9rem;
            font-weight: 500;
            transition: 0.2s;
            padding: 0.2rem 0.6rem;
            border-radius: 40px;
            background: rgba(255, 255, 255, 0.02);
            border: 1px solid transparent;
        }

        .connect-link:hover {
            color: #d6e4ff;
            border-color: rgba(79, 127, 255, 0.15);
            background: rgba(79, 127, 255, 0.04);
        }

        .connect-link .link-icon {
            font-size: 1.2rem;
        }

        .quote-block {
            margin: 2rem 0 0.8rem 0;
            padding: 1rem 1.6rem;
            border-radius: 14px;
            background: rgba(255, 255, 255, 0.02);
            border-left: 3px solid #4f7fff;
            font-style: italic;
            color: #b8cae3;
            font-size: 0.95rem;
        }

        .quote-block .attribution {
            display: block;
            margin-top: 0.4rem;
            font-style: normal;
            font-size: 0.8rem;
            color: #6a7f9e;
        }

        .profile-views {
            display: flex;
            align-items: center;
            gap: 0.6rem;
            font-size: 0.8rem;
            color: #5a6f8c;
            margin-top: 1.2rem;
            padding-top: 0.6rem;
            border-top: 1px solid rgba(255, 255, 255, 0.04);
        }

        .profile-views .num {
            color: #b0c4e0;
            font-weight: 600;
            font-size: 0.95rem;
        }

        /* ── responsive ── */
        @media (max-width: 640px) {
            .readme {
                padding: 1.6rem 1.2rem;
                border-radius: 1.2rem;
            }

            h1 {
                font-size: 2rem;
            }

            .about-grid {
                grid-template-columns: 1fr;
                gap: 0.3rem;
            }

            .stats-row {
                grid-template-columns: 1fr;
            }

            .tech-grid {
                grid-template-columns: repeat(auto-fill, minmax(80px, 1fr));
            }

            .connect-row {
                gap: 0.6rem;
            }

            .subhead {
                font-size: 0.95rem;
                padding-left: 0.7rem;
            }

            .focus-code {
                font-size: 0.75rem;
                padding: 1rem;
            }
        }

        @media (max-width: 440px) {
            .readme {
                padding: 1.2rem 0.8rem;
            }

            h1 {
                font-size: 1.7rem;
            }

            .project-card {
                padding: 1rem;
            }

            .stat-number {
                font-size: 1.8rem;
            }
        }

        /* ── extras ── */
        .glow-text {
            color: #c8d6ec;
        }

        .inline-code {
            background: rgba(255, 255, 255, 0.06);
            padding: 0.1rem 0.5rem;
            border-radius: 6px;
            font-family: 'JetBrains Mono', monospace;
            font-size: 0.8rem;
            color: #b8cae3;
            border: 1px solid rgba(255, 255, 255, 0.04);
        }

        hr {
            border: none;
            border-top: 1px solid rgba(255, 255, 255, 0.05);
            margin: 1.6rem 0 0.6rem 0;
        }

        .small-note {
            font-size: 0.7rem;
            color: #4a5f7a;
            text-align: right;
            margin-top: 0.8rem;
        }
    </style>
</head>
<body>
    <div class="readme">

        <!-- ═══ HEADER ═══ -->
        <h1>👩‍💻 Ritika Bobhate</h1>
        <div class="subhead">
            <strong>AI/ML Enthusiast</strong> &nbsp;·&nbsp; Full Stack Developer &nbsp;·&nbsp; Content Creator
        </div>

        <div class="badge-row">
            <span class="badge"><span class="emoji">🧠</span> AI / ML</span>
            <span class="badge"><span class="emoji">⚛️</span> React &amp; FastAPI</span>
            <span class="badge"><span class="emoji">🎥</span> <a href="http://www.youtube.com/@Innovation_Duniyaa" style="color:#bccde6;text-decoration:none;">Innovation_Duniyaa</a></span>
            <span class="badge"><span class="emoji">📍</span> India</span>
        </div>

        <!-- ═══ ABOUT ═══ -->
        <h2>📖 About Me <span>whoami</span></h2>

        <div class="about-grid">
            <div class="about-item"><span class="icon">🎓</span> Junior undergrad — Electronics &amp; Computer Science</div>
            <div class="about-item"><span class="icon">💡</span> Passionate about AI/ML &amp; building impactful products</div>
            <div class="about-item"><span class="icon">🔬</span> Exploring <strong>SAR image processing</strong> &amp; remote sensing</div>
            <div class="about-item"><span class="icon">🧩</span> Love crafting end-to-end solutions with modern stacks</div>
            <div class="about-item"><span class="icon">📬</span> <a href="mailto:ritika.bobhate@vit.edu.in">ritika.bobhate@vit.edu.in</a></div>
            <div class="about-item"><span class="icon">📄</span> <a href="#">Resume</a> (coming soon)</div>
        </div>

        <!-- ═══ TECH STACK ═══ -->
        <h2>🧰 Tech Stack <span>tools &amp; languages</span></h2>

        <div class="tech-category">AI / ML &amp; Data</div>
        <div class="tech-grid">
            <div class="tech-item"><span class="tech-icon">🐍</span> Python</div>
            <div class="tech-item"><span class="tech-icon">🧠</span> TensorFlow</div>
            <div class="tech-item"><span class="tech-icon">🔥</span> PyTorch</div>
            <div class="tech-item"><span class="tech-icon">📊</span> scikit-learn</div>
            <div class="tech-item"><span class="tech-icon">🐼</span> Pandas</div>
            <div class="tech-item"><span class="tech-icon">🔢</span> NumPy</div>
        </div>

        <div class="tech-category">Web &amp; Full Stack</div>
        <div class="tech-grid">
            <div class="tech-item"><span class="tech-icon">⚛️</span> React</div>
            <div class="tech-item"><span class="tech-icon">🚀</span> FastAPI</div>
            <div class="tech-item"><span class="tech-icon">🟨</span> JavaScript</div>
            <div class="tech-item"><span class="tech-icon">🌐</span> HTML5</div>
            <div class="tech-item"><span class="tech-icon">🎨</span> CSS3</div>
            <div class="tech-item"><span class="tech-icon">📦</span> Node.js</div>
        </div>

        <div class="tech-category">DevOps &amp; Tools</div>
        <div class="tech-grid">
            <div class="tech-item"><span class="tech-icon">🐙</span> Git / GitHub</div>
            <div class="tech-item"><span class="tech-icon">📝</span> VS Code</div>
            <div class="tech-item"><span class="tech-icon">📓</span> Jupyter</div>
            <div class="tech-item"><span class="tech-icon">🐧</span> Linux</div>
            <div class="tech-item"><span class="tech-icon">🐳</span> Docker</div>
        </div>

        <!-- ═══ GITHUB STATS ═══ -->
        <h2>📊 GitHub Stats <span>activity</span></h2>

        <div class="stats-row">
            <div class="stat-card">
                <div class="stat-number">261</div>
                <div class="stat-label">Total Contributions</div>
                <div class="stat-sub">Oct 7, 2024 – Present</div>
            </div>
            <div class="stat-card">
                <div class="stat-number">4</div>
                <div class="stat-label">Longest Streak</div>
                <div class="stat-sub">Aug 18 – Aug 21, 2025</div>
            </div>
        </div>

        <!-- ═══ FEATURED PROJECTS ═══ -->
        <h2>🚀 Featured Projects <span>work</span></h2>

        <div class="project-list">

            <div class="project-card">
                <div class="project-title">
                    EdVantage
                    <span class="lang-tag">ERP</span>
                </div>
                <div class="project-desc">
                    Enterprise-level educational management system.
                    <ul>
                        <li>Designed &amp; architected backend services with FastAPI</li>
                        <li>Streamlined academic workflows &amp; administrative processes</li>
                        <li>Integrated role-based access &amp; real-time analytics</li>
                    </ul>
                </div>
            </div>

            <div class="project-card">
                <div class="project-title">
                    VibeCode
                    <span class="lang-tag">React</span>
                </div>
                <div class="project-desc">
                    Modern, responsive web application built with React.
                    <ul>
                        <li>Component-driven UI with a focus on developer experience</li>
                        <li>State management with React Hooks &amp; Context API</li>
                        <li>Fully responsive &amp; optimized for performance</li>
                    </ul>
                </div>
            </div>

            <div class="project-card">
                <div class="project-title">
                    SAR Image Processing
                    <span class="lang-tag">AI / ML</span>
                </div>
                <div class="project-desc">
                    Research-driven exploration of Synthetic Aperture Radar imagery.
                    <ul>
                        <li>Applying ML algorithms for image enhancement &amp; feature extraction</li>
                        <li>Building pipelines for remote-sensing data analysis</li>
                        <li>Exploring real-world applications in geospatial intelligence</li>
                    </ul>
                </div>
            </div>

        </div>

        <!-- ═══ CURRENT FOCUS ═══ -->
        <h2>🎯 Current Focus <span>now</span></h2>

        <div class="focus-code"><span class="cmt"># /focus / now</span>
            <span class="kw">class</span> <span class="fn">RitikaBobhate</span>:
            <span class="kw">def</span> <span class="fn">__init__</span>(<span class="var">self</span>):
            <span class="var">self</span>.name = <span class="str">"Ritika Bobhate"</span>
            <span class="var">self</span>.role = <span class="str">"AI/ML Enthusiast &amp; Full Stack Developer"</span>
            <span class="var">self</span>.focus = <span class="str">"SAR Image Processing · Deep Learning · Innovation"</span>
            <span class="var">self</span>.mission = <span class="str">"Build tools that make a difference."</span></div>

        <!-- ═══ CONNECT ═══ -->
        <h2>🔗 Connect With Me <span>social</span></h2>

        <div class="connect-row">
            <a href="https://www.linkedin.com/in/ritika-bobhate-8593942a3" class="connect-link" target="_blank">
                <span class="link-icon">🔹</span> LinkedIn
            </a>
            <a href="http://www.youtube.com/@Innovation_Duniyaa" class="connect-link" target="_blank">
                <span class="link-icon">▶️</span> YouTube
            </a>
            <a href="mailto:ritika.bobhate@vit.edu.in" class="connect-link">
                <span class="link-icon">✉️</span> Email
            </a>
            <a href="#" class="connect-link">
                <span class="link-icon">📄</span> Resume
            </a>
            <a href="https://github.com/RitikaBobhate" class="connect-link" target="_blank">
                <span class="link-icon">🐙</span> GitHub
            </a>
        </div>

        <!-- ═══ QUOTE ═══ -->
        <div class="quote-block">
            “Innovation distinguishes between a leader and a follower.”
            <span class="attribution">— Steve Jobs · (with a touch of <span style="color:#7fa3ff;">❤️</span> for tech)</span>
        </div>

        <!-- ═══ VIEWS ═══ -->
        <div class="profile-views">
            <span>👁️</span> Profile views &nbsp;<span class="num">286</span>
            <span style="margin-left:auto; opacity:0.4; font-size:0.7rem;">✨ built with ☕ &amp; 🧠</span>
        </div>

        <div class="small-note">
            ⚡ “Turn coffee into code, and code into impact.”
        </div>

    </div>
</body>
</html>
