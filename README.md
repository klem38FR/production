# Production

Outil de cabinet comptable, en application web installable (PWA) :

- suivi de la mise à jour mensuelle des dossiers Pennylane (étapes horodatées, tâches secondaires, journal) ;
- échéances fiscales (TVA, IS, CRL, CFE, CVAE, liasse) et calendrier ;
- fiches dossiers, contacts, organisation interne, listes de diffusion ;
- brouillons de mails `.eml` depuis un modèle ou par dépôt de pièces jointes ;
- mise en page personnalisable (dénomination, logo, couleurs) dans l’onglet Style.

## Données

L’application est livrée **sans aucune donnée** : ni dénomination, ni logo, ni couleurs de cabinet (palette neutre « Ardoise »), ni dossier, contact ou collaborateur. Seuls deux modèles de mail génériques sont proposés au premier lancement.

Toutes les données saisies restent **dans le navigateur de l’appareil** (localStorage, et IndexedDB pour les pièces jointes des modèles). L’application n’envoie rien elle-même à un serveur. Pensez à exporter régulièrement une sauvegarde (bouton « Exporter la sauvegarde »).

## Synchronisation SharePoint (facultative)

Dans Paramétrage › Synchronisation SharePoint, l’application peut lire et écrire dans un dossier SharePoint synchronisé sur le PC par OneDrive. Elle n’utilise ni déclaration Microsoft Entra, ni mot de passe, ni jeton : les accès sont ceux du dossier SharePoint. Chrome ou Edge sur ordinateur est nécessaire.

1. Dans SharePoint, créer un dossier réservé à l’application et n’y donner accès qu’aux personnes concernées (en modification).
2. Sur chaque poste : « Ajouter un raccourci à OneDrive » (ou « Synchroniser »), puis dans l’Explorateur de fichiers, clic droit › « Toujours conserver sur cet appareil ».
3. Dans l’application : « Choisir le dossier synchronisé… ». Le premier poste dépose ses données ; les suivants attendent la fin de la synchronisation OneDrive, puis choisissent « Charger les données partagées ».

Fonctionnement :

- un fichier `production_….json` par dossier client, plus un par rubrique (contacts, organisation, modèles, listes, collaborateurs et style) et par jeu de pièces jointes ;
- envoi environ 2 secondes après une modification, relecture toutes les 15 secondes (60 en arrière-plan) ; s’y ajoute le délai propre à OneDrive ;
- modifications simultanées fusionnées champ par champ ; si le même champ a changé des deux côtés, une valeur est conservée et l’autre est rappelée dans Paramétrage ;
- les suppressions s’appliquent à tous ; un fichier effacé à la main dans SharePoint est recréé ;
- l’expéditeur des brouillons et le thème restent propres à chaque poste ;
- l’adresse SharePoint et le dossier choisi restent dans le navigateur, jamais dans le dépôt ni dans les exports.

Les données partagées et la copie de chaque navigateur ne sont pas chiffrées par l’application. Retirer un accès SharePoint n’efface pas la copie déjà présente sur un poste.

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
