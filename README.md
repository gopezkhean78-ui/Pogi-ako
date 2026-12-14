
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gopez | My Portfolio</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            background: transparent;
            color: white;
            font-family: Arial, sans-serif;
            overflow-x: hidden;
        }

        /* VIDEO BACKGROUND */
        #bg-video {
            position: fixed;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            object-fit: cover;
            z-index: -2;
            pointer-events: none;
        }

        /* DOMAIN EXPANSION INTRO */
        .intro-screen {
            position: fixed;
            inset: 0;
            z-index: 9999;
            background: radial-gradient(circle, #35105c, #090510 70%);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 20px;
            transition: opacity 1s ease, visibility 1s ease;
        }

        .intro-screen.hide {
            opacity: 0;
            visibility: hidden;
            pointer-events: none;
        }

        .intro-screen h1 {
            font-size: clamp(40px, 8vw, 95px);
            color: #d6aaff;
            text-shadow: 0 0 15px #a855f7,
                         0 0 35px #a855f7,
                         0 0 65px #7e22ce;
            letter-spacing: 8px;
            animation: domainGlow 2s infinite alternate;
        }

        .intro-screen p {
            color: #e9d5ff;
            font-size: 18px;
            letter-spacing: 4px;
            margin: 25px 0;
        }

        .enter-btn {
            padding: 16px 40px;
            background: transparent;
            border: 2px solid #bd83ff;
            color: white;
            font-size: 18px;
            letter-spacing: 3px;
            cursor: pointer;
            border-radius: 30px;
            box-shadow: 0 0 15px #a855f7;
            transition: 0.4s;
        }

        .enter-btn:hover {
            background: #a855f7;
            box-shadow: 0 0 35px #a855f7;
            transform: scale(1.1);
        }

        @keyframes domainGlow {
            from {
                text-shadow: 0 0 10px #a855f7;
                transform: scale(1);
            }
            to {
                text-shadow: 0 0 40px #c084fc,
                             0 0 70px #9333ea;
                transform: scale(1.04);
            }
        }

        /* BACKGROUND EFFECT */
        body::before {
            content: "";
            position: fixed;
            inset: 0;
            pointer-events: none;
            z-index: -1;
            background:
                radial-gradient(circle at 15% 30%, #581c8740, transparent 30%),
                radial-gradient(circle at 85% 70%, #7e22ce30, transparent 35%);
        }

        /* NAVIGATION */
        nav {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 35px;
            padding: 22px 5%;
            background: rgba(17, 10, 28, 0.45);
            position: sticky;
            top: 0;
            z-index: 100;
            flex-wrap: wrap;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-size: 17px;
            transition: 0.3s;
        }

        nav a:hover {
            color: #bd83ff;
            text-shadow: 0 0 10px #a855f7;
        }

        /* HOME SECTION */
        .home {
            min-height: 750px;
            padding: 80px 6%;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 50px;
            width: 100%;
        }

        .hero {
            flex: 1;
            max-width: 55%;
        }

        .hero h1 {
            font-size: clamp(40px, 5vw, 65px);
            color: #bd83ff;
            text-shadow: 0 0 20px #a855f7;
            margin-bottom: 20px;
            animation: domainGlow 3s infinite alternate;
        }

        .hero h2 {
            font-size: 27px;
            margin-bottom: 18px;
        }

        .hero p {
            font-size: 18px;
            line-height: 1.7;
            color: #d8c9e8;
        }

        /* PROFILE PHOTO */
        .profile {
            width: 42%;
            max-width: 520px;
            flex-shrink: 0;
            text-align: center;
        }

        .profile img {
            display: block;
            width: 100%;
            height: 570px;
            object-fit: cover;
            background: rgba(23, 16, 36, 0.58);
            border: 4px solid #bd83ff;
            border-radius: 18px;
            box-shadow: 0 0 30px #a855f7;
            transition: 0.4s;
        }

        .profile img:hover {
            transform: scale(1.02);
            box-shadow: 0 0 45px #c084fc;
        }

        .profile p {
            color: white;
            font-size: 21px;
            font-weight: bold;
            margin-top: 18px;
        }

        /* GENERAL SECTIONS */
        section {
            width: 100%;
            padding: 90px 8%;
            text-align: center;
            scroll-margin-top: 80px;
            animation: fadeUp 1s ease;
        }

        section h2 {
            font-size: 36px;
            color: #bd83ff;
            margin-bottom: 25px;
            text-shadow: 0 0 15px #a855f7;
        }

        section p {
            font-size: 18px;
            line-height: 1.7;
            color: #d8c9e8;
        }

        /* ABOUT ME CARDS */
        .about-details {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 25px;
            margin-top: 40px;
        }

        .about-box {
            flex: 1 1 220px;
            max-width: 280px;
            padding: 25px;
            background: rgba(23, 16, 36, 0.58);
            border: 1px solid #a855f7;
            border-radius: 15px;
            box-shadow: 0 0 15px #5b238c;
            transition: 0.4s;
        }

        .about-box:hover {
            transform: translateY(-10px);
            box-shadow: 0 0 30px #a855f7;
        }

        .about-box h3 {
            color: #d6aaff;
            margin-bottom: 15px;
        }

        .about-box p {
            font-size: 15px;
        }

        /* TASK CARDS */
        .cards {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: stretch;
            gap: 30px;
            width: 100%;
            margin: 40px auto 0;
        }

        .card {
            flex: 1 1 280px;
            max-width: 350px;
            min-height: 190px;
            padding: 30px;
            background: #171024;
            border: 2px solid #8b4bd1;
            border-radius: 15px;
            box-shadow: 0 0 15px #5b238c;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-8px);
            box-shadow: 0 0 25px #a855f7;
        }

        .card h3 {
            color: #d6aaff;
            margin-bottom: 18px;
            font-size: 21px;
        }

        .card p {
            font-size: 15px;
        }

        .card a {
            display: inline-block;
            margin-top: 15px;
            color: #d6aaff;
            text-decoration: none;
            border: 1px solid #bd83ff;
            padding: 9px 20px;
            border-radius: 20px;
            transition: 0.3s;
        }

        .card a:hover {
            background: #a855f7;
            color: white;
            box-shadow: 0 0 15px #a855f7;
        }

        /* MUSIC PLAYER */
        .music-player {
            position: fixed;
            bottom: 20px;
            right: 20px;
            z-index: 500;
            background: #171024;
            border: 1px solid #bd83ff;
            border-radius: 30px;
            padding: 12px 20px;
            box-shadow: 0 0 15px #a855f7;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .music-player button {
            background: #8b4bd1;
            color: white;
            border: none;
            padding: 9px 15px;
            border-radius: 20px;
            cursor: pointer;
            transition: 0.3s;
        }

        .music-player button:hover {
            background: #bd83ff;
        }

        .music-player span {
            font-size: 13px;
            color: #e9d5ff;
        }

        /* FOOTER */
        footer {
            width: 100%;
            text-align: center;
            padding: 30px;
            background: rgba(17, 10, 28, 0.45);
            color: #a98bc5;
        }

        /* ANIMATIONS */
        @keyframes fadeUp {
            from {
                opacity: 0;
                transform: translateY(25px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* TABLET */
        @media (max-width: 900px) {
            nav {
                gap: 20px;
                padding: 18px 10px;
            }

            nav a {
                font-size: 15px;
            }

            .home {
                min-height: auto;
                padding: 60px 7%;
                flex-direction: column;
                justify-content: center;
                gap: 40px;
            }

            .hero {
                max-width: 100%;
                width: 100%;
                text-align: center;
            }

            .hero h1 {
                font-size: 42px;
            }

            .profile {
                width: 100%;
                max-width: 480px;
            }

            .profile img {
                height: 480px;
            }

            section {
                padding: 65px 6%;
            }

            .cards {
                gap: 20px;
            }

            .card {
                flex: 1 1 280px;
            }
        }

        /* MOBILE */
        @media (max-width: 480px) {
            nav {
                gap: 14px;
            }

            nav a {
                font-size: 13px;
            }

            .hero h1 {
                font-size: 34px;
            }

            .hero h2 {
                font-size: 22px;
            }

            .hero p {
                font-size: 16px;
            }

            .profile img {
                height: 400px;
            }

            section h2 {
                font-size: 29px;
            }

            section p {
                font-size: 16px;
            }

            .card {
                flex: 1 1 100%;
            }

            .intro-screen h1 {
                letter-spacing: 3px;
            }

            .intro-screen p {
                font-size: 13px;
                letter-spacing: 2px;
            }

            .music-player {
                bottom: 10px;
                right: 10px;
                padding: 9px 12px;
            }
        }

    </style>
</head>

<body>

    <!-- VIDEO BACKGROUND -->
    <video id="bg-video" autoplay muted loop playsinline>
        <source src="vidssave.com I WILL SURVIVE _ GOJO VS SUKUNA MANGA ANIMATION JUJUTSU KAISEN 4K60FPS 360P.mp4" type="video/mp4">
    </video>

    <!-- DOMAIN EXPANSION INTRO -->
    <div class="intro-screen" id="intro">
        <h1>DOMAIN EXPANSION</h1>
        <p>WELCOME TO MY PERSONAL DOMAIN</p>
        <button class="enter-btn" onclick="enterDomain()">
            ENTER MY DOMAIN
        </button>
    </div>

    <!-- NAVIGATION -->
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#learning">Learning</a>
        <a href="#midterm">Midterm</a>
        <a href="#final">Final</a>
    </nav>

    <!-- HOME SECTION -->
    <div class="home" id="home">

        <div class="hero">
            <h1>DOMAIN EXPANSION</h1>
            <h2>Welcome to My Portfolio!</h2>

            <p>
                Enter my domain and explore my learning journey,
                laboratory activities, achievements, and creativity.
                This is where my ideas, experiences, and skills come together.
            </p>
        </div>

        <!-- PROFILE PHOTO -->
        <div class="profile">
            <img src="158f0f27-2a6c-42de-9146-f702ac19ffa4.jpg"
                 alt="My Profile Photo">
            <p>Gopez, Khean Aislie S.</p>
        </div>

    </div>

    <!-- ABOUT ME -->
    <section id="about">

        <h2>About Me</h2>

        <p>
            Hello! I am Gopez, Khean Aislie S, an aspiring student
            who wants to become a developer in the future.
            May bitaw pero di matitibag rawr.
        </p>

        <div class="about-details">

            <div class="about-box">
                <h3>ABOUT MYSELF</h3>
                <p>
                    I am a student who enjoys learning new things,
                    exploring technology, and discovering different
                    ways to improve my knowledge and abilities.
                </p>
            </div>

            <div class="about-box">
                <h3>MY PERSONALITY</h3>
                <p>
                    I consider myself friendly, approachable,
                    hardworking, and determined. I always try
                    my best to complete the things I start.
                </p>
            </div>

            <div class="about-box">
                <h3>MY INTERESTS</h3>
                <p>
                    I enjoy technology, programming, gaming,
                    music, anime, and exploring creative ideas
                    that allow me to express myself.
                </p>
            </div>

            <div class="about-box">
                <h3>MY GOALS</h3>
                <p>
                    My goal is to improve my programming skills,
                    gain more experience, become a successful
                    developer, and build projects I can be proud of.
                </p>
            </div>

        </div>
    </section>

    <!-- LEARNING JOURNEY -->
    <section id="learning">

        <h2>My Learning Journey</h2>

        <p>
            This section contains my experiences, lessons,
            and progress throughout the course.
            Every activity gives me an opportunity to learn,
            improve my skills, and challenge myself.
        </p>

    </section>

    <!-- MIDTERM TASKS -->
    <section id="midterm">

        <h2>Midterm Laboratory Tasks</h2>

        <div class="cards">

            <div class="card">
                <h3>Laboratory Task 1</h3>
                <p>Gopez Khean Aislie S_ TERM 2 Prog Lab Task 1.pdf</p>
                <a href="Gopez%20Khean%20Aislie%20S_%20TERM%202%20Prog%20Lab%20Task%201.pdf" target="_blank">View PDF</a>
            </div>

            <div class="card">
                <h3>Laboratory Task 2</h3>
                <p>lab task2 midterms term 2 prog.pdf</p>
                <a href="lab%20task2%20midterms%20term%202%20prog.pdf" target="_blank">View PDF</a>
            </div>

            <div class="card">
                <h3>Laboratory Task 3</h3>
                <p>LabTask 3 (1).pdf</p>
                <a href="LabTask%203%20(1).pdf" target="_blank">View PDF</a>
            </div>

            <!-- LABORATORY TASK 4 -->
            <div class="card">
                <h3>Laboratory Task 4</h3>
                <p>Lab Task 4_Gopez_Khean.pdf</p>
                <a href="Lab Task 4_Gopez_Khean.pdf" target="_blank">View PDF</a>
            </div>

        </div>
    </section>

    <!-- FINAL TASKS -->
    <section id="final">

        <h2>Final Laboratory Tasks</h2>

        <div class="cards">

            <div class="card">
                <h3>Final Task 1</h3>
                <p>NONE</p>
            </div>

            <div class="card">
                <h3>Final Task 2</h3>
                <p>NONE</p>
            </div>

            <div class="card">
                <h3>Final Task 3</h3>
                <p>NONE</p>
            </div>

        </div>
    </section>

    <!-- FOOTER -->
    <footer>
        <p>© 2026 Gopez, Khean Aislie S. | Domain Expansion</p>
    </footer>

    <!-- MUSIC PLAYER -->
    <div class="music-player">
        <span>♫ DOMAIN MUSIC</span>
        <button onclick="toggleMusic()" id="musicBtn">PLAY</button>
    </div>

    <audio id="bgMusic" preload="auto" loop>
        <source src="vidssave.com I WILL SURVIVE _ GOJO VS SUKUNA MANGA ANIMATION JUJUTSU KAISEN 4K60FPS 128KBPS.mp3" type="audio/mpeg">
    </audio>

    <!-- JAVASCRIPT -->
    <script>

        function enterDomain() {
            document.getElementById("intro").classList.add("hide");
        }

        function toggleMusic() {

            const music = document.getElementById("bgMusic");
            const button = document.getElementById("musicBtn");

            if (music.paused) {
                music.play().then(() => {
                    button.textContent = "PAUSE";
                }).catch(() => {
                    button.textContent = "PLAY";
                    alert("Music could not play. Check that the MP3 file is uploaded to the same GitHub folder as index.html and that its filename matches exactly.");
                });
            } else {
                music.pause();
                button.textContent = "PLAY";
            }
        }

    </script>

</body>
</html>
