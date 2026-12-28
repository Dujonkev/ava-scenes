<h1 align="center">🔔 Ava Scenes</h1>

<p align="center">
  <b>Mes scènes de notification personnalisées, en français, pour l'appli Ava Pro.</b><br>
  Alertes plein écran colorées et animées sur les tablettes reliées à Home Assistant.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/scènes-36-41BDF5" alt="36 scènes">
  <img src="https://img.shields.io/badge/langue-français-blue" alt="En français">
  <a href="https://github.com/knoop7/Ava-Pro"><img src="https://img.shields.io/badge/pour-Ava%20Pro-8A2BE2" alt="Pour Ava Pro"></a>
  <a href="https://github.com/Dujonkev/ava-scenes/actions/workflows/validate.yaml"><img src="https://github.com/Dujonkev/ava-scenes/actions/workflows/validate.yaml/badge.svg" alt="Validation"></a>
  <a href="https://forum.hacf.fr/t/86969"><img src="https://img.shields.io/badge/forum-HACF-18BCF2" alt="Sujet sur le forum HACF"></a>
  <a href="https://buymeacoffee.com/mrdjango"><img src="https://img.shields.io/badge/M'offrir%20un%20caf%C3%A9-FF813F?logo=buymeacoffee&logoColor=white" alt="M'offrir un café"></a>
</p>

[Ava Pro](https://github.com/knoop7/Ava-Pro) est une appli Android qui se connecte à Home Assistant (via l'API ESPHome) et affiche des notifications en plein écran. Ce dépôt contient le fichier [`scenes_ava.json`](scenes_ava.json) avec mes propres scènes, traduites en français et adaptées à ma maison.

## 👀 Aperçu

<p align="center"><img src="apercu.png" alt="Aperçu de huit scènes : fumée, interphone, pluie, porte ouverte, bonne nuit, Django sorti, vigilance météo, scooter chargé" width="720"></p>

Ce rendu est dessiné avec les couleurs, les icônes et les textes du fichier de scènes. La mise en page exacte dans Ava Pro peut différer un peu.

## 📋 Scènes disponibles

| Identifiant | Titre | Texte | Animation |
|---|---|---|---|
| `fumee` | Fumée détectée ! | Détecteur de fumée — Vérifie immédiatement la maison | `pulse` |
| `fuite_gamelle` | Fuite d'eau – gamelle | Capteur de fuite — De l'eau a été détectée près de la gamelle | `pulse` |
| `porte_ouverte` | Porte d'entrée ouverte | Ouverte depuis plus de 5 minutes — Pense à la refermer | `bell-ring` |
| `fontaine_vide` | Fontaine presque vide | Fontaine à eau des animaux — Remplis-la pour Django | `pulse` |
| `scooter_charge` | Scooter chargé | Prise extérieure coupée — Batterie pleine, prêt pour la tournée | aucune |
| `bienvenue_kevin` | Bienvenue Kévin | Bon retour à la maison — Repose-toi bien | aucune |
| `charlene_arrive` | Charlène est rentrée | Arrivée à la maison | `pulse` |
| `django_sorti` | Django est sorti ! | Collier Tractive — Django n'est plus à la maison | `pulse` |
| `interphone` | On sonne à l'interphone | Interphone Comelit — Photo et vidéo envoyées sur le téléphone | `bell-ring` |
| `vigilance_meteo` | Vigilance météo | Météo-France – Alpes-Maritimes — Vigilance orange ou rouge en cours | `pulse` |
| `feu_foret` | Feu de forêt dans le 06 | Incendie actif dans le département — Ferme les fenêtres et suis les consignes | `pulse` |
| `air_pollue` | Air pollué | Qualité de l'air dégradée — Évite d'aérer pour le moment | `pulse` |
| `chaleur_salon` | Il fait chaud au salon | Plus de 28 °C depuis 10 minutes — Pense à aérer ou à mettre la clim | `pulse` |
| `capteur_hors_ligne` | Capteur hors ligne | Un capteur ne répond plus — Vérifie sa pile ou sa connexion | aucune |
| `bonjour` | Bonjour ! | Belle journée à toi — N'oublie pas de nourrir Django | aucune |
| `bonne_nuit` | Bonne nuit | La maison passe en mode nuit — Pense à fermer la porte et brancher le scooter | `pulse` |
| `croquettes_basses` | Croquettes presque vides | Distributeur de croquettes — Recharge-le pour Django | `pulse` |
| `collier_batterie` | Collier de Django à recharger | Batterie du traceur Tractive faible — Mets-le en charge ce soir | `pulse` |
| `tournee_debut` | Bonne tournée ! | Tournée de livraison démarrée — Sois prudent sur la route | aucune |
| `tournee_fin` | Tournée terminée | Bravo pour ta tournée — Le résumé est dans Ma tournée | aucune |
| `dernier_bus` | Dernier bus dans 15 min | Palm Bus – arrêt Blanchisserie — Pars maintenant si tu dois le prendre | `bell-ring` |
| `pluie` | Pluie dans 15 minutes | Météo-France – Cannes — Rentre le linge et prends un parapluie | `pulse` |
| `quelquun_dehors` | Quelqu'un dehors | Caméra extérieure — Une personne a été détectée | `pulse` |
| `filtre_fontaine` | Filtre de la fontaine à changer | Fontaine à eau des animaux — Le filtre arrive en fin de vie | aucune |
| `frigo_chaud` | Frigo trop chaud | La température monte dans le frigo — Vérifie que la porte est bien fermée | `pulse` |
| `frigo_gel` | Le frigo risque de geler | Température trop basse — Baisse un peu le thermostat | `pulse` |
| `internet_coupe` | Internet est coupé | SFR Box – connexion perdue — La maison continue de fonctionner en local | `pulse` |
| `internet_retabli` | Internet est revenu | SFR Box – connexion rétablie — Tout est rentré dans l'ordre | aucune |
| `nouvel_appareil` | Nouvel appareil sur le Wi-Fi | SFR Box – appareil jamais vu — Vérifie que tu le connais | `bell-ring` |
| `entretien_deux_roues` | Entretien à prévoir | Carnet deux-roues — Une échéance arrive pour un de tes deux-roues | aucune |
| `pneus_a_verifier` | Pneus à vérifier | Carnet deux-roues – pression — Contrôle la pression avant de partir | `pulse` |
| `bus_perturbe` | Perturbation sur ton bus | Palm Bus – tes arrêts — Regarde les horaires avant de partir | `pulse` |
| `soin_animaux` | Soin en retard | Laya et Nayou — Le détail est dans Pet Manager | `pulse` |
| `pile_faible` | Pile à remplacer | Un capteur de la maison est presque vide — Change sa pile avant qu'il s'arrête | `pulse` |
| `uv_forts` | UV très forts | Indice UV de 6 ou plus — Mets de la crème et une casquette | `pulse` |
| `bonne_annee` | Bonne année ! | Une très belle année à toute la maison — Et des caresses à Django, Laya et Nayou | `pulse` |

## 📥 Installation dans Ava Pro

1. Dans Ava Pro : **Paramètres → Extensions → Scènes de notification → Paramètres généraux**.
2. Touche **« JSON de scène personnalisée »** et colle l'adresse :

   ```
   https://raw.githubusercontent.com/Dujonkev/ava-scenes/main/scenes_ava.json
   ```

3. Appuie sur **OK** : la ligne doit afficher **« 36 scènes chargées »**.
4. Dans Home Assistant, **recharge l'appareil Ava** (Paramètres → Appareils et services → ESPHome → ⋮ → Recharger) pour que la liste déroulante des scènes se mette à jour.

> ⚠️ Ne touche pas à **« Config de scène personnalisée »** juste en dessous : son tutoriel remet l'adresse des scènes d'exemple de l'auteur d'Ava.

### Mettre à jour après une modification du fichier

Ava garde le fichier **en cache**. Après avoir ajouté ou modifié des scènes, change légèrement l'adresse pour le forcer à le retélécharger, par exemple en ajoutant `?v=2` (puis `?v=3`…) à la fin, puis recharge l'appareil dans Home Assistant.

## 🏠 Déclencher une scène depuis Home Assistant

Ava ajoute le préfixe **`Custom: `** au **titre** de chaque scène dans la liste déroulante `select.…_notification_scene`. Pour afficher « Django est sorti ! » :

```yaml
action: select.select_option
target:
  entity_id: select.ma_tablette_notification_scene
data:
  option: "Custom: Django est sorti !"
```

Pour pouvoir rejouer deux fois la même scène, repasse d'abord la liste sur `idle`. Un exemple d'automatisation complète (plusieurs alertes, remise à `idle`, et repli sur une scène intégrée d'Ava si la scène perso n'est pas chargée) est dans [`exemples/automatisation.yaml`](exemples/automatisation.yaml).

## 🎨 Format d'une scène

Chaque scène est un objet de la liste `scenes` :

```json
{
  "id": "fumee",
  "icon": "fa-fire",
  "iconColor": "text-red-300",
  "title": "Fumée détectée !",
  "desc": "Détecteur de fumée",
  "subDesc": "Vérifie immédiatement la maison",
  "themeColors": [
    "#ef4444",
    "#dc2626",
    "#b91c1c",
    "#991b1b"
  ],
  "beamColor": "rgba(239, 68, 68, 0.8)",
  "dividerColor": "rgba(239, 68, 68, 0.8)",
  "dotColor": "bg-red-400",
  "animation": "pulse 0.8s infinite"
}
```

| Champ | Rôle |
|---|---|
| `id` | Identifiant unique, utilisé pour déclencher la scène |
| `icon`, `iconColor` | Icône Font Awesome (`fa-…`) et sa couleur (classe Tailwind) |
| `title`, `desc`, `subDesc` | Titre, texte principal et texte secondaire |
| `themeColors` | Quatre couleurs du dégradé de fond, de la plus claire à la plus foncée |
| `beamColor`, `dividerColor`, `dotColor` | Couleurs du faisceau, du séparateur et du point animé |
| `animation` | Animation CSS de l'icône (`pulse`, `bell-ring`…), vide pour aucune |

Pour ajouter une scène, copie un bloc existant, change l'`id` et les textes, puis vérifie que le fichier reste un JSON valide.

## 📄 À propos

Scènes personnelles, partagées à titre d'exemple. Ava Pro est un projet de [knoop7](https://github.com/knoop7/Ava-Pro), sans lien avec ce dépôt.

Sous licence [MIT](LICENSE).
