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

**Lutte** — La prog de préparation physique de Mathias (10 séances : force et hypertrophie, endurance de force, explosivité, anaérobie lactique), consultable bloc par bloc : séries, reps, charges, durées, consignes d'exécution. Filtre par catégorie, chrono lançable sur les exercices minutés, et journal des séances faites. Chaque exercice qui tombe dans la zone rouge est signalé à l'endroit où il apparaît, et les séances concernées sont marquées dans la liste.

## Illustrations

Les exercices sont illustrés par trois sources, toutes embarquées dans `index.html` :

- **11 schémas en SVG** dessinés pour cette app, pour les positions que le texte décrit mal — garde Greco, saisie papillon, pont de nuque, pompes coréennes, step-pompes, pompes varan, landmine, moulin, ball slam à genou, SDT contre mur, tapis en garde. Silhouettes pleines, position de départ en pointillé pour les mouvements, et suivi du thème clair/sombre. Ce sont des repères de position, pas une démonstration technique.
- **11 photos de Wikimedia Commons** sous licence libre (domaine public, CC BY 2.0, CC BY-SA 3.0 et 4.0), vérifiées une par une et créditées dans l'app comme ici.
- **4 visuels extraits des PDF d'origine** de la prog (tirage front sur banc, rowing avec serviette, SDT Azeri, Zercher sur chaise romaine).

Un exercice sans illustration juste reste sans illustration : une image fausse, ou qu'on ne comprend pas, apprend un geste faux. C'est pourquoi la moitié des mouvements — surtout le jargon du circuit cubain et du circuit géorgien — n'en ont pas. Trois candidates ont été écartées pour cette raison :

- un « rowing inversé » (`Body-row-1.png`) que la recherche renvoyait pour « tractions » ;
- un « tapis de course » qui était un tapis de captation vidéo pour studio ;
- le schéma de la prise alternée, deux mains sur une barre, illisible à cette taille après deux tentatives.

Le détail des auteurs et des licences est dans l'app, onglet Lutte, section « Illustrations — provenance et licences ». Les images pèsent ~335 Ko en base64 ; `index.html` fait 467 Ko.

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

Ces séances sont intégrées à l'app dans l'onglet **Lutte** : `programmes.json` y est embarqué tel quel, pour que l'app reste un fichier unique sans requête réseau. Le dossier `reference/` garde les sources lisibles hors de l'app (Markdown + PDF d'origine).

⚠️ Plusieurs de leurs mouvements (arraché, épaulé, dips lestés en grande amplitude) figurent précisément dans la zone rouge de ce programme-ci, construit autour d'une épaule à protéger. L'app le signale exercice par exercice plutôt que de mélanger les deux logiques.
