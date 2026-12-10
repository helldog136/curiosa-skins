# Globe-trotter

Un carnet de terrain posé sur un sol de forêt : des crêtes dans la brume, des courbes de niveau, des fougères, des traces de sabots dans la boue et un bord de page déchiré.

**Pour qui ?** Pour un site de nature, de randonnée, d'observation des animaux, de voyage, de photographie ou de carnets de bord, qui aime une ambiance calme et faite à la main.

## Ce que ce skin change

- Les couleurs : en mode clair, le papier d'un carnet de terrain sur un sol de mousse, avec un ciel d'aube ; en mode sombre, la forêt à la tombée de la nuit, avec un reste de lueur ambrée à l'horizon. Les deux modes sont dessinés, pas inversés.
- Les lettres : un texte à empattements humanistes pour lire, des titres soulignés d'un coup de pinceau, de petites étiquettes à chasse fixe pour le menu et les notes. Tout vient des polices du système, sauf les cartes de carrousel du blog (Source Serif 4, embarquée).
- La mise en page : un en-tête avec un ciel, trois ou quatre plans de crêtes et de sapins dans la brume, une envolée d'oiseaux et une boussole ; la page de contenu est une feuille de papier posée sur le sol, au bord supérieur déchiré, avec sa tranche de feuilles ; au pied de la page, des herbes folles devant un sous-bois sombre.
- Les détails : des fiches de relevé un peu de travers, retenues par un ruban adhésif de longueur et de place différentes, des boutons en plaquettes de bois peint, des coins taillés à la main (aucun n'est identique), une piste de sabots qui sort de la brume pour séparer les sections, un appel à l'action sur un camouflage de forêt.
- Le mouvement : l'envolée d'oiseaux dérive très lentement, seulement si votre appareil n'a pas demandé moins de mouvement.

## Ce que ce skin ne change pas

Aucun texte, aucun lien, aucun bouton n'est ajouté, retiré ou déplacé dans le code : seul l'aspect change. Le nom « Curiosa » du pied de page garde toujours son rendu de marque. Vous pouvez changer de skin quand vous voulez, sans rien perdre.

## Clair et sombre

Le skin suit le mode de l'appareil, et le public peut choisir « Clair », « Sombre » ou « Automatique » avec la petite bascule de l'en-tête. Les deux modes respectent le contraste AA.

## Polices et images

Une seule famille est embarquée, pour les cartes de carrousel du blog seulement : Source Serif 4, régulier et gras (SIL OFL 1.1, licence dans `LICENSES/`). Le reste du skin utilise les polices du système ; rien n'est chargé depuis un autre site. Les images (crêtes, courbes de niveau, oiseaux, fougère, traces, herbes, boussole, bord déchiré, trait de pinceau, papier, camouflage) sont des dessins écrits par programme pour ce skin (tracés irréguliers construits dès le départ, graine fixe, bruit cohérent), sans élément tiers : domaine public (CC0). La plupart sont des masques vectoriels que le skin colore avec les couleurs de chaque mode. Licences : dossier `LICENSES/`. Aucune marque, aucun logo, aucune œuvre existante.

## Côté technique

Skin au format du contrat 4 de Curiosa (`skin.json`, `tokens.json`, `skin.css`). Contrôle : `npm run skin:check -- skins/globe-trotter --visual --strict` depuis le cœur de Curiosa. Licence du skin : CC0-1.0 (fichier `LICENSE`).

## Personnalisation (1.1.0, Curiosa 0.44.0 ou plus)

Ce skin déclare ce que la personne propriétaire peut changer (Apparence > Personnaliser) : trois ambiances prêtes à l'emploi (Mousse, Crépuscule, Ocre), la couleur d'accent en accès direct, et, dans « Couleurs du carnet », la couleur du sol, du papier, des traits, de la lueur et des liens. Chaque couleur existe en clair et en sombre. Sans rien toucher, le rendu est exactement celui de la 1.0.0 (ambiance Mousse). Si une couleur choisie rend un texte difficile à lire, la page de personnalisation le signale à côté du réglage.

---

# Globe-trotter (English)

A field notebook lying on a forest floor: misty ridges, contour lines, ferns, hoof tracks in the mud and a torn page edge.

**Who is it for?** A site about nature, hiking, wildlife watching, travel, photography or logbooks, that likes a calm, hand-made mood.

## What it changes

- Colours: in light mode, the paper of a field notebook on a mossy floor under a dawn sky; in dark mode, the forest at nightfall, with a last amber glow on the horizon. Both modes are designed, not inverted.
- Lettering: a humanist serif text for reading, headings underlined with a brush stroke, small fixed-width labels for the menu and notes. Everything comes from the system fonts, except the blog carousel cards (Source Serif 4, bundled).
- Layout: a header with a sky, three or four planes of ridges and pines in the mist, a flock of birds and a compass; the content page is a sheet of paper lying on the ground with a torn top edge and a stack of sheets along its side; at the foot of the page, wild grass in front of a dark undergrowth.
- Details: survey cards slightly askew, held by strips of tape of different length and place, buttons as painted wooden plaques, hand-cut corners (no two alike), a trail of hoof prints that comes out of the mist to separate sections, a call to action on forest camouflage.
- Motion: the flock of birds drifts very slowly, only if your device has not asked for less motion.

## What it does not change

No text, link or button is added, removed or moved in the code: only the look changes. The "Curiosa" name in the footer always keeps its brand rendering. You can switch skins at any time without losing anything.

## Light and dark

The skin follows the device mode, and visitors can pick "Light", "Dark" or "Auto" with the small switch in the header. Both modes meet AA contrast.

## Fonts and images

One family is embedded, for the blog carousel cards only: Source Serif 4, regular and bold (SIL OFL 1.1, licence in `LICENSES/`). The rest of the skin uses the system fonts; nothing is loaded from another site. The images (ridges, contour lines, birds, fern, tracks, grass, compass, torn edge, brush stroke, paper, camouflage) are drawings written by program for this skin (irregular paths built that way from the start, fixed seed, coherent noise), with no third-party element: public domain (CC0). Most are vector masks that the skin colours with the colours of each mode. Licences: `LICENSES/` folder. No brand, no logo, no existing work.

## Technical side

A skin in contract 4 format (`skin.json`, `tokens.json`, `skin.css`). Check: `npm run skin:check -- skins/globe-trotter --visual --strict` from a Curiosa core checkout. Skin license: CC0-1.0 (`LICENSE` file).

## Customization (1.1.0, Curiosa 0.44.0 or later)

This skin declares what the owner can change (Appearance > Customize): three ready-made looks (Moss, Dusk, Ochre), the accent colour within direct reach, and, under "Notebook colours", the colour of the ground, the paper, the lines, the glow and the links. Every colour exists in light and dark. Untouched, the rendering is exactly that of 1.0.0 (the Moss look). If a chosen colour makes a text hard to read, the customization page says so next to the setting.
