
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Creative Self | Mark</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, sans-serif;
            background: #11121b;
            color: white;
            line-height: 1.6;
        }

        /* NAVIGATION */
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 10%;
            background: #191925;
        }

        header h2 {
            color: #c4a7ff;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-left: 20px;
            transition: 0.3s;
        }

        nav a:hover {
            color: #c4a7ff;
        }

        /* HERO / HOME SECTION */
        .hero {
            min-height: 90vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: flex-start;

            /* PERSONAL BACKGROUND IMAGE */
            background:
                linear-gradient(
                    90deg,
                    rgba(17, 18, 27, 0.96) 0%,
                    rgba(17, 18, 27, 0.82) 45%,
                    rgba(17, 18, 27, 0.45) 100%
                ),
                url("myphoto.jpg");

            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;

            padding: 80px 10%;
        }

        .hero .welcome {
            color: #c4a7ff;
            letter-spacing: 3px;
            font-size: 13px;
        }

        .hero h1 {
            font-size: 60px;
            margin: 15px 0;
        }

        .hero h1 span {
            color: #c4a7ff;
        }

        .hero h2 {
            font-size: 26px;
            margin-bottom: 15px;
        }

        .hero p {
            max-width: 600px;
            color: #d0ceda;
            font-size: 18px;
        }

        .btn {
            display: inline-block;
            margin-top: 25px;
            padding: 12px 25px;
            background: #c4a7ff;
            color: #11121b;
            text-decoration: none;
            border-radius: 25px;
            font-weight: bold;
            transition: 0.3s;
        }

        .btn:hover {
            background: white;
            transform: translateY(-3px);
        }

        /* GENERAL SECTIONS */
        section {
            padding: 80px 10%;
        }

        .heading {
            text-align: center;
            color: #c4a7ff;
            font-size: 32px;
            margin-bottom: 35px;
        }

        /* ABOUT ME */
        .about {
            text-align: center;
            background: #191925;
        }

        .about p {
            max-width: 800px;
            margin: auto;
            color: #c4c1d0;
            font-size: 17px;
        }

        /* INTERESTS AND CARDS */
        .cards {
            display: grid;
            grid-template-columns:
                repeat(auto-fit, minmax(220px, 1fr));
            gap: 20px;
        }

        .card {
            background: #242331;
            padding: 25px;
            border-radius: 15px;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-8px);
            background: #302d40;
        }

        .card h3 {
            color: #c4a7ff;
            margin-bottom: 10px;
        }

        .card p {
            color: #c4c1d0;
        }

        /* QUOTE */
        .quote {
            text-align: center;
            padding: 60px 10%;
        }

        .quote h2 {
            color: #c4a7ff;
            font-style: italic;
        }

        .quote p {
            color: #c4c1d0;
            margin-top: 10px;
        }

        /* FOOTER */
        footer {
            background: #191925;
            text-align: center;
            padding: 20px;
            color: #aaa;
        }

        /* MOBILE RESPONSIVENESS */
        @media (max-width: 600px) {

            header {
                flex-direction: column;
                gap: 15px;
            }

            nav a {
                margin: 0 7px;
                font-size: 13px;
            }

            .hero {
                min-height: 80vh;
                background-position: 60% center;
                padding: 60px 7%;
            }

            .hero h1 {
                font-size: 40px;
            }

            .hero h2 {
                font-size: 21px;
            }

            .hero p {
                font-size: 16px;
            }

            section {
                padding: 60px 7%;
            }
        }

    </style>
</head>

<body>

    <!-- NAVIGATION -->
    <header>
        <h2>MY CREATIVE SELF.</h2>

        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#interests">Interests</a>
            <a href="#goals">Goals</a>
        </nav>
    </header>


    <!-- HOME / HERO -->
    <section class="hero" id="home">

        <p class="welcome">WELCOME TO MY PERSONAL WEBSITE</p>

        <h1>Hello, I'm <span>Mark!</span></h1>

        <h2>Creative Mind. Business Heart.</h2>

        <p>
            I am a curious and creative individual who loves
            exploring new ideas, meeting people, and turning
            opportunities into something meaningful.
        </p>

        <a href="#about" class="btn">Discover More</a>

    </section>


    <!-- ABOUT ME -->
    <section class="about" id="about">

        <h2 class="heading">About Me</h2>

        <p>
            I am currently a student at the University of Batangas,
            pursuing a Bachelor of Science in Business Administration
            major in Financial Management (BSBA-FM).

            As a college student, I am continuously developing my
            knowledge and skills in finance, business, and financial
            decision-making. I consider myself a curious, creative,
            and detail-oriented individual who enjoys learning new
            things, exploring opportunities, and connecting with
            different people.

            Through my studies, I aim to become financially
            knowledgeable, build a successful business in the future,
            and achieve my personal and professional goals.
        </p>

    </section>


    <!-- MY INTERESTS -->
    <section id="interests">

        <h2 class="heading">My Interests</h2>

        <div class="cards">

            <div class="card">
                <h3>💡 Creativity</h3>
                <p>
                    I love creating ideas and finding unique
                    ways to solve problems.
                </p>
            </div>

            <div class="card">
                <h3>💼 Business</h3>
                <p>
                    I enjoy learning about business, money
                    management, and entrepreneurship.
                </p>
            </div>

            <div class="card">
                <h3>🏍️ Motorcycles</h3>
                <p>
                    I enjoy riding motorcycles and exploring
                    new places.
                </p>
            </div>

            <div class="card">
                <h3>🤝 Socializing</h3>
                <p>
                    I love meeting new people, building
                    connections, and sharing experiences.
                </p>
            </div>

        </div>

    </section>


    <!-- MY GOALS -->
    <section class="about" id="goals">

        <h2 class="heading">My Goals & Dreams</h2>

        <p>
            My goal is to finish my college degree, build a
            successful business, and become financially stable.
            I want to make my family proud and use my knowledge
            and experiences to inspire other young entrepreneurs
            to pursue their dreams.
        </p>

    </section>


    <!-- PERSONAL QUOTE -->
    <div class="quote">

        <h2>"Dream big. Start small. Keep creating."</h2>

        <p>
            Every great idea begins with a curious mind.
        </p>

    </div>


    <!-- FOOTER -->
    <footer>

        <p>
            © 2026 My Creative Self | Made with Creativity ❤️
        </p>

    </footer>

</body>
</html>
