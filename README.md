# Linkio Design System

Design system de l'agence Linkio. Ce dépôt centralise les ressources de marque (logo, couleurs, typographie) pour être référencé directement dans les prompts LLM ou projets clients.

## Structure

```
brand/
  colors.md       — palette officielle avec valeurs hex/RGB
  typography.md   — police, graisses, usages
  logo.md         — quel fichier utiliser dans quel contexte
font/             — Switzer (OTF, TTF, WEB/WOFF2)
logo/
  classic/        — logo horizontal (noir et blanc)
  picto/          — picto seul (noir, blanc, rouge)
  favicon/        — favicon multi-format
```

## Résumé rapide pour LLM

- **Couleurs** : noir `#000000`, blanc `#FFFFFF`, rouge `#DA121A`
- **Police** : Switzer — utiliser la version Variable (`Switzer-Variable.ttf`) ou les fichiers WOFF2 pour le web
- **Logo** : picto rouge sur fond blanc ou foncé, logo long pour les en-têtes

→ Voir `brand/` pour le détail complet.
