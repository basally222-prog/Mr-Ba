# Mon Premier Site Web

Bienvenue sur mon premier site web ! 🌐

Ce projet contient :
- `index.html` : la page principale du site
- `README.md` : ce fichier d’information
- Un environnement prêt pour coder HTML, CSS et JS

## Instructions

1. Ouvrez `index.html` pour voir le site.
2. Modifiez `index.html` pour ajouter votre contenu.
3. Ajoutez vos fichiers CSS et images dans le même dossier.
            4. Publiez le site sur GitHub Pages ou Replit pour 
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mon Premier Site</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f9f9f9;
        }
        header {
            background-color: #4CAF50;
            color: white;
            padding: 20px;
            text-align: center;
        }
        nav a {
            margin: 0 15px;
            text-decoration: none;
            color: white;
            font-weight: bold;
        }
        nav {
            background-color: #333;
            text-align: center;
            padding: 10px 0;
        }
        main {
            padding: 20px;
        }
        footer {
            text-align: center;
            padding: 10px;
            background-color: #4CAF50;
            color: white;
        }
        button {
            padding: 10px 20px;
            background-color: #4CAF50;
            border: none;
            color: white;
            font-size: 16px;
            cursor: pointer;
            border-radius: 5px;
        }
        button:hover {
            background-color: #45a049;
        }
    </style>
</head>
<body>
    <header>
        <h1>Bienvenue sur mon site web !</h1>
    </header>
    <nav>
        <a href="#">Accueil</a>
        <a href="#">À propos</a>
        <a href="#">Contact</a>
    </nav>
    <main>
        <h2>Ma première section</h2>
        <p>Voici mon premier site web créé avec HTML et CSS. 🎉</p>
        <button onclick="alert('Bienvenue sur mon site !')">Cliquez-moi</button>
    </main>
    <footer>
        &copy; 2026 Mon Premier Site Web
    </footer>
</body>
</html>