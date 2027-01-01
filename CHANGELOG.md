# Changelog

## 1.5.1
- **Sécurité** (relecture HACS, [hacs/default#16763](https://github.com/hacs/default/pull/16763)) : état et unité des entités de libellé échappés (`solar_label`, `home_label`, `grid_label`) ; icône et couleur des appareils (`devices`) échappées.
- Couleurs (`solar_color`, `home_color`, `grid_color`, `grid_hp_color`, `export_color`, `battery_color`, couleurs des appareils, fenêtre des graphiques) : seules les couleurs CSS valides sont acceptées, sinon la couleur par défaut.

## 1.5.0
- **Correctif** ([#6](https://github.com/kaaribou/holm-power-flow-card/issues/6)) : dans les graphiques, **6 h** et **48 h** affichaient les 7 derniers jours (la carte n'indiquait pas au graphique qu'il s'agissait d'une courbe de puissance, et ces deux périodes retombaient sur les dates au choix).
- **Raccourci « Aujourd'hui »** (depuis minuit), ajouté par défaut ; « Hier » disponible aussi.
- **Raccourcis personnalisés** : option `history_ranges` (éditeur : « Raccourcis de l'historique »), liste ordonnée de `today`, `yesterday`, `Nh`, `Nd` ; option `history_default` pour la période à l'ouverture.
- Composant graphique renommé `holm-energy-chart-v1d`. Traductions dans les 8 langues.

## 1.4.0
- **Batterie** ([#4](https://github.com/kaaribou/holm-power-flow-card/issues/4), contribution de @monvoisinjeanlouis-hash, [PR #5](https://github.com/kaaribou/holm-power-flow-card/pull/5)) : nœud **Batterie** entre le solaire et la maison, affiché dès qu'un capteur de puissance batterie est trouvé dans le tableau Énergie ou indiqué (`battery_power`, `battery_soc`, `battery_invert`, `battery_color`, rubrique « Batterie » de l'éditeur).
  - Flux : charge au soleil, décharge vers la maison, charge depuis le réseau ; le solaire direct passe sous la batterie (pas d'arc, hauteur de carte inchangée).
  - Icône selon le niveau de charge, pulsation en charge / décharge, totaux du jour déchargé / chargé, graphique au toucher (charge / décharge).
  - Maison : calcul avec la batterie, part de la batterie dans l'anneau, sous-titre « xx % autonome ».
- Composant graphique renommé `holm-energy-chart-v1c` (évite un conflit avec une version en cache).
- Sans batterie, la carte est inchangée. Traductions dans les 8 langues.

## 1.3.0
- **8 langues** : français, anglais, allemand, espagnol, italien, néerlandais, portugais et polonais, pour la carte, ses graphiques et l'éditeur visuel. La carte suit la langue du profil Home Assistant (anglais si la langue n'est pas traduite) ; nouvelle option `language`, aussi réglable dans l'éditeur. Les nombres et les dates suivent la langue.
- Icônes automatiques des appareils : reconnaissance des noms anglais en plus (water heater, washing machine, dishwasher, dryer, fridge, heater…).
- README en anglais (`README.en.md`).

## 1.2.0
- **Heures creuses / pleines via HOLM HP/HC** (#3) : l'intégration est détectée automatiquement (`binary_sensor.heures_creuses`, ou option `hc_entity`) ; période et prix du kWh en cours sans rien configurer.
- **Décompte** sous le réseau jusqu'au prochain changement : « HC dans 1 h 54 » (option `show_countdown`).
- **Affichage au choix** (`tariff_display`) : couleur du réseau, repère « Heures creuses » / « Heures pleines », ou les deux.
- L'ancienne méthode (`tariff_entity` + `hc_price`) reste disponible et prioritaire si elle est configurée.

## 1.1.0
- **Totaux du jour** (#1) sous les nœuds : acheté / revendu au réseau, produit, consommé (statistiques du tableau Énergie, option `show_totals`).
- **Graphiques au toucher** (#2) : un toucher sur Solaire, Maison, Réseau ou un appareil ouvre son graphique de puissance (6 h, 24 h, 48 h, 7 j ou dates au choix), avec min / max / moyenne et énergie de la période ; revente affichée sous l'axe pour le réseau.

## 1.0.0
Première version publique.

- Flux de puissance compact et horizontal : **Solaire → Maison ⇄ Réseau**, avec points animés dont la vitesse suit la puissance.
- Anneau de la maison : part solaire / réseau de la consommation, en direct.
- Revente affichée (mesurée, ou estimée à partir de l'énergie revendue).
- Couleur du réseau selon le tarif : heures creuses / heures pleines (`tariff_entity` + `hc_price`, nombre ou entité).
- Appareils actifs sous le flux, triés par puissance, avec icône automatique.
- Capteurs lus automatiquement dans le tableau de bord Énergie, tous modifiables dans l'éditeur visuel.
