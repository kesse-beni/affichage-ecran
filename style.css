/* Réinitialisation de base */
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

/* Forcer le mode plein écran strict sans défilement */
body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background-color: #11141a;
    color: #ffffff;
    width: 100vw;
    height: 100vh;
    overflow: hidden;
    padding: 20px;
    padding-bottom: 80px; /* Laisse de la place pour le bandeau du bas */
}

/* Grille de mise en page */
.dashboard {
    display: grid;
    grid-template-columns: 2fr 1fr; /* Gauche plus large que droite */
    grid-template-rows: 80px 1fr;   /* Hauteur du header fixe, le reste prend l'espace */
    gap: 20px;
    width: 100%;
    height: 100%;
}

/* Style commun à tous les blocs (Widgets) */
.widget {
    background-color: #1e2330;
    border-radius: 12px;
    padding: 25px;
    border: 1px solid #2d3548;
}

/* Bloc Entête */
.header-widget {
    grid-column: span 2; /* Prend toute la largeur */
    display: flex;
    justify-content: space-between;
    align-items: center;
}

#clock {
    font-size: 2rem;
    font-weight: bold;
    color: #00adb5;
}

/* Bloc Central Principal */
.main-widget h2, .side-widget h2 {
    color: #00adb5;
    margin-bottom: 15px;
    font-size: 1.8rem;
}

.main-widget p {
    font-size: 1.5rem;
    line-height: 1.6;
}

/* BANDEAU DÉFILANT */
.ticker-container {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100vw;
    background-color: #00adb5;
    color: #11141a;
    overflow: hidden;
    white-space: nowrap;
    padding: 15px 0;
    font-size: 1.6rem;
    font-weight: bold;
    box-shadow: 0 -5px 15px rgba(0,0,0,0.3);
}

.ticker-text {
    display: inline-block;
    padding-left: 100%; 
    animation: defilement 25s linear infinite; /* 25 secondes pour traverser l'écran */
}

@keyframes defilement {
    0% { transform: translate3d(0, 0, 0); }
    100% { transform: translate3d(-100%, 0, 0); }
}
