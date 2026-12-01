# Coach — Muscu & Padel

Application web personnelle de suivi d'entraînement : un module musculation orienté prise de masse fonctionnelle, un module padel de progression et de suivi de matchs.

Un seul fichier, `index.html`. Pas de dépendance, pas de build, pas de serveur : tu l'ouvres dans un navigateur et ça marche. Les données restent dans le `localStorage` de l'appareil et ne sortent jamais.

## Utilisation

Ouvre `index.html` dans un navigateur, ou sers le dossier :

```bash
python3 -m http.server 8777 --directory .
```

Export et import des données en JSON depuis l'onglet Stats — c'est le seul moyen de passer d'un appareil à l'autre.

## Ce que fait l'app

**Muscu** — 4 séances en rotation (Tirage, Poussée, Bas du corps, Bras & densité). Saisie charge × reps série par série, minuteur de repos, et une suggestion de progression calculée sur la dernière performance de chaque exercice (double progression : on monte la charge quand toutes les séries touchent le plafond de la fourchette).

**Padel** — Plan en 4 blocs de deux semaines : sortie de vitre, lob, bandeja, volée bloc & jeu de binôme. Chaque bloc a ses drills, son critère de validation et son erreur classique. Après chaque match, huit chiffres notés ; l'app en déduit l'axe de travail prioritaire sur les cinq dernières sessions.

**Nutrition** — Cible calorique et protéique, moyenne glissante sur 7 jours, courbe de poids avec moyenne mobile et lecture de tendance.

**Stats** — Volume de séries par groupe musculaire face aux cibles hebdomadaires, ratio tirage/poussée, records, historique.

## Les contraintes du programme

Le contenu n'est pas générique : il est calé sur un profil précis (1m75, ~70 kg, footballeur, antécédent de luxations d'épaule) et sur un objectif de prise de masse propre sans rechute.

- **Ratio 60 % tirage / 40 % poussée** en séries hebdomadaires. Le dos et l'arrière d'épaule stabilisent la tête humérale ; c'est ce qui permet de charger les pecs. L'app affiche le ratio en continu.
- **Blindage d'épaule** de 5 minutes avant chaque séance haut du corps (coiffe, trapèze inférieur, serratus).
- **Zone rouge** : sept mouvements exclus, chacun avec sa raison et son alternative.
- **Amplitude de poussée** limitée à la ligne du torse.
- **Bas du corps en mode prévention** (unilatéral, nordic hamstring, Copenhagen) — le volume de jambes vient du terrain.
- **Mode Éco** : version courte de chaque séance, exercices prioritaires seulement, sans casser le ratio.

## Technique

HTML/CSS/JS vanilla dans un fichier unique. Thèmes clair et sombre suivant le réglage du système, avec bascule manuelle. Graphiques en SVG généré à la volée. Aucune requête réseau.

## Matériel de référence

`reference/lutte-mathias/` contient la transcription de dix programmes de préparation physique de **lutte** écrits pour **Mathias** (force et hypertrophie, endurance de force, explosivité, anaérobie lactique), avec les PDF d'origine conservés tels quels. Chaque séance a un Markdown lisible et une entrée structurée dans `programmes.json`.

C'est de la documentation source, à part de l'app : elle ne décrit pas le programme ci-dessus et n'est pas chargée par `index.html`.

⚠️ Si ces séances servent un jour de base : plusieurs de leurs mouvements (arraché, épaulé, dips lestés en grande amplitude) figurent précisément dans la zone rouge de ce programme-ci, construit autour d'une épaule à protéger. Les deux logiques ne se mélangent pas telles quelles.
