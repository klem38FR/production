# Production

Outil de cabinet comptable, en application web installable (PWA) :

- suivi de la mise à jour mensuelle des dossiers Pennylane (étapes horodatées, tâches secondaires, journal) ;
- échéances fiscales (TVA, IS, CRL, CFE, CVAE, liasse) et calendrier ;
- fiches dossiers, contacts, organisation interne, listes de diffusion ;
- brouillons de mails `.eml` depuis un modèle ou par dépôt de pièces jointes ;
- mise en page personnalisable (dénomination, logo, couleurs) dans l’onglet Style.

## Données

L’application est livrée **sans aucune donnée** : ni dénomination, ni logo, ni couleurs de cabinet (palette neutre « Ardoise »), ni dossier, contact ou collaborateur. Seuls deux modèles de mail génériques sont proposés au premier lancement.

Toutes les données saisies restent **dans le navigateur de l’appareil** (localStorage, et IndexedDB pour les pièces jointes des modèles). Rien n’est envoyé à un serveur. Pensez à exporter régulièrement une sauvegarde (bouton « Exporter la sauvegarde »).

## Installation

Publier le dépôt avec GitHub Pages (Settings › Pages › branche `main`, dossier `/`), ouvrir l’adresse obtenue puis « Installer l’application » dans le navigateur (Chrome, Edge) ou « Sur l’écran d’accueil » (Safari iOS).

## Hors ligne

Le service worker (`sw.js`) met en cache l’application et les bibliothèques chargées depuis cdnjs (JSZip, PDF.js, SheetJS, jsPDF). Elles sont téléchargées au premier lancement en ligne ; l’application fonctionne ensuite sans connexion.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Application complète |
| `manifest.webmanifest` | Manifeste PWA |
| `sw.js` | Service worker (cache hors ligne) |
| `icons/` | Icônes neutres |

Après une modification de l’application, incrémenter `VERSION` dans `sw.js`.
