# Transport-Tracking-Website
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>TransitNow - Transport Tracking</title>

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Header -->
    <header>
        <a class="brand" href="index.php">
            Transit<span>Now</span>
        </a>

        <nav>
            <a href="#tracking">Tracking</a>
            <a href="#about">About</a>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero">

        <div>
            <p class="tag">SMART CITY • STUDENT DEMO</p>

            <h1>
                Track your transport.
                <br>
                <span>Plan your journey.</span>
            </h1>

            <p>
                Check sample locations for metro, buses and trains.
            </p>

            <a class="button" href="#tracking">
                Track transport
            </a>
        </div>

        <div class="bus">
            🚍
        </div>

    </section>

    <!-- Transport Tracking -->
    <main id="tracking" class="section">

        <div class="heading">

            <div>
                <p class="tag">TRANSPORT TRACKING</p>
                <h2>Transport in the city</h2>
            </div>

            <!-- Search Form -->
            <form method="get" action="index.php">

                <input
                    type="search"
                    name="search"
                    placeholder="Search bus, metro, train"
                >

                <button type="submit">
                    Search
                </button>

            </form>

        </div>

        <!-- Transport Cards -->
        <div class="cards">

            <!-- Metro -->
            <article class="card">

                <div class="top">
                    <span class="icon">🚇</span>
                    <span class="status">On time</span>
                </div>

                <p class="line">Line 1</p>

                <h3>Metro</h3>

                <p>Tunis Marine → Ben Arous</p>

                <div class="location">
                    <small>Sample location</small>
                    <strong>📍 Place Barcelone</strong>
                </div>

                <div class="bottom">
                    <small>Estimated delay</small>
                    <b>0 min</b>
                </div>

                <button class="details-button" type="button">
                    View details
                </button>

                <p class="details" hidden>
                    Sample data only. This is not a real GPS location.
                </p>

            </article>

            <!-- Bus -->
            <article class="card">

                <div class="top">
                    <span class="icon">🚌</span>
                    <span class="status">On time</span>
                </div>

                <p class="line">Bus 20</p>

                <h3>Bus</h3>

                <p>Tunis → Ariana</p>

                <div class="location">
                    <small>Sample location</small>
                    <strong>📍 Avenue Habib Bourguiba</strong>
                </div>

                <div class="bottom">
                    <small>Estimated delay</small>
                    <b>2 min</b>
                </div>

                <button class="details-button" type="button">
                    View details
                </button>

                <p class="details" hidden>
                    Sample data only. This is not a real GPS location.
                </p>

            </article>

            <!-- Train -->
            <article class="card">

                <div class="top">
                    <span class="icon">🚆</span>
                    <span class="status delay">Delayed</span>
                </div>

                <p class="line">Suburban train</p>

                <h3>Train</h3>

                <p>Tunis → La Marsa</p>

                <div class="location">
                    <small>Sample location</small>
                    <strong>📍 La Goulette</strong>
                </div>

                <div class="bottom">
                    <small>Estimated delay</small>
                    <b>8 min</b>
                </div>

                <button class="details-button" type="button">
                    View details
                </button>

                <p class="details" hidden>
                    Sample data only. This is not a real GPS location.
                </p>

            </article>

        </div>

        <p class="note">
            Demo only: locations and delays are simulated,
            not real-time.
        </p>

    </main>

    <!-- About Section -->
    <section id="about" class="about">

        <p class="tag">ABOUT</p>

        <h2>Travel with more information</h2>

        <p>
            This student project demonstrates a simple
            transport information interface.
        </p>

    </section>

    <!-- Footer -->
    <footer>
        <p>© 2026 TransitNow — Student project</p>
    </footer>

    <!-- JavaScript -->
    <script src="script.js"></script>

    function voirDetails(index) {
    const transport = transports[index];

    alert(
        "Transport : " + transport.nom +
        "\nDépart : " + transport.depart +
        "\nArrivée : " + transport.arrivee +
        "\nLocalisation : " + transport.localisation +
        "\nStatut : " + transport.statut
    );
}

// Affichage au chargement
afficherTransports(transports);



2. Les éléments HTML nécessaires
في fichier index.php ولا index.html، لازم يكون عندك العناصر هاذم باش JavaScript يخدم:

<h1>Transport Tracking</h1>

<input
    type="text"
    id="recherche"
    placeholder="Rechercher un transport..."
    oninput="rechercherTransport()"
>

<button onclick="filtrerTransport('Tous')">
    Tous
</button>

<button onclick="filtrerTransport('Metro')">
    Metro
</button>

<button onclick="filtrerTransport('Bus')">
    Bus
</button>

<button onclick="filtrerTransport('Train')">
    Train
</button>

<div id="transports"></div>

<script src="script.js"></script>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Style général */
body {
    font-family: Arial, sans-serif;
    background-color: #f1f5f9;
    color: #1e293b;
    line-height: 1.6;
}

/* En-tête */
header {
    background-color: #0f172a;
    color: white;
    padding: 25px;
    text-align: center;
}

header h1 {
    font-size: 30px;
    margin-bottom: 10px;
}

header p {
    color: #cbd5e1;
}

/* Contenu principal */
main {
    width: 90%;
    max-width: 1100px;
    margin: 30px auto;
}

/* Barre de recherche */
#recherche {
    width: 100%;
    padding: 15px;
    margin-bottom: 20px;
    border: 1px solid #cbd5e1;
    border-radius: 8px;
    font-size: 16px;
    outline: none;
}

#recherche:focus {
    border-color: #2563eb;
    box-shadow: 0 0 5px #93c5fd;
}

/* Boutons de filtrage */
button {
    background-color: #2563eb;
    color: white;
    border: none;
    padding: 12px 20px;
    margin: 5px;
    border-radius: 6px;
    cursor: pointer;
    font-size: 15px;
    transition: 0.3s;
}

button:hover {
    background-color: #1d4ed8;
    transform: translateY(-2px);
}

/* Liste des transports */
#transports {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    margin-top: 25px;
}

/* Carte transport */
.transport-card {
    background-color: white;
    padding: 20px;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    border-left: 5px solid #2563eb;
    transition: 0.3s;
}

.transport-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 18px rgba(0, 0, 0, 0.12);
}

.transport-card h3 {
    color: #2563eb;
    margin-bottom: 15px;
    font-size: 22px;
}

.transport-card p {
    margin-bottom: 8px;
    color: #475569;
}

/* Bouton détails */
.transport-card button {
    width: 100%;
    margin: 15px 0 0;
}

/* Pied de page */
footer {
    background-color: #0f172a;
    color: white;
    text-align: center;
    padding: 20px;
    margin-top: 40px;
}

/* Responsive - téléphone */
@media (max-width: 600px) {
    header h1 {
        font-size: 24px;
    }

    main {
        width: 95%;
    }

    #transports {
        grid-template-columns: 1fr;
    }

    button {
        padding: 10px 15px;
    }
}
<?php

// Liste des transports (données de démonstration)
$transports = [
    [
        "nom" => "Metro 1",
        "type" => "Metro",
        "depart" => "Tunis Marine",
        "arrivee" => "Ben Arous",
        "heure" => "08:30",
        "statut" => "En cours",
        "localisation" => "Tunis"
    ],
    [
        "nom" => "Bus 20",
        "type" => "Bus",
        "depart" => "Tunis",
        "arrivee" => "Ariana",
        "heure" => "09:00",
        "statut" => "En route",
        "localisation" => "Ariana"
    ],
    [
        "nom" => "Train TGM",
        "type" => "Train",
        "depart" => "Tunis",
        "arrivee" => "La Marsa",
        "heure" => "09:30",
        "statut" => "Disponible",
        "localisation" => "La Marsa"
    ]
];

// Récupérer la recherche
$recherche = $_GET["recherche"] ?? "";

// Récupérer le type choisi
$type = $_GET["type"] ?? "Tous";

// Filtrer les transports
$resultats = [];

foreach ($transports as $transport) {

    $correspondRecherche =
        $recherche === "" ||
        stripos($transport["nom"], $recherche) !== false ||
        stripos($transport["depart"], $recherche) !== false ||
        stripos($transport["arrivee"], $recherche) !== false;

    $correspondType =
        $type === "Tous" ||
        $transport["type"] === $type;

    if ($correspondRecherche && $correspondType) {
        $resultats[] = $transport;
    }
}

?>

</body>
</html>
