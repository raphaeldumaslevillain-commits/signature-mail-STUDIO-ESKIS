# Signature mail · Studio Eskis

Signature éditoriale inspirée des références : contraste noir et blanc, logo original, nom sur deux lignes, portrait et filet noir. Le portrait est uniquement recadré et redimensionné ; aucun trait du visage n'est retouché.

## Fichiers

- **signature.html** : version à installer. Les images sont chargées par des liens HTTPS publics et les coordonnées restent du texte sélectionnable.
- **apercu-autonome.html** : aperçu autonome avec images incorporées, consultable sans connexion. Ne pas utiliser cette version pour installer la signature dans Gmail ou Outlook.
- **signature-local.html** : aperçu avec les fichiers du dossier `assets` ; garder ce dossier à côté.
- **signature.txt** : version texte.
- **assets/logo.svg** : logo vectoriel extrait de la zone visible du SVG d'origine, sans les éléments hors plan de travail.
- **assets/logo-white.png** : logo blanc sur fond noir pour la messagerie.
- **assets/portrait.jpg** : portrait recadré et optimisé.

## Installation

1. Télécharger puis ouvrir **signature.html** dans Safari, Chrome ou Firefox. Vérifier que les deux images se chargent.
2. Copier tout le rendu affiché avec **Cmd+A**, puis **Cmd+C** (Windows : **Ctrl+A**, **Ctrl+C**). Ne pas copier le code source.
3. Coller dans le champ de signature de la messagerie avec **Cmd+V**. Utiliser un collage normal pour conserver la mise en forme.
4. Activer la signature pour les nouveaux messages et, si souhaité, pour les réponses.
5. Envoyer un mail de test à soi-même puis vérifier les liens et l'affichage sur ordinateur et téléphone.

Dans Gmail : Paramètres → Voir tous les paramètres → Général → Signature → Créer → coller → choisir les valeurs par défaut → Enregistrer les modifications.

Dans Outlook : ouvrir les paramètres et rechercher « Signature » ou « Signatures », créer une signature, coller puis l'affecter au compte concerné.

## Coordonnées intégrées

Raphaël Dumas Levillain · Fondateur & directeur artistique  
contact@studio-eskis.fr · 06 62 45 20 21  
https://studio-eskis.fr

## Format et vérification

Largeur : 600 px. Mise en page avec tableaux de présentation, styles directement dans les balises, polices système Arial/Helvetica et images PNG/JPEG. Pas de JavaScript, de police externe, de flexbox, de grille CSS, ni d'image en base64 dans la version à installer. Les images ont des dimensions explicites et un texte alternatif.

Le code, les dimensions des images et les destinations des liens ont été contrôlés. Aucun test d'envoi réel dans Gmail, Outlook ou Apple Mail n'a été effectué. La prévisualisation par le navigateur local n'était pas disponible dans cet environnement. Les messageries peuvent appliquer leur propre mode sombre, redimensionnement mobile ou blocage des images distantes ; les coordonnées restent lisibles si les images sont masquées.

Les images de la version à installer sont liées à un commit GitHub précis pour éviter une dépendance au nom de la branche. Pour changer le portrait ou le logo, mettre à jour ces URLs dans le HTML.
