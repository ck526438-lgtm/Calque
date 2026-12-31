---
name: recreer-site
description: Recréer en HTML, CSS et JS la mise en page et le style d'un site à partir de son lien, avec une marque et des contenus propres à l'utilisateur. À utiliser dès que la demande est de cloner, copier, reproduire, refaire ou s'inspirer d'un site web, même sans le mot « skill ».
---

# Recréer un site à partir de son lien

## Entrées
- URL de référence
- Nom de la marque, logo, couleurs et textes de l'utilisateur
- L'utilisateur est-il propriétaire du site ou autorisé par écrit ? (oui/non)

## Règles
- Propriétaire ou autorisé : reproduction fidèle permise, avec ses fichiers.
- Sinon : reprendre la structure et les principes visuels seulement. Remplacer nom, logo, textes, images et icônes par des éléments originaux ou libres de droits.
- Ne jamais reproduire une page de connexion, de paiement, de banque ou d'opérateur Mobile Money d'un tiers. Ne jamais faire passer le site pour l'original.
- Ne pas contourner un accès protégé. Ne pas copier le code source propriétaire.

## Méthode
1. Analyser la page : captures à 390 px et 1440 px (Playwright si disponible). Si le lien est inaccessible, demander des captures, ne rien inventer.
2. Relever : grille, sections, typographies, couleurs, espacements, composants, animations.
3. Écrire un plan court et le système de design (variables CSS).
4. Coder : `index.html`, `style.css`, `script.js`. HTML sémantique, mobile d'abord, Flexbox/Grid, JavaScript sans framework.
5. Comparer les captures avec la référence et corriger les écarts de mise en page.
6. Vérifier : responsive, menu et boutons fonctionnels, aucune erreur console, images avec `alt`, contraste lisible.

## Livrable
Le dossier du site, un README (lancement, fichiers à personnaliser) et la liste de ce qui a été remplacé ou reste factice.
