# ProspectPro – Version 1.0

Prototype web/PWA de gestion de prospects, adapté au mobile et à l'ordinateur.

## Fonctions disponibles
- Ajouter, modifier et supprimer des entreprises
- Recherche et filtre par statut
- Tableau de bord et liste de relances
- Import CSV (séparateur virgule ou point-virgule)
- Export CSV compatible avec Excel et LibreOffice
- Sauvegarde locale dans le navigateur
- Installation PWA et cache hors ligne simple

## Limites importantes
Cette version ne possède pas encore de comptes utilisateurs, de synchronisation cloud, de paiement, d'essai automatique de 7 jours ni de recherche web automatique. Les données restent dans le navigateur de l'appareil. Effacer les données du navigateur peut les supprimer : exportez régulièrement vos données. N'y stockez pas de données sensibles.

## Mise en ligne gratuite avec GitHub Pages
1. Créez ou connectez-vous à https://github.com
2. Créez un dépôt public nommé `prospectpro`.
3. Décompressez l'archive et envoyez `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg` et `README.md` à la racine du dépôt.
4. Dans le dépôt : Settings > Pages.
5. Dans « Build and deployment », choisissez « Deploy from a branch ».
6. Sélectionnez `main` et `/ (root)`, puis Save.
7. Attendez la publication. L'adresse sera de la forme `https://VOTRE-PSEUDO.github.io/prospectpro/`.
8. Ouvrez cette adresse sur Android dans Chrome. Menu ⋮ > « Installer l'application » ou « Ajouter à l'écran d'accueil ».

## Utilisation
- Cliquez sur « Nouveau prospect » pour créer une fiche.
- Utilisez « Import / Export » pour importer votre CSV.
- Pour sauvegarder vos données, exportez régulièrement le CSV.
- Pour déplacer des données vers un autre appareil, exportez puis importez le CSV sur l'autre appareil.

## Format CSV attendu
Colonnes reconnues (les accents et majuscules sont tolérés) :
`entreprise;contact;email;telephone;ville;secteur;statut;prochaine_relance;notes`

Statuts :
`À contacter`, `Contacté`, `Relance à faire`, `Intéressé`, `Client signé`, `Non intéressé`.

## Prochaine étape de développement
Ajouter Supabase Auth + base de données avec séparation stricte des données par utilisateur (RLS), puis système d'essai de 7 jours et paiement récurrent via un prestataire de paiement. Ne jamais intégrer de clé secrète Supabase/service role ou clé privée de paiement dans le code front-end.
