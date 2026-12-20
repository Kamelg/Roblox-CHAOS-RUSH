# CHAOS RUSH ⚡ : Game Design Document

> Statut : **brouillon v0.1** (Phase A). Les valeurs chiffrées sont des propositions de départ, centralisées plus tard dans les modules de config (`GameConfig`, `EventConfig`, `VoteConfig`, `RewardConfig`, `LevelConfig`, `ShopConfig`). Les points marqués **[À VALIDER]** sont repris dans les questions de `docs/ROADMAP.md`.

---

## 1. Concept

**Pitch** : 15 à 30 joueurs dans une arène néon futuriste. Toutes les 30 à 60 secondes, **les joueurs votent pour le prochain désastre**. Dernier survivant gagne. Les éliminés ne s'ennuient pas : depuis les gradins, ils deviennent **Chaos Masters** et pimentent la partie avec des pièges mineurs et toujours signalés.

| Élément | Cible |
|---|---|
| Joueurs | min 2, max 30 (optimal 15-30) |
| Durée d'une partie | 3 à 5 minutes |
| Cadence des événements | un cycle complet toutes les 30 à 60 s |
| Plateformes | PC, mobile, tablette, console |
| Ton | imprévisible, drôle, spectaculaire, « clippable » pour TikTok |
| Direction artistique | néon : bleu électrique `#1E90FF`, violet `#8A2BE2`, rose `#FF2E88`, orange `#FF8C1A`, sur fond sombre |

### Piliers de design
1. **Le joueur décide du chaos** (Chaos Vote) : l'agentivité collective rend chaque partie différente et crée des moments sociaux (« qui a voté Lava ?! »).
2. **Jamais injuste** : tout danger mortel est annoncé et télégraphié. On meurt parce qu'on a mal joué, pas par surprise.
3. **Personne ne s'ennuie** : les éliminés restent acteurs (Chaos Master).
4. **Lisible en 2 secondes** : annonces en grand, couleurs fortes, icônes, compatible petit écran.
5. **Cosmétique uniquement** : aucun avantage compétitif achetable.

---

## 2. Boucle de jeu

### 2.1 Machine à états (serveur autoritaire)

```
LOBBY ──(≥ MinPlayers)──▶ INTERMISSION (compte à rebours 20 s)
  ▲                              │
  │                              ▼
  │                        TELEPORT (spawns arène)
  │                              │
  │                              ▼
  │                        PREPARATION (10 s, aucun danger)
  │                              │
  │                ┌─────────────▼──────────────┐
  │                │ VOTING (5 s) → REVEAL (2 s) │
  │                │ → ANNOUNCE → WARNING        │  × N cycles
  │                │ → ACTIVE → CLEANUP/BREATHER │
  │                └─────────────┬──────────────┘
  │                              ▼
  │                        FINAL_CHAOS (phase spéciale)
  │                              │
  │                              ▼
  └──────────────────────── ROUND_END (podium/victoire 8 s)
```

Sortie anticipée : dès qu'il reste **≤ 1 joueur vivant** (avec ≥ 2 joueurs au départ), on passe directement à `ROUND_END`.

### 2.2 Timeline type (≈ 4 min)

| t | Phase | Détail |
|---|---|---|
| 0:00 | Preparation | 10 s, exploration de l'arène, tutoriel contextuel du vote (1re partie) |
| 0:10 | Cycle 1 | Vote 5 s → reveal 2 s → annonce 2 s → avertissement 3 s → actif 20-30 s → respiration 3 s |
| ~0:55 | Cycle 2 | idem |
| ... | Cycles 3-5 | l'intensité monte (durées actives un peu plus longues, voir §3.4) |
| ~3:30 | Final Chaos | 2 événements combinés, 30-45 s |
| ≤ 5:00 | Round end | limite dure ; voir §2.4 pour l'issue |

### 2.3 Élimination
- Causes : mort du Humanoid (dégâts d'événement, lave, chute sous `KillY` de l'arène), déconnexion.
- Le serveur seul décide de l'élimination (`Humanoid.Died`, détection de zone mortelle côté serveur, hauteur).
- Ordre d'élimination enregistré (sert au classement : 1er, 2e, 3e…).
- Un joueur éliminé est envoyé dans les **gradins spectateurs** (pas de respawn dans l'arène).

### 2.4 Fin de partie **[À VALIDER]**
- **1 survivant** → il gagne.
- **0 survivant** (morts simultanées) → victoire partagée entre les joueurs éliminés dans la **même seconde serveur** ; sinon pas de vainqueur.
- **Temps écoulé avec plusieurs survivants** → « victoire partagée » : tous les survivants gagnent, récompense de victoire divisée (proposition : 50 % chacun, min 1).

### 2.5 Cas limites
- **Arrivée en cours de partie** : spectateur dans les gradins, accès au Chaos Master, **pas de récompense spectateur** pour cette manche (anti-farm : on ne rejoint pas pour farmer).
- **Déconnexion** : compte comme éliminé ; ses votes en cours sont retirés du décompte.
- **Joueurs < Min pendant l'intermission** : retour à `LOBBY`, compte à rebours annulé.
- **Mode test Studio** : `MinPlayers = 1` uniquement si `RunService:IsStudio()` **[À VALIDER]** ; en solo la partie se termine au temps limite, sans récompense de victoire.

---

## 3. Hook n°1 : CHAOS VOTE

### 3.1 Déroulé
1. Le serveur génère **3 propositions** (module pur `EventSelector`).
2. Il ouvre le vote : `VoteStarted { voteId, options[3], endsAt }`.
3. UI : 3 cartes (icône, nom, couleur de catégorie, jauge de votes), décompte visible, carte choisie mise en surbrillance. Raccourcis `1/2/3`, gamepad `X/Y/B`, tap mobile.
4. Les joueurs vivants votent ; ils peuvent **changer leur vote** jusqu'à la fin.
5. Le serveur diffuse les compteurs en direct (throttle **4 Hz** max, uniquement si changement).
6. À `endsAt`, le serveur ferme le vote, calcule le résultat (`VoteTally`), diffuse `VoteResult { winnerId, counts, reason }`.
7. Message spectaculaire : « LE CHAOS A PARLÉ ! », « ÉGALITÉ… LE DESTIN TRANCHE ! », « PERSONNE N'A VOTÉ ? LE CHAOS CHOISIT POUR VOUS ! ».

### 3.2 Règles de génération des propositions (`EventSelector`, pur)
- Pool = événements `enabled` de `EventConfig`.
- Exclure l'**événement qui vient de se jouer** (anti-répétition immédiate).
- Pas **deux événements de même mécanique** (`mechanic` tag) dans une même proposition.
- Tirage pondéré (`weight` par événement) avec RNG injectable (`Random.new(seed)`) pour tests déterministes.
- Garde-fou : si le pool filtré ne permet pas 3 mécaniques distinctes, proposer autant que possible (2 minimum) ; jamais de doublon.
- Option **[À VALIDER]** : garantir au moins un événement « léthal » par proposition pour éviter que la salle vote 100 % « gentil » et fasse traîner la partie.

### 3.3 Règles de décompte (`VoteTally`, pur)
- Entrées : options, map `userId → optionId` (votes valides seulement), RNG.
- Plus de voix → gagnant (`reason = "majority"`).
- Égalité → tirage uniforme parmi les ex æquo (`reason = "tie"`).
- Aucun vote → tirage uniforme parmi les 3 (`reason = "no_votes"`).
- Sortie : `{ winnerId, counts, reason, tiedIds? }`.

### 3.4 Sécurité (serveur, `VoteService`)
Chaque `CastVote(voteId, optionIndex)` est rejeté silencieusement (et compté pour l'anti-exploit) si :
- la phase n'est pas `VOTING` ou `voteId` ne correspond pas au vote ouvert ;
- le joueur n'est pas **vivant dans la manche** ;
- `optionIndex` n'est pas un entier ∈ {1,2,3} (validation de type stricte) ;
- le joueur dépasse le **rate limit** (proposition : 1 vote / 0,25 s, 10 / fenêtre de vote) ;
- reçu après `endsAt` (l'horloge serveur fait foi).
Un vote = une entrée par `userId` (le changement écrase). Le client n'envoie jamais un résultat, seulement une intention.

### 3.5 Qui vote ?
Les **joueurs vivants** uniquement (spec). Les spectateurs ont leur propre levier : le Chaos Master. **[À VALIDER]** : variante où les spectateurs ont un vote à poids 0,5.

---

## 4. Hook n°2 : CHAOS MASTER

### 4.1 Principe
Un joueur éliminé devient spectateur dans les **gradins** surplombant l'arène. Il gagne des **Chaos Charges** et peut déclencher des **pièges mineurs, toujours signalés**, sur des **zones prédéfinies** de l'arène (jamais en ciblant directement un joueur : évite le harcèlement d'une personne et garantit l'équité).

### 4.2 Pouvoirs proposés (V1)
| Pouvoir | Effet | Télégraphe | Létalité |
|---|---|---|---|
| **Météore lent** | 1 projectile lent tombe sur une zone | cercle rouge au sol 2,5 s avant impact + son | dégâts modérés (ex. 35), jamais mortel seul si PV pleins |
| **Bumper** | plaque de propulsion dans une zone | zone jaune clignotante 2 s | non mortel, sauf si on reste près d'un bord : les zones de bumper sont choisies **loin des bords** |
| **Flaque glissante** | sol glissant 6 s sur une zone | zone bleue avec icône | non mortel |
| **Nuage d'encre** | brouillard local 5 s | nuage qui se forme 1,5 s | non mortel |

### 4.3 Règles (toutes validées serveur, `SpectatorPowerService`)
- Seulement si le joueur est **spectateur** de la manche en cours et la phase est `ACTIVE`/`BREATHER` (pas pendant `VOTING`, `PREPARATION`, `ROUND_END`).
- **Pas de pouvoir dans les 20 dernières secondes** de la limite de manche, ni pendant `FINAL_CHAOS` **[À VALIDER]**, ni quand il ne reste que 2 survivants (duel final propre) **[À VALIDER]**.
- **Cooldown par spectateur** : 15 s. **Plafond par spectateur** : 4 pouvoirs / manche.
- **Plafond global** : 1 pouvoir actif à la fois par zone, max 12 pouvoirs / manche toutes personnes confondues, max 1 déclenchement global / 2 s.
- Avertissement visuel **obligatoire** avant tout effet (durée minimale fixée par config, non contournable par un pouvoir).
- Affichage côté survivants : « 👻 *Pseudo* a lancé un Météore lent ! » (anonymisation possible **[À VALIDER]**).

### 4.4 Récompense spectateur (anti-farm)
- +2 pièces / +5 XP par pouvoir lancé, **plafond 10 pièces / 25 XP par manche**.
- Bonus « Chaos Master du round » : le spectateur dont les pouvoirs ont touché le plus de survivants (+5 pièces), plafonné aussi.
- Aucune récompense si le joueur a rejoint la manche en cours.

---

## 5. Événements

### 5.1 Framework commun
Chaque événement est un module implémentant :
```
id, displayName, mechanic, lethal: boolean, weight,
durations = { announce, warning, active },
start(ctx), stop(ctx)   -- ctx fournit Janitor, arène, joueurs vivants, RNG, FX
```
- Phases : `ANNOUNCE` (bannière géante + son) → `WARNING` (télégraphe du danger) → `ACTIVE` → `CLEANUP` (Janitor détruit tous les objets/connexions, même en cas d'erreur, via `pcall`/`task.cancel`).
- Tous les objets créés sont tagués (`CollectionService`, tag `ChaosEventObject`) pour un nettoyage de secours.
- Sons/VFX : IDs dans `EventConfig`, `nil` par défaut → l'événement fonctionne sans son (aucun ID inventé).

### 5.2 Catalogue et fusions proposées
Mécaniques (tag `mechanic`) servant à l'équilibrage du vote :

| # | Événement | Mécanique | Létal | Sprint | Notes |
|---|---|---|---|---|---|
| 1 | **Lava Rising** | `rising_hazard` | oui | 3 | plan de lave qui monte jusqu'à une hauteur max annoncée ; il reste toujours des zones sûres en hauteur |
| 2 | **Meteor Shower** | `projectile` | oui | 3 | météores avec ombre/cercle d'impact 2 s avant |
| 3 | **Low Gravity** | `physics` | non | 3 | `Workspace.Gravity` réduit ; danger = chutes hors arène |
| 4 | **Speed Madness** | `movement` | non | 3 | WalkSpeed x2 + JumpPower réduit |
| 5 | **Ice World** | `movement` | non* | 3 | sol glissant (`CustomPhysicalProperties`), bords rendus visibles |
| 6 | **Tornado** | `displacement` | oui* | 6 | tornade à trajectoire visible qui aspire et projette |
| 7 | **Floor Is Lava** | `ground_hazard` | oui | 6 | le sol bas devient mortel après 5 s d'avertissement ; se réfugier en hauteur |
| 8 | **Giant Player** | `player_scale` | non | 6 | 1-3 joueurs deviennent géants (plus visibles, plus lents, plus gros hitbox) **[À VALIDER]** |
| 9 | **Darkness** | `visibility` | non | 6 | éclairage coupé, néons et trails visibles |
| 10 | **Random Teleport** | `displacement` | non | 6 | téléport vers des **positions sûres** prédéfinies |
| 11 | **Bouncy World** | `physics` | non | 6 | sols rebondissants |
| 12 | **Shrinking Arena** | `arena_shrink` | oui | 6 | les anneaux extérieurs disparaissent après clignotement |
| 13 | **Tsunami** | `wave` | oui | 6 | mur d'eau horizontal annoncé, il faut monter |
| — | ~~Rising Water~~ | — | — | — | **fusion proposée** : même mécanique que Lava Rising (plan montant). Deviendrait une *variante visuelle* de Lava Rising, ou supprimé **[À VALIDER]** |
| — | **Final Chaos** | phase spéciale | — | 6 | combine 2 événements compatibles (1 léthal + 1 modificateur), hors pool de vote |

\* létal indirectement (chute).

Compatibilités pour Final Chaos : matrice dans `EventConfig` (ex. `Darkness + Meteor Shower` OK ; `Lava Rising + Floor Is Lava` interdit).

### 5.3 Règles d'équité
- Tout danger mortel : avertissement ≥ 2 s, visible ET sonore (si son configuré).
- Les positions sûres (`SafeZone` tags) garantissent qu'un joueur attentif peut survivre à chaque événement seul.
- Aucun événement ne cible un joueur précis de manière létale.
- Les effets appliqués aux personnages (vitesse, taille, gravité) sont **restaurés** au cleanup, y compris pour les joueurs déconnectés/éliminés entre-temps.

---

## 6. Économie et progression (valeurs de départ, `RewardConfig` / `LevelConfig`)

### 6.1 Gains par manche
| Source | Pièces | XP |
|---|---|---|
| Participation (présent au début de la manche) | 10 | 20 |
| Par cycle d'événement survécu | 5 | 10 |
| Atteindre Final Chaos vivant | 10 | 25 |
| Top 3 (hors vainqueur) | 15 | 30 |
| Victoire | 100 | 150 |
| Spectateur actif (plafond) | ≤ 10 | ≤ 25 |
| Objectifs/quêtes (Sprint 8) | variable | variable |

Tout est calculé par un module pur (`RewardCalculator`) à partir du résumé de manche produit par le serveur.

### 6.2 Niveaux
- XP requise pour passer du niveau `n` à `n+1` : `floor(100 * n^1.35)` (≈ 100, 254, 440, 649… ). Module pur `LevelMath`.
- Niveau affiché au-dessus de la tête et sur le leaderboard.

### 6.3 Statistiques persistées
Pièces, XP, niveau, victoires, parties jouées, événements survécus, éliminations (fois éliminé), pouvoirs Chaos Master lancés, meilleure série de victoires, inventaire cosmétique, équipement, état Daily Reward, objectifs.

### 6.4 Daily Rewards
Jour 1→6 : **100 / 200 / 300 / 500 / 750 / 1000** pièces. Jour 7 : **récompense spéciale** (proposition : cosmétique exclusif « Chaos Crown » + 1500 pièces) **[À VALIDER]**. Série cassée si > 48 h sans réclamation (retour au jour 1) **[À VALIDER]**. Horodatage serveur (`os.time()`), jamais client.

### 6.5 Boutique (100 % cosmétique)
- Catégories : skins (couleurs/matériaux néon), trails, effets (aura, particules de victoire), emotes.
- Raretés et fourchettes de prix : Common 250, Uncommon 600, Rare 1 500, Epic 4 000, Legendary 10 000, Mythic (non achetable en pièces : événements/jour 7/Robux) **[À VALIDER]**.
- Aucun cosmétique ne modifie la taille du hitbox, la vitesse ou la visibilité (ex. pas de skin « invisible » ou noir mat en Darkness → les skins conservent un liseré néon).

### 6.6 Monétisation Robux (Sprint 9, IDs fournis par toi)
- **VIP Gamepass** : tag VIP, couleur de chat, +20 % pièces **[À VALIDER : un bonus de pièces n'influe pas sur la compétition, mais certains le jugent pay-to-progress]**.
- **Packs cosmétiques** et **packs de pièces** (Developer Products).
- Jamais obligatoire, jamais d'avantage en partie.

---

## 7. Social
- Leaderboards : victoires et niveau (global via OrderedDataStore, rafraîchi toutes les 60-120 s ; amis via `Players:GetFriendsAsync` filtré sur les données du serveur).
- Invitation : `SocialService:PromptGameInvite`, bonus d'invitation vérifié serveur via `Player:GetJoinData()` (bonus unique, plafonné).
- Messages spectaculaires : « 🔥 *X* survit à 5 événements d'affilée ! », « 👑 *Y* gagne sa 3e partie de suite ! ».

---

## 8. UX & accessibilité
- UI générée par code (`UIFactory`), `UIScale` selon la résolution, zones sûres mobiles (`ScreenInsets`), cibles tactiles ≥ 44 px.
- Gamepad : navigation `GuiService.SelectedObject` sur les cartes de vote et le menu.
- Onboarding (Sprint 10) : 1re partie → bulles courtes « Vote pour le prochain désastre ! », « Éliminé ? Deviens Chaos Master ! ».
- Tremblements de caméra modérés et désactivables (Settings), option « réduire les flashs ».
