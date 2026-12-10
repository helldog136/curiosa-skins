# Financier

Un habillage éditorial de fintech : une carte blanche posée sur un fond de couleur, des titres à contraste marqué avec un mot en italique, des boutons noirs pleins, un surligneur vif, des tuiles en mosaïque et de vraies bougies japonaises (creuses à la hausse, pleines à la baisse) sous un trait pointillé.

**Pour qui ?** Pour un site sur la bourse, les cryptomonnaies, l'économie, les jeux de gestion ou les statistiques. Le skin ne donne aucun conseil : il ne fait que changer l'apparence.

## Ce que ce skin change

- Les couleurs : en mode clair (par défaut), un fond de couleur et une page blanche arrondie, de l'encre noire et un surligneur ; en mode sombre, un crépuscule dégradé, des cartes de verre aux filets fins et un accent chaud. Les deux modes sont dessinés, pas inversés.
- Les lettres : des titres serif à fort contraste, un texte sans empattements pour lire. Tout vient des polices du système, sauf les cartes de carrousel du blog (Playfair Display, embarquée).
- La mise en page : la page est une carte arrondie ; l'accueil porte un graphique en bougies avec sa ligne pointillée ; les cartes d'un blog forment une mosaïque de tuiles ; le pied de page est dessiné de barres fantômes.
- Les détails : une tuile noire avec une courbe blanche et un point vif pour les chiffres, une tuile surligneur pour l'appel à l'action, de petites croix « + » en repères.
- Hausse et baisse : le vert et le rouge ne portent jamais seuls un sens (creux ou plein, flèches de formes différentes).
- Le mouvement : aucun. Le décor est entièrement peint.

## Ce que ce skin ne change pas

Aucun texte, aucun lien, aucun bouton n'est ajouté, retiré ou déplacé dans le code : seul l'aspect change. Vous pouvez changer de skin quand vous voulez, sans rien perdre.

## Clair et sombre

Le skin suit le mode de l'appareil ; le public peut choisir « Clair », « Sombre » ou « Automatique » avec la bascule de l'en-tête.

## Polices et images

Une seule police est embarquée, pour les cartes de carrousel du blog seulement : Playfair Display Bold (SIL OFL 1.1, licence dans `LICENSES/`). Le reste du skin utilise les polices du système ; rien n'est chargé depuis un autre site. Les images (barres, bougies, collines, courbe, croix, marque, pistes) sont des dessins écrits par programme pour ce skin, sans élément tiers : domaine public (CC0). Ce sont des masques vectoriels colorés par le skin. Licences : dossier `LICENSES/`. Aucune marque, aucun logo, aucune œuvre existante.

## Côté technique

Skin au format du contrat 4 de Curiosa. Contrôle : `npm run skin:check -- skins/financier --visual --strict` depuis le cœur. Licence : CC0-1.0 (fichier `LICENSE`).

## Personnalisation (1.0.0, Curiosa 0.44.0 ou plus)

Trois ambiances prêtes à l'emploi (Bourse : noir et vert citron sur fond bleuté ; Bitcoin : noir et ambre sur crème chaude, crépuscule ambré en sombre ; Altcoin : violet et menthe sur lilas, crépuscule violet en sombre), deux réglages en accès direct (la couleur d'accent et le surligneur) et, dans un groupe replié, les autres couleurs. Chaque couleur existe en clair et en sombre.

---

# Financier (English: "Financier")

An editorial fintech look: a white card on a coloured backdrop, high-contrast headings with an italic accent word, solid black buttons, a bright highlighter, mosaic tiles and real candlesticks (hollow up, solid down) over a dashed line.

**Who is it for?** A site about stocks, crypto, the economy, management games or statistics. The skin gives no advice of any kind: it only changes the look.

## What it changes

- Colours: light mode (default) is a coloured backdrop with a rounded white page, black ink and a highlighter; dark mode is a dusk gradient with glass cards, hairline borders and a warm accent. Both modes are designed, not inverted.
- Lettering: high-contrast serif headings and a sans-serif text for reading. Everything comes from the system fonts, except the blog carousel cards (Playfair Display, bundled).
- Layout: the page is a rounded card; the home carries a candlestick chart with its dashed line; blog cards form a mosaic of tiles; the footer is drawn with ghost bars.
- Details: a black tile with a white line and a bright dot for figures, a highlighter tile for the call to action, small "+" crosses as markers.
- Rise and fall: green and red never carry meaning alone (hollow or solid, arrows of different shapes).
- Motion: none. The decoration is fully painted.

## What it does not change

No text, link or button is added, removed or moved in the code: only the look changes. You can switch skins at any time without losing anything.

## Light and dark

The skin follows the device mode; visitors can pick "Light", "Dark" or "Auto" with the switch in the header.

## Fonts and images

One font is bundled, for the blog carousel cards only: Playfair Display Bold (SIL OFL 1.1, licence in `LICENSES/`). The rest of the skin uses the system fonts; nothing is loaded from another site. The images (barres, candles, collines, courbe, croix, marque, pistes) are drawings written by program for this skin, with no third-party element: public domain (CC0). They are vector masks coloured by the skin. Licences: `LICENSES/` folder. No brand, no logo, no existing work.

## Technical

Curiosa skin contract 4. Check: `npm run skin:check -- skins/financier --visual --strict` from the core. Licence: CC0-1.0 (`LICENSE` file).

## Customization (1.0.0, Curiosa 0.44.0 or later)

Three ready-made looks (Bourse: black and lime on a bluish backdrop; Bitcoin: black and amber on warm cream, amber dusk in dark; Altcoin: violet and mint on lilac, violet dusk in dark), two featured controls (accent colour and highlighter) and, in a folded group, the other colours. Every colour exists in light and dark.
