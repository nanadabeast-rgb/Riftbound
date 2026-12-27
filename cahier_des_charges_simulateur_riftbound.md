# Simulateur Riftbound : cahier des charges

## Objectif
Je prépare un tournoi 1 contre 1 compétitif dans quelques semaines. Je veux savoir quel deck jouer, quelles mains garder et quoi mulligan contre chaque adversaire, à partir de centaines de parties simulées et d'un rapport général.

Travaille en autonomie. Avance phase par phase, ne passe à la suivante que si ses tests réussissent, et note dans JOURNAL.md tes choix et les points de règle douteux.

## Sources
- Core Rules (9 octobre 2026) : https://cmsassets.rgpub.io/sanity/files/dsfx7636/news_live/5c7946f7c3b8c6e0faff85ab6dadc6d2e721ea94.pdf
- Page officielle des règles (Tournament Rules, errata, bans) : https://playriftbound.com (vérifie la version la plus récente)
- Texte des cartes : https://github.com/LouisCourrian/riftbound-cards (dernière release, cards.json, champ abilityEffective)
- Matchs réels pour comparer : https://www.riftools.app/winrates

Lis les règles en entier, y compris le combat et tous les mots-clés. N'applique aucune règle de mémoire.

## Rappels sur les règles
- Victoire à 8 points. Le 8e point par conquête exige d'avoir marqué sur tous les champs de bataille ce tour-là.
- Main de 4, mulligan jusqu'à 2 cartes.
- En 1 contre 1, le premier joueur pioche à son premier tour. Le second canalise une rune de plus à son premier tour seulement.
- Suivre chaque rune : domaine, épuisée ou non, recyclée.

## Decks (listes de Las Vegas, décembre 2026)

### Kennen, Heart of the Tempest (ASC A Turtle, 1er du championnat)
Champion : Kennen, Keeper of Balance. Runes : 12 Chaos.
Terrains : Minefield, Ruined Monastery, Zaun Warrens.
Deck : 1 Gust, 3 Lightning Rush, 1 Bedeviling Stranger, 3 Carrion Dredger, 2 Rebuke, 2 Ride the Wind, 2 Switcheroo, 3 Tideturner, 3 Traveling Merchant, 2 Edge of Night, 3 Hunting Dog, 3 Up from the Deep, 1 Vex Apathetic, 3 Illaoi Prophet of the Great Kraken, 3 The Harrowing, 1 Soulgorger, 3 Baron Nashor.
Side : 1 Gust, 1 Abandon, 3 An Offer You Can't Refuse, 1 Ezreal Prodigy, 1 Kha'Zix Mutating Horror, 1 Vex Apathetic, 2 Soulgorger.

### Draven, Glorious Executioner (GLT V0LKATA2, 1er du Standard Rebound Side Event)
Champion : Draven, Showboat. Runes : 6 Chaos, 6 Fury.
Terrains : Black Rose Sanctum, Forge of the Fluft, Hunters' Circle.
Deck : 2 Bedeviling Stranger, 3 Evelynn Entrancing, 3 Tideturner, 1 Pyke Dockside Butcher, 1 Pyke Returned, 2 Reckless Innovator, 1 Rek'Sai Breacher, 1 Rengar Pouncing, 3 Kai'Sa Survivor, 1 Kha'Zix Mutating Horror, 3 Noxus Hopeful, 3 Vex Apathetic, 2 Ferrous Forerunner, 2 Long Sword, 3 Spinning Axe, 2 Edge of Night, 1 Gust, 3 Rebuke, 2 Switcheroo.
Side : 2 Gust, 1 Bedeviling Stranger, 1 Brittle Steel, 1 Falling Star, 1 Reckless Innovator, 2 Star-Crossed, 1 The Good Stuff, 1 Ferrous Forerunner.

### Rek'Sai, Void Burrower (DSS Ddragon999, 3e du championnat)
Champion : Rek'Sai, Breacher. Runes : 7 Fury, 5 Order.
Terrains : Forbidding Waste, Hunters' Circle, The Candlelit Sanctum.
Deck : 3 Carrion Dredger, 3 Inferna, 1 Lingering Animus, 1 Mischievous Marai, 3 Bilgewater Tracker, 1 Faithful Manufactor, 3 Hunting Dog, 3 Noxus Hopeful, 1 Ferrous Forerunner, 3 Undertitan, 3 Concert Poster, 1 Blood Rush, 3 Cleave, 3 Cull the Weak, 3 Falling Star, 1 Hidden Blade, 1 Salvage, 2 Imperial Decree.
Side : 1 Against the Odds, 1 Long Sword, 2 Salvage, 2 Smite, 1 Pyke Dockside Butcher, 1 Imperial Decree, 2 Ferrous Forerunner.

### Azir, Emperor of the Sands (pieisgood15, 4e du championnat)
Champion : Azir, Sovereign. Runes : 7 Calm, 5 Order.
Terrains : Hall of Legends, Seat of Power, Trifarian War Camp.
Deck : 1 Vi Peacekeeper, 3 Doran's Shield, 3 Eye of the Herald, 3 Soul Sword, 3 Brutalizer, 2 Hand Hammer, 3 B.F. Sword, 3 Defy, 2 Battle Preparations, 2 Deathgrip, 3 Discipline, 3 Hidden Blade, 2 Back Off, 3 Guards!, 3 Arise!
Side : 1 Charm, 2 Decree of Focus, 1 Hush, 1 Twilight Shroud, 1 Decree of Unity, 2 Salvage, 1 Ashe Focused, 1 Vi Peacekeeper.

## Phase 1 : arbitre
- Python, moteur séparé des joueurs, graine aléatoire enregistrée pour rejouer toute partie.
- Chaque joueur ne reçoit que ce qu'il a le droit de voir : sa main, le plateau, les défausses, le nombre de cartes adverses.
- Un test automatique par carte et par mot-clé. Aucune carte ignorée ou simplifiée sans que ce soit écrit dans JOURNAL.md.

## Phase 2 : joueurs
- D'abord un joueur à règles simples, pour tester le moteur.
- Ensuite une recherche Monte Carlo à information cachée : tirer des mains adverses possibles, simuler la suite, choisir le meilleur coup.
- Priorité : gagner la partie. L'avantage de cartes, les runes et les unités servent ce but.
- Exemples à savoir jouer : Hidden Blade sur sa propre unité condamnée pour piocher 2 ; garder des runes libres ; se méfier des runes libres adverses ; choisir quand révéler une carte cachée.
- Le mulligan est testé, pas décidé d'avance.
- Contrôle : le joueur avancé doit battre nettement le joueur simple.

## Phase 3 : validation
- Me fournir 10 parties en texte lisible, action par action, pour que je signale les erreurs.
- Comparer les matchups aux matchs réels et expliquer les gros écarts.

## Phase 4 : simulations et rapport
- Au moins 100 parties par matchup, davantage si c'est rapide, avec le premier joueur alterné.
- Format en une manche, puis en deux manches gagnantes avec side.
- Rapport : taux de victoire avec marge d'erreur, effet de commencer, meilleures et pires mains, mulligan par matchup, cartes les plus et les moins utiles, erreurs connues du simulateur.
- Ne jamais présenter un écart inférieur à la marge d'erreur comme une différence.
