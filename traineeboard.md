
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>TraineeBoard | WiCS+ Europe</title>

    <style>
        .trainee-container {
            max-width: 1000px;
            margin: 40px auto;
            padding: 20px;
            font-family: inherit;
            line-height: 1.7;
        }

        .trainee-header {
            margin-bottom: 35px;
        }

        .trainee-header h1 {
            font-size: 2.4rem;
            margin-bottom: 10px;
        }

        .trainee-subtitle {
            font-size: 1.2rem;
            color: #70558a;
            font-weight: 500;
        }

        .trainee-resources {
            margin-top: 40px;
        }

        .resource-card {
            border: 1px solid #ded7e6;
            border-left: 5px solid #70558a;
            border-radius: 8px;
            padding: 28px;
            margin-bottom: 25px;
            background-color: #faf8fc;
            transition: box-shadow 0.2s ease;
        }

        .resource-card:hover {
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
        }

        .resource-card h3 {
            color: #59416f;
            margin-top: 0;
            font-size: 1.4rem;
        }

        .resource-button {
            display: inline-block;
            margin-top: 12px;
            padding: 10px 20px;
            background-color: #70558a;
            color: white;
            text-decoration: none;
            border-radius: 5px;
            font-weight: 500;
        }

        .resource-button:hover {
            background-color: #59416f;
            color: white;
        }

        .resource-button:focus-visible {
            outline: 3px solid #59416f;
            outline-offset: 4px;
        }

        @media (max-width: 600px) {
            .trainee-container {
                margin: 15px auto;
                padding: 15px;
            }

            .resource-card {
                padding: 20px;
            }
        }
    </style>
</head>

<body>

    <main class="trainee-container">

        <!-- TraineeBoard introduction -->

        <section class="trainee-header">

            <h1>TraineeBoard</h1>

            <p class="trainee-subtitle">
                Supporting the next generation of researchers
            </p>

            <p>
                The WiCS+ Europe TraineeBoard aims to support
                students and early-career researchers by fostering
                collaboration, sharing resources, and providing
                practical guidance for navigating a research career.
            </p>

            <p>
                Through community-driven initiatives, we aim to
                facilitate access to information, encourage knowledge
                sharing, and contribute to a more inclusive and
                supportive academic environment.
            </p>

        </section>

        <!-- Initiatives and resources -->

        <section class="trainee-resources">

            <h2>Our initiatives and resources</h2>

            <!-- PhD Application Guide -->

            <article class="resource-card">

                <h3>PhD Application Guide across Europe</h3>

                <p>
                    A collaborative initiative designed to support
                    prospective PhD applicants by providing
                    country-specific guidance on doctoral programs
                    across Europe.
                </p>

                <p>
                    Explore information on application procedures,
                    admission requirements, funding opportunities,
                    and examples of PhD programs, contributed by
                    researchers at different stages of their
                    academic careers.
                </p>

                <p>
                    This resource grows through contributions
                    from the research community.
                </p>

                <a href="phd-guide/" class="resource-button">
                    Explore the guide &rarr;
                </a>

            </article>

            <!-- Future initiatives can be added here -->

        </section>

    </main>

</body>

</html>

