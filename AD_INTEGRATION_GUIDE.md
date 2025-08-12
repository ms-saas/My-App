# Guide d'Intégration Publicitaire - TempsParole.fr

## Emplacements Publicitaires Disponibles

### 1. Banner Top (Leaderboard)
- **ID**: `ad-banner-top`
- **Taille**: 728x90 ou 970x90
- **Position**: En haut de la page, sous le header
- **Visibilité**: Haute - Premier élément visible après le hero
- **Code d'intégration**:
```html
<div id="ad-banner-top">
  <!-- Votre code publicitaire ici -->
</div>
```

### 2. Sidebar Rectangle (Moyen Rectangle)
- **ID**: `ad-sidebar-bottom`
- **Taille**: 300x250
- **Position**: Sidebar droite, en bas des suggestions
- **Visibilité**: Moyenne-Haute - Visible pendant l'utilisation
- **Sticky**: Oui (suit le scroll)

### 3. Content Middle (Premium Billboard)
- **ID**: `ad-content-middle`
- **Taille**: 728x90 ou 970x250
- **Position**: Entre le calculateur et la FAQ
- **Visibilité**: Moyenne - Visible après interaction
- **Type**: Contenu premium, placement stratégique

### 4. Bottom Banner (Footer)
- **ID**: `ad-bottom`
- **Taille**: 728x90
- **Position**: Avant le footer
- **Visibilité**: Moyenne - Visible en fin de page

## Intégration avec Adsterra

### Script d'initialisation
```html
<!-- Placer dans head -->
<script async src="//serve.eazeaze.com/sb/serve.js"></script>
```

### Exemple d'intégration pour Banner Top
```javascript
// Remplacer le contenu de #ad-banner-top
document.getElementById('ad-banner-top').innerHTML = `
  <script async src="//serve.eazeaze.com/sb/serve.js"></script>
  <ins class="adsbyexa" style="display:inline-block;width:728px;height:90px" data-ad-client="votre-id-client" data-ad-slot="votre-slot-id"></ins>
`;
```

## Styles CSS Appliqués

- **Gradients**: Navy-Silver pour s'intégrer au design
- **Animations**: Shimmer effect subtil
- **Responsive**: Adaptation automatique mobile
- **Hover Effects**: Bordures et ombres subtiles

## Recommandations

1. **Performance**: Chargement asynchrone obligatoire
2. **Design**: Respecter la palette navy-silver
3. **Mobile**: Tailles adaptées automatiquement
4. **UX**: Pas d'ads intrusives ou pop-ups
5. **Content**: Privilégier les ads tech/business/formation

## Métriques Recommandées

- **CTR Target**: 2-4% (industry standard)
- **Viewability**: >50% pour validation
- **Load Time**: <2s pour maintenir les performances
- **Revenue RPM**: Tracking par emplacement

## Intégration Step-by-Step

1. Remplacer le contenu des divs `opacity-50` par votre code ad
2. Tester sur mobile et desktop
3. Vérifier l'intégration avec les animations
4. Monitorer les performances et ajuster

## Support Technique

Les emplacements sont conçus pour s'adapter automatiquement aux différents formats publicitaires standard tout en maintenant l'esthétique professionnelle de l'application.