# Programmes lutte — Mathias (matériel de référence)

Transcription des 10 PDF de préparation physique (lutte / sports de combat) écrits pour
**Mathias**. C'est du matériel source : ces séances ne sont **pas** celles de l'app
`index.html` à la racine, qui est l’app coach muscu & padel.

Pour chaque séance : un Markdown lisible + une entrée structurée dans `programmes.json`.
Les PDF d'origine sont conservés non modifiés dans `sources/`.

## Arborescence

```
programmes/        Une séance par fichier Markdown (front matter YAML + contenu)
programmes.json    Les 10 séances structurées (blocs, exercices, reps, durées, charges)
sources/           Les PDF d'origine, non modifiés
```

## Les 10 séances

| ID | Séance | Catégorie | Source |
| --- | --- | --- | --- |
| `force-02` | [Force – Hypertrophie Lutte & Prévention](programmes/force-02-hypertrophie-lutte-prevention.md) | Force | `sources/FORCE_2.pdf` |
| `force-03` | [Endurance de force – lutte](programmes/force-03-endurance-de-force.md) | Endurance de force | `sources/FORCE_3.pdf` |
| `force-04` | [Force – Hypertrophie](programmes/force-04-hypertrophie.md) | Force | `sources/FORCE_4.pdf` |
| `force-05` | [Force / endurance de force + Circuit géorgien](programmes/force-05-endurance-circuit-georgien.md) | Endurance de force | `sources/FORCE_5.pdf` |
| `force-08` | [Force & Volume – Haut du corps / Poignets / Grip](programmes/force-08-haut-du-corps-poignets-grip.md) | Force | `sources/FORCE_8.pdf` |
| `explo-03` | [Explosivité – Puissance, Dos & Coordination](programmes/explosivite-03-puissance-dos-coordination.md) | Explosivité | `sources/EXPLO_3E.pdf` |
| `explo-07` | [Full Body – Puissance & Explosivité (lutte)](programmes/explosivite-07-full-body-lutte.md) | Explosivité | `sources/EXPLO_7E.pdf` |
| `lactique-02` | [Anaérobie lactique](programmes/lactique-02-anaerobie.md) | Lactique | `sources/LACTIQUE_2.pdf` |
| `lactique-cardio` | [Lactique Cardio – Circuit cubain](programmes/lactique-cardio.md) | Lactique | `sources/LACTIQUE_CARDIO.pdf` |
| `lactique-piste` | [Lactique – Piste 400 m](programmes/lactique-piste-400m.md) | Lactique | `sources/LACTIQUE_PISTE_400M.pdf` |

## Format des données

`programmes.json` : `{ version, athlete, discipline, categories[], seances[] }`.

Chaque séance porte un `id`, un `titre`, une `categorie`, le chemin de son `markdown` et de
sa `source`, puis selon les cas `objectif`, `echauffement[]`, `blocs[]`,
`charges_attendues`, `conseils[]` et `retour_au_calme[]`.

Un bloc décrit son volume avec `tours`, `series`, `matches` ou `passages`, et contient soit
`exercices[]`, soit `supersets[]` (listes d'exercices à enchaîner), soit `sous_blocs[]`.
Un exercice utilise les champs utiles parmi `reps`, `reps_par_serie`, `series`, `duree_sec`,
`repetitions`, `effort_sec`, `repos_sec`, `charge_kg`, `intensite`, `objectif` et `note`.

Les champs sont volontairement optionnels : les séances d'origine ne décrivent pas toutes
leur volume de la même manière, et rien n'a été inventé pour combler les trous.

## Note sur la transcription

Les Markdown reprennent le contenu des PDF à l'identique (ordre des blocs, reps, charges,
consignes), avec seulement la mise en forme nettoyée. Deux précisions déduites de la
structure des sources, signalées ici par honnêteté :

- `lactique-cardio` : chaque « match » du circuit cubain est écrit deux fois dans le PDF
  avec une pause de 30 sec entre les deux — transcrit comme 2 passages de la même série.
- `force-05` : le PDF écrit « Ketlle » et « Lado.K », corrigés en « kettlebell » et
  « Lado K. ».
