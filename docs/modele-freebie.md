# Modèle de page freebie

Validé par Alicia le 21/12/2026. Référence : `src/audit-de-temps.njk` (PR 56 à 60).
Toute nouvelle page freebie reprend cette disposition.

## Ordre de la page
1. En-tête centré : étiquette « Freebie gratuit · … », titre H1 (un mot en corail), sous-titre, phrase « Pour toi qui… ».
2. Trois cartes en ligne (bénéfices) : fond #1a1a1a, filet corail à gauche.
3. Panneau encadré centré : cadre gris fin (pas de filet corail), contenant :
   - en haut, centré : « Gratuit », titre du formulaire (H2), consigne centrée ;
   - deux colonnes de même hauteur, centrées verticalement : aperçu à gauche, formulaire Sender à droite ;
   - en bas du panneau, centré, petit texte gris : « Mis à jour en … » (si la page a une date).
4. Section « Ce que tu trouves dedans » : intro centrée (H2 + paragraphe), liste en cartes 2 colonnes (1 sur mobile).
5. FAQ, puis bloc « Qui je suis ».

Sous 760 px, tout s'empile.

## Infos à demander avant de créer une page
- slug et permalink (ex. `/nom.html`), title, description (140 à 160 caractères)
- kicker, h1 (mot en corail), sub, pour_toi
- les 3 bénéfices (titre + texte)
- titre du formulaire, ID du formulaire Sender, intro, liste « Ce que tu trouves dedans »
- image d'aperçu (nom du fichier) et texte alt
- FAQ (questions et réponses)
- date « Mis à jour en … » (mois et année), ou rien
- ajout au sitemap et au hub `src/_data/ressources.json` ?

## Règles
- Pas de tiret cadratin (—), tutoiement.
- Aucun chiffre hors `memoire/faits.md` : sinon le demander.
- Permalink explicite. Pages noindex jamais au sitemap.
- Travail sur une branche `claude/…`, PR (fusion = publication).
- Mettre à jour `journal.md` (ligne de table).
- Ligne « Requested by » dans le corps de la PR.
