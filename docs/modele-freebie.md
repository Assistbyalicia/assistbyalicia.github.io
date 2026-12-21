# Modèle de page freebie

Référence : `src/audit-de-temps.njk`. Toute nouvelle page freebie reprend cette disposition.

## Ordre de la page (référence : `src/audit-de-temps.njk`, PR 77 fusionnée)
1. Héros centré : étiquette « Freebie gratuit · … », H1 (un mot en corail), sous-titre, phrase « Pour toi qui… », bouton « Je reçois le … » vers `#formulaire`, aperçu du freebie dans un cadre fin.
2. Deux blocs « En bref » en cartes (chiffres) et trois étapes numérotées (`ol` en cartes #1a1a1a).
3. Section « Ce que tu trouves dedans » : H2 + intro centrés, liste en cartes 2 colonnes (1 sur mobile).
4. Formulaire (`#formulaire`) : étiquette « Gratuit » (script jaune), H2 centré, consigne centrée, formulaire Sender (`max-width` 480 px) puis, en bas, centré et en pleine largeur : « Mis à jour en … » (si la page a une date).
5. FAQ (`faq-grid`, 2 colonnes), puis « Une autre question ? Écris-moi à contact@… », centré en pleine largeur.
6. « Qui je suis » : portrait à gauche, texte à droite (1 colonne sous 760 px).
7. Appel final : H2 + lien vers les pages liées + bouton vers `#formulaire`.

Sous 760 px, tout s'empile.

**Centrage de la date de mise à jour** : la largeur héritée (590 px) tient le paragraphe à gauche. Utiliser :
`<div style="width: 100%; text-align: center; margin-top: 1.5rem;"><p class="freebie-updated" style="display: block; width: 100%; max-width: none; margin: 0 auto; text-align: center;">Mis à jour en …</p></div>`
Vérifier au navigateur (centre du texte = centre de la page).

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
- Les 6 freebies (`_includes/freebie.njk`) suivent cette page : la reprendre à chaque changement de la page audit.
- Ligne « Requested by » dans le corps de la PR.
