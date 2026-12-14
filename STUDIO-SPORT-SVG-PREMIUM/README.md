# STUDIO SPORT IA — Premium SVG Motion Library

Bibliothèque de 32 overlays SVG conçus pour les films sportifs verticaux 9:16.

## Compatibilité avec l'importeur GitHub du logiciel

L'importeur parcourt les dossiers et synchronise les fichiers `.svg` (jusqu'à 60 fichiers, profondeur limitée).
Les SVG sont volontairement construits avec des formes vectorielles natives et un `viewBox="0 0 360 640"` transparent.

**Important :** le logiciel nettoie les SVG importés et retire notamment `<style>`, `<animate>` et `<animateTransform>`.
Les fichiers n'embarquent donc pas d'animation SMIL/CSS. Le mouvement est appliqué par le moteur d'animation du logiciel (draw, rise, pulse, slide, spin, scale), ce qui évite que l'assainissement supprime l'animation.

## Installation GitHub

1. Crée un dépôt GitHub public nommé `studio-sport-svg-premium`.
2. Décompresse cette archive.
3. Envoie le contenu du dossier `STUDIO-SPORT-SVG-PREMIUM` dans la racine du dépôt.
4. Dans le logiciel, ajoute une base avec :
   - Owner : ton identifiant GitHub
   - Repo : `studio-sport-svg-premium`
   - Path : `assets`
   - Branch : `main`
   - Jeton : vide pour un dépôt public
5. Clique « Ajouter & synchroniser ».

Le logiciel devrait détecter les dossiers `assets/*` et récupérer les SVG. Le nombre de fichiers est inférieur à la limite de 60.

## Catégories

- `sports` : football, basket, tennis, racing, combat, cyclisme, rugby, athlétisme, e-sport
- `tactique` : terrain, passes, focus, formation, momentum
- `stats` : chiffres, barres, jauges, progression, podium
- `badges` : champion, record, versus, breaking
- `overlays` : repères, vitesse, cadrage, éclair, waveform
- `frames` : cadre vertical, cinématique, scoreboard
- `transitions` : diagonale, radial, stries

## Licence

CC0 1.0 — contenu original fourni sans restriction d'utilisation. Vous pouvez modifier, redistribuer et intégrer ces fichiers.
