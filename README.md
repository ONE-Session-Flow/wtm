# Meeting Timing Manager (app installable)

Page d'installation de Meeting Timing Manager sur téléphone : minutage de l'étude de La Tour de Garde. Chrome l'installe
comme une application (icône, plein écran) et y affiche l'app, servie par Google Apps Script. On s'y connecte avec
son adresse e-mail (code reçu par mail), sur invitation seulement.

- `index.html` : l'app en pleine page, dans un cadre ; garde l'écran allumé pendant le direct quand l'app le demande.
- `manifest.webmanifest` : nom, icônes, affichage plein écran.
- `sw.js` : garde la page et les icônes pour un lancement rapide ; l'app passe toujours par le réseau.
- `icons/` : chronomètre sur fond bleu, en carré arrondi et en version ronde (sources `icon.svg`, `maskable.svg`).

Installer : ouvrir la page dans Chrome sur Android, menu ⋮, "Installer l'application".
