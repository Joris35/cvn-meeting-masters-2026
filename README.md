# Meeting Maîtres CVN 2026
Projet distinct du Meeting Jeunes. GitHub Pages depuis la racine de main.
- Sources LiveFFN 95471 et 95628.
- Individuel : trois meilleurs scores valides, classement femmes/hommes par catégorie C0 et suivantes ; aucune fois moins de trois performances.
- Relais : chrono par catégorie R et épreuve, femmes/hommes/mixtes séparés.
- Worker indépendant : worker.js. API GET /api/results?competition=95471 ou 95628.
- Mise à jour toutes les 30 s, cache 60 s, conservation éventuelle de la dernière copie. Aucun identifiant secret dans le dépôt.
- Si une compétition mixte ne fournit pas le sexe, un classement non récompensé « Sexe à vérifier » est disponible. Pour une répartition fiable, ajouter une liste officielle roster.json dont chaque clé est NOM NORMALISE|année|CLUB NORMALISE et valeur F ou M, ou IUF si présent. Le fichier CSV local ne se synchronise pas aux autres appareils. Ne pas deviner d'après les prénoms.
- Le mode démonstration utilise uniquement des données fictives.
- Validation : node test.mjs. Les résultats restent provisoires ; vérifier les points C0 et le premier résultat réel samedi.
