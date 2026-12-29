# Séance

Thème cinéma pour Jellyfin Web 12.x : grandes images, verre dépoli, fiches plein écran, barre flottante sur téléphone.

![Aperçu](apercu-seance.png)

## Installation

Dans Jellyfin : **Tableau de bord > Slogan > Code CSS personnalisé**, puis colle cette ligne tout en haut :

```css
@import url('https://cdn.jsdelivr.net/gh/Nino763/jellyfin-seance@main/seance.css');
```

Enregistre et recharge la page.

Sur chaque appareil, dans **Paramètres > Affichage** :

- Thème : Sombre
- Arrière-plans : activé
- Bannière des détails : activé

## Personnaliser

Ajoute tes réglages sous la ligne `@import`, sans toucher au fichier :

```css
:root {
    --s-accent: #ffb000;       /* boutons, progression, onglet actif */
    --s-case: #30d158;         /* cases à cocher */
    --s-flou: 0px;             /* coupe le verre dépoli sur un appareil lent */
    --s-episodes: wrap;        /* épisodes en grille plutôt qu'en rangée */
    --s-titres-cartes: none;   /* masque les titres sous les affiches */
}
```

La liste complète est au début de `seance.css`.

## Compatibilité

- Testé avec Jellyfin Web 12.4 dans Chromium et WebKit (le moteur de Safari).
- Compatible avec l'extension Media Bar 3.x.
- Fonctionne dans les applis qui utilisent l'interface web. Sans effet sur Swiftfin, Android TV et Roku, ni sur le tableau de bord d'administration.
