# Scènes de notification Ava Pro

Scènes de notification personnalisées pour **Ava Pro**, utilisées avec Home Assistant. Chaque scène définit le texte, l'icône, les couleurs et l'animation affichés lorsqu'une alerte se déclenche.

Toutes les scènes sont dans [`scenes_ava.json`](scenes_ava.json).

## Scènes disponibles

| Identifiant | Titre | Description |
|---|---|---|
| `fumee` | Fumée détectée ! | Détecteur de fumée |
| `fuite_gamelle` | Fuite d'eau – gamelle | Capteur de fuite |
| `porte_ouverte` | Porte d'entrée ouverte | Ouverte depuis plus de 5 minutes |
| `fontaine_vide` | Fontaine presque vide | Fontaine à eau des animaux |
| `scooter_charge` | Scooter chargé | Prise extérieure coupée |
| `bienvenue_kevin` | Bienvenue Kévin | Bon retour à la maison |
| `charlene_arrive` | Charlène est rentrée | Arrivée à la maison |
| `django_sorti` | Django est sorti ! | Collier Tractive |

## Format d'une scène

```json
{
  "id": "fumee",
  "icon": "fa-fire",
  "iconColor": "text-red-300",
  "title": "Fumée détectée !",
  "desc": "Détecteur de fumée",
  "subDesc": "Vérifie immédiatement la maison",
  "themeColors": ["#ef4444", "#dc2626", "#b91c1c", "#991b1b"],
  "beamColor": "rgba(239, 68, 68, 0.8)",
  "dividerColor": "rgba(239, 68, 68, 0.8)",
  "dotColor": "bg-red-400",
  "animation": "pulse 0.8s infinite"
}
```

| Champ | Rôle |
|---|---|
| `id` | Identifiant unique de la scène, utilisé pour la déclencher |
| `icon` | Icône [Font Awesome](https://fontawesome.com/icons) (ex. `fa-fire`) |
| `iconColor` | Couleur de l'icône (classe Tailwind, ex. `text-red-300`) |
| `title` | Titre principal |
| `desc` | Ligne de description |
| `subDesc` | Ligne secondaire |
| `themeColors` | Dégradé de fond, du plus clair au plus foncé (4 couleurs) |
| `beamColor` | Couleur du faisceau lumineux |
| `dividerColor` | Couleur du séparateur |
| `dotColor` | Couleur du point d'état (classe Tailwind, ex. `bg-red-400`) |
| `animation` | Animation CSS (ex. `pulse 2s infinite`, `bell-ring 1s ease-in-out infinite`), vide pour aucune |

## Ajouter une scène

1. Copiez une scène existante dans la liste `scenes` de `scenes_ava.json`.
2. Donnez-lui un `id` unique et adaptez les textes et les couleurs.
3. Vérifiez que le fichier reste un JSON valide, par exemple avec `python -m json.tool scenes_ava.json`.

## Licence

Distribué sous licence [MIT](LICENSE).
