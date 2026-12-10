# Calculateur Six Sigma · DPMO et DMAIC

Application web autonome en français pour explorer des indicateurs de performance et des outils d'amélioration des procédés.

## Utilisation
1. Ouvrir `index.html` dans un navigateur récent.
2. Choisir un outil dans la barre de navigation.
3. Modifier les valeurs ou coller ses propres données : les résultats se mettent à jour automatiquement.
4. Cliquer sur **Exporter PDF**, puis choisir « Enregistrer au format PDF » dans la boîte d'impression du navigateur.

Aucune donnée saisie n'est envoyée à un serveur. La police Google Fonts nécessite une connexion ; des polices de secours sont prévues.

## Fonctionnalités
- DPMO, DPU, DPO, rendement et niveau sigma.
- Comparaison avant/après avec test de deux proportions.
- Conversion niveau sigma ↔ DPMO.
- Diagramme de Pareto.
- Capabilité : Cp, Cpk et défauts attendus.
- Cartes de contrôle X̄/R et détection de signaux.
- RTY (Rolled Throughput Yield).
- Gage R&R par méthode moyenne-étendue simplifiée.
- Plan factoriel complet 2² ou 2³ : estimation des effets principaux et interactions.
- Diagramme d'Ishikawa organisé selon les 6M.
- Export PDF via la fonction d'impression du navigateur.

## Formats de données
- **Gage R&R** : `Pièce Opérateur mesure1 mesure2 ...` ; une ligne pour chaque combinaison pièce-opérateur.
- **DOE** : niveaux `-1` ou `+1`, puis réponse ; 4 lignes pour un plan 2² ou 8 lignes pour un plan 2³.
- **Ishikawa** : une cause par ligne dans chaque famille 6M.

## Limites méthodologiques
Les résultats du Gage R&R utilisent une méthode moyenne-étendue simplifiée ; une étude complète peut nécessiter une ANOVA et la vérification des hypothèses. Le module DOE estime les effets d'un plan factoriel complet 2²/2³, mais ne réalise pas l'ANOVA, la randomisation ou l'optimisation multi-réponses. Les signaux des cartes et les indices de capabilité doivent être interprétés selon le contexte industriel, la stabilité du procédé et la qualité des données.

## Déploiement
Pour un dépôt GitHub Pages, placer le fichier principal sous le nom `index.html` à la racine du dépôt. Ajouter ce `README.md` à la même racine.
