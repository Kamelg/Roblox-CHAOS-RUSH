# CHAOS RUSH ⚡ : Roadmap

> Phase A (planification), 2026-12-20. Aucun code de jeu n'a été écrit. Voir aussi [`DESIGN.md`](./DESIGN.md).

## Statut des sprints

| Sprint | Nom | Branche | Statut |
|---|---|---|---|
| A | Planification | `docs/roadmap` | ✅ terminé, en attente de validation |
| 0 | Fondations | `sprint/00-foundations` | ⏳ à faire |
| 1 | Boucle de jeu | `sprint/01-game-loop` | ⏳ |
| 2 | Map procédurale | `sprint/02-procedural-map` | ⏳ |
| 3 | Moteur d'événements + Chaos Vote + 5 événements | `sprint/03-events-vote` | ⏳ |
| 4 | Données & progression | `sprint/04-data-progression` | ⏳ |
| 5 | HUD, écrans & Chaos Master | `sprint/05-hud-chaos-master` | ⏳ |
| 6 | Événements 6+ & Final Chaos | `sprint/06-events-final-chaos` | ⏳ |
| 7 | Boutique & cosmétiques | `sprint/07-shop` | ⏳ |
| 8 | Daily Rewards & objectifs | `sprint/08-daily-quests` | ⏳ |
| 9 | Social & monétisation | `sprint/09-social-monetization` | ⏳ |
| 10 | Audio, VFX & polish | `sprint/10-audio-vfx-polish` | ⏳ |
| 11 | Sécurité & optimisation | `sprint/11-security-perf` | ⏳ |

---

## 1. État actuel du projet

### Ce qui existe
- Dépôt Git avec un unique commit (`Initial commit`) contenant un `README.md` d'une ligne.
- Branche `main` (+ une branche de session `claude/trusting-brown-p9848v` identique à `main`).

### Ce qui manque (tout)
- Pas de `default.project.json` (Rojo non configuré), pas de `src/`.
- Aucun outil installé dans l'environnement : `rojo`, `selene`, `stylua`, `lune`, `wally`, `rokit`/`aftman`, `luau-lsp` absents.
- Pas de CI, pas de tests, pas de docs (hors ce dossier).

### Ce que l'environnement de développement (le mien) permet
- **crates.io est accessible** (vérifié : `cargo search rojo` → `rojo = "7.8.1"`). Je pourrai donc installer **Rojo, Selene, StyLua et Lune via `cargo install`** et réellement exécuter : build Rojo (`rojo build -o build.rbxlx`), lint, formatage, tests unitaires Luau sous Lune.
- **Pas d'outil MCP Roblox Studio disponible** dans cette session (vérifié : aucun serveur MCP Studio connecté). Je ne peux ni ouvrir Studio, ni lancer le jeu, ni tester en multijoueur. Tout ce qui touche au rendu, à la physique, au réseau réel et aux DataStores restera « non vérifié » et fera l'objet d'une checklist manuelle.
- `luau-lsp analyze` (vérification de types `--!strict`) est distribué via GitHub Releases ; l'accès semble restreint depuis cet environnement. À tenter au Sprint 0 ; sinon la vérification de types se fera chez toi (extension VS Code luau-lsp ou Script Analysis de Studio).

---

## 2. Choix techniques et justification

| Sujet | Choix | Justification |
|---|---|---|
| Synchro code ↔ Studio | **Rojo 7.x**, `default.project.json` | Standard de l'écosystème, code versionné dans Git, build `.rbxlx` vérifiable hors Studio. |
| Gestion des outils | **`rokit.toml`** (versions épinglées de rojo, selene, stylua, lune) | Successeur d'Aftman/Foreman ; une commande (`rokit install`) chez toi pour avoir les mêmes versions que moi. |
| Dépendances Luau | **Aucune via Wally en V1** | Les utilitaires nécessaires (Signal, Janitor, RateLimiter, Promise-lite) sont petits ; les écrire nous-mêmes évite une dépendance réseau supplémentaire, garde le `--!strict` cohérent et rend tout testable. Wally pourra être ajouté plus tard si besoin (ex. ProfileStore, voir question Q12). |
| Extension de fichiers | `.luau` (`*.server.luau`, `*.client.luau`) | Supporté par Rojo 7 ; extension officielle. |
| Lint / format | **Selene** (std `roblox`) + **StyLua** | Outils de référence ; config versionnée (`selene.toml`, `stylua.toml`). |
| Tests unitaires | **Lune** + mini-runner maison (`tests/run.luau`) | Exécute du Luau **hors Studio** : les modules purs (`VoteTally`, `EventSelector`, `RewardCalculator`, `LevelMath`, `RateLimiter`, `DailyRewardMath`, validation d'achat…) sont réellement testés par moi à chaque sprint. |
| Requires | **require-by-string** (`require("./VoteTally")`) dans les modules purs | Même code exécutable par Roblox et par Lune. Les modules liés au moteur gardent `require(script.Parent...)` si nécessaire. Risque à valider au Sprint 0 (compat Selene). |
| Typage | `--!strict` sur tous les modules ; types partagés dans `Shared/Types.luau` | Demande explicite ; détecte tôt les erreurs. |
| Architecture serveur | **Services** avec cycle de vie `init()` puis `start()`, chargés par un unique `Main.server.luau` | Ordre d'initialisation explicite, pas de dépendances circulaires cachées, un seul point d'entrée. |
| Architecture client | **Controllers** chargés par un unique `ClientMain.client.luau` | Même logique que le serveur. |
| UI | **Générée par code** (`UIFactory` + controllers) au lieu de `StarterGui/MainUI…` pré-faits | Je ne peux pas dessiner dans Studio ; l'UI en code est versionnée, revue et adaptable (UIScale, mobile). **Écart assumé** avec l'architecture cible : les écrans `MainUI`, `ShopUI`, `VoteUI`… deviennent des modules `UI/` côté client. |
| Remotes | Déclarés dans `Shared/RemoteDefinitions.luau` ; instances créées par le serveur au boot ; wrapper typé côté client/serveur | Une seule source de vérité (nom, type, direction, rate limit par remote) ; impossible d'oublier une validation. |
| Map | Générée par script (`MapBuilder`) depuis une config, tags `CollectionService` (`SafeZone`, `SpawnPoint`, `KillZone`, `SpectatorSeat`) | Demandé ; tags = découplage map ↔ événements. |
| StreamingEnabled | **Désactivé** (proposé) | Arène unique et compacte (< ~1500 Parts visées) ; le streaming ajoute des cas « instance pas encore chargée » côté client pour les VFX d'événements, sans gain réel ici. À rediscuter si la map grossit (Q9). |
| Etat de partie | Machine à états serveur (`RoundStateMachine`, pure) + répliquée via attributs sur `ReplicatedStorage.GameState` | Les clients lisent, ne décident jamais. Attributs = réplication native et peu coûteuse. |
| Données | DataStore maison (`PlayerDataService`) : `UpdateAsync`, retry borné avec backoff, autosave, `BindToClose`, verrou de session léger (horodatage + jobId) | Demandé ; logique de migration/fusion des données isolée et testable. |

### Arborescence cible (Rojo)

```
default.project.json
rokit.toml  selene.toml  stylua.toml  .gitignore
src/
  shared/                      → ReplicatedStorage.Shared
    Config/   GameConfig, EventConfig, VoteConfig, RewardConfig, LevelConfig,
              ShopConfig, SpectatorPowerConfig, AudioConfig, MonetizationConfig
    Pure/     VoteTally, EventSelector, RoundStateMachine, RewardCalculator,
              LevelMath, RateLimiter, DailyRewardMath, PurchaseValidator, ...
    Util/     Signal, Janitor, Types, Remotes (wrapper)
    RemoteDefinitions.luau
  server/                      → ServerScriptService.Server
    Main.server.luau
    Services/ GameService, RoundService, EventService, VoteService,
              SpectatorPowerService, PlayerDataService, EconomyService,
              ShopService, RewardService, LeaderboardService, AntiExploitService,
              MapService (MapBuilder)
    Events/   LavaRising, MeteorShower, LowGravity, ...  (un module par événement)
  client/                      → StarterPlayer.StarterPlayerScripts.Client
    ClientMain.client.luau
    Controllers/ UIController, EffectsController, VoteController, SpectatorController, ...
    UI/          UIFactory, Theme, screens (Hud, Vote, Victory, Lobby, Shop, ...)
tests/
  run.luau                     (runner Lune)
  *.spec.luau
docs/
  ROADMAP.md  DESIGN.md  CHANGELOG.md  SETUP.md  CONFIG.md
```

`Workspace/Lobby`, `Arena`, `MapElements`, `SpawnLocations` sont **construits au runtime** par `MapService` (Sprint 2).

---

## 3. Sprints détaillés

Durée estimée en **sessions** (une session ≈ une conversation de travail avec moi, rapport compris).

### Sprint 0 : Fondations (`sprint/00-foundations`)
- **Objectif** : un projet Rojo qui build, lint, se formate et exécute des tests, avec les briques communes.
- **Livrables** : `default.project.json`, `rokit.toml`, `selene.toml`, `stylua.toml`, `.gitignore` ; `Main.server.luau`/`ClientMain.client.luau` avec chargeur de services/controllers ; `Signal`, `Janitor`, `RateLimiter`, `Types` ; `RemoteDefinitions` + wrapper typé ; `UIFactory` + `Theme` (palette néon) ; squelettes de configs (valeurs réelles, pas de champs morts) ; runner de tests Lune + tests de `Signal`, `Janitor`, `RateLimiter` ; `docs/SETUP.md` (installation chez toi), `docs/CHANGELOG.md` ; script `scripts/check.sh` (format + lint + tests + build).
- **Fichiers principaux** : `default.project.json`, `src/shared/Util/*`, `src/shared/RemoteDefinitions.luau`, `src/server/Main.server.luau`, `src/client/ClientMain.client.luau`, `src/client/UI/UIFactory.luau`, `tests/*`.
- **Critères d'acceptation** : `rojo build` produit un `.rbxlx` ; `selene src` sans erreur ; `stylua --check` OK ; tous les tests Lune passent ; en Studio, le serveur et le client démarrent et loggent « services prêts » sans erreur.
- **Risques** : installation `cargo install` longue (compilation) ; luau-lsp indisponible ; compat require-by-string avec Selene.
- **Durée** : 1 session.

### Sprint 1 : Boucle de jeu (`sprint/01-game-loop`)
- **Objectif** : une partie complète jouable sans événements : lobby → partie → victoire → lobby.
- **Livrables** : `RoundStateMachine` (pur, testé), `GameService`/`RoundService` (min 2 / max 30, intermission, téléportation, préparation 10 s, phase « survie » placeholder sans danger = temps limite), détection des éliminations (mort, chute `KillY`, déconnexion), dernier survivant, retour lobby, arrivée en cours de partie → spectateur, spectateur de base (caméra qui suit un survivant, changement de cible) ; HUD minimal d'état (phase + timer) pour pouvoir tester.
- **Note** : la map n'existe qu'au Sprint 2 → au Sprint 1, une **plateforme de test** générée par code (une Part sol + spawns) sert de lobby/arène provisoires, remplacée au Sprint 2.
- **Critères d'acceptation** : tests unitaires de la machine à états (transitions, fin anticipée, égalité, déconnexions) ; en Studio (2-3 clients) une partie se lance, se termine et boucle.
- **Risques** : courses entre `CharacterAdded`/téléportation ; joueurs qui meurent pendant la téléportation.
- **Durée** : 1-2 sessions.

### Sprint 2 : Map procédurale (`sprint/02-procedural-map`)
- **Objectif** : l'arène néon, le lobby et les gradins générés par code.
- **Livrables** : `MapService`/`MapBuilder` (config-driven : zone centrale, anneaux, plateformes hautes, parcours parkour, zones sûres taguées, plateformes mobiles via `TweenService`/`AlignPosition`, gradins spectateurs avec vue dégagée, lobby, spawns), éclairage (`Lighting`, `Atmosphere`, `Bloom`), matériaux `Neon`/`Glass`, budget de Parts documenté, tags `CollectionService`.
- **Critères d'acceptation** : nombre de Parts < budget (compté par un test sur la config) ; chaque zone `SafeZone` existe ; spawns ≥ 30 ; en Studio : rendu cohérent, FPS stable en émulation mobile.
- **Risques** : esthétique difficile à juger sans visuel → itérations avec tes captures d'écran.
- **Durée** : 1-2 sessions.

### Sprint 3 : Moteur d'événements + CHAOS VOTE + 5 événements (`sprint/03-events-vote`)
- **Objectif** : le cœur du jeu.
- **Livrables** : framework d'événements (phases announce/warning/active/cleanup, Janitor, tag de secours, restauration des personnages), `EventSelector` (pur, testé : anti-répétition, mécaniques distinctes, poids, RNG injectable), `VoteTally` (pur, testé : majorité, égalité, aucun vote, votes invalides ignorés), `VoteService` (validation complète + rate limit + diffusion 4 Hz), **UI de vote** (3 cartes, compteur live, décompte, PC/mobile/gamepad), messages « LE CHAOS A PARLÉ ! » ; événements **Lava Rising, Meteor Shower, Low Gravity, Speed Madness, Ice World** ; bannière d'annonce minimale.
- **Critères d'acceptation** : couverture de tests des cas limites du vote ; un vote ne peut pas être émis par un mort, hors phase, deux fois, ou avec un index invalide (tests sur la fonction de validation pure) ; chaque événement se nettoie (aucune instance taguée restante après cleanup en Studio).
- **Risques** : sprint le plus gros → je peux le scinder en 3a (moteur + vote) / 3b (5 événements) si besoin (Q14).
- **Durée** : 2-3 sessions.

### Sprint 4 : Données & progression (`sprint/04-data-progression`)
- **Objectif** : persistance fiable des joueurs.
- **Livrables** : `PlayerDataService` (schéma versionné + migrations, `UpdateAsync`, retry borné/backoff, autosave 120 s, sauvegarde `PlayerRemoving` + `BindToClose`, verrou de session léger, mode mémoire si DataStore indisponible en Studio), `EconomyService` (pièces, XP), `LevelMath`, `RewardCalculator` (purs, testés), leaderstats, intégration au résumé de manche.
- **Critères d'acceptation** : tests des migrations, du calcul XP/niveaux et des récompenses ; en Studio (API Services activés) les données survivent à un rejoin.
- **Risques** : limites de débit DataStore ; tests réels impossibles chez moi.
- **Durée** : 1-2 sessions.

### Sprint 5 : HUD, écrans & CHAOS MASTER (`sprint/05-hud-chaos-master`)
- **Objectif** : l'expérience complète côté interface + le second hook.
- **Livrables** : HUD de partie (vivants, timer, événement en cours), annonces d'événements, écran de victoire/podium, menu lobby (Play / Shop / Inventory / Leaderboard / Daily / Settings : les onglets dont la fonctionnalité arrive plus tard **ne sont pas affichés** avant leur sprint, pour éviter les faux boutons), Settings fonctionnels (shake caméra, flashs, volume), spectateur amélioré ; `SpectatorPowerService` + `SpectatorPowerConfig` + logique pure de validation (cooldown, plafonds, fenêtre interdite) testée ; 4 pouvoirs (Météore lent, Bumper, Flaque glissante, Nuage d'encre) avec télégraphe ; UI Chaos Master ; récompenses spectateur plafonnées.
- **Critères d'acceptation** : tests de la validation des pouvoirs ; en Studio, un spectateur ne peut pas dépasser cooldown/plafond même en spammant le remote.
- **Durée** : 2 sessions.

### Sprint 6 : Événements 6+ & Final Chaos (`sprint/06-events-final-chaos`)
- **Livrables** : Tornado, Floor Is Lava, Giant Player, Darkness, Random Teleport, Bouncy World, Shrinking Arena, Tsunami (Rising Water selon Q3), ajout au pool de vote avec tags de mécanique ; phase **Final Chaos** (sélection de combinaisons compatibles, module pur testé).
- **Critères d'acceptation** : tests de la matrice de compatibilité ; chaque événement respecte le framework (avertissement ≥ 2 s pour tout danger mortel).
- **Durée** : 2 sessions.

### Sprint 7 : Boutique & cosmétiques (`sprint/07-shop`)
- **Livrables** : `ShopConfig` (catalogue, raretés), `ShopService` (achat validé serveur : prix depuis la config, solde, possession, transaction atomique dans `UpdateAsync`), `PurchaseValidator` (pur, testé), équipement/déséquipement, application des cosmétiques (couleurs/matériaux néon générés, trails, particules, emotes via animations **à IDs fournis**), UI Shop/Inventory.
- **Durée** : 2 sessions.

### Sprint 8 : Daily Rewards & objectifs (`sprint/08-daily-quests`)
- **Livrables** : `DailyRewardMath` (pur, testé : jours, reset de série, fuseau UTC), `RewardService`, UI animée 7 jours, objectifs/quêtes quotidiennes (ex. « survivre à 10 événements », « lancer 3 pouvoirs Chaos Master ») avec suivi serveur.
- **Durée** : 1-2 sessions.

### Sprint 9 : Social & monétisation (`sprint/09-social-monetization`)
- **Livrables** : `LeaderboardService` (OrderedDataStore, cache, rafraîchissement), panneau leaderboard (lobby + UI), amis, `PromptGameInvite` + bonus vérifié via `GetJoinData`, `MonetizationConfig` (IDs `nil` par défaut), Gamepasses (`UserOwnsGamePassAsync` + `PromptGamePassPurchaseFinished`), Developer Products avec `ProcessReceipt` idempotent (journal des `PurchaseId` dans les données joueur), messages spectaculaires.
- **Critères d'acceptation** : tests de l'idempotence du traitement de reçu (logique pure) ; aucun produit n'apparaît en UI si son ID est `nil`.
- **Durée** : 2 sessions.

### Sprint 10 : Audio, VFX & polish (`sprint/10-audio-vfx-polish`)
- **Livrables** : `AudioService/Controller` (IDs `nil` → silence propre), particules par événement, camera shake modéré (respecte Settings), transitions d'écran, onboarding court (vote expliqué dès la 1re partie, persistance « tutoriel vu »).
- **Durée** : 1-2 sessions.

### Sprint 11 : Sécurité & optimisation (`sprint/11-security-perf`)
- **Livrables** : audit de chaque remote (types, rate limit, état de partie), audit vote + Chaos Master, `AntiExploitService` (journal des violations, sanctions graduées : ignorer → kick, jamais de ban auto), vérifs de vitesse/téléportation serveur raisonnables, audit des connexions (Janitor partout), profilage (MicroProfiler guidé chez toi), passes mobile, `docs/ARCHITECTURE.md` final.
- **Durée** : 1-2 sessions.

**Total estimé : 17 à 24 sessions.**

---

## 4. Répartition code / manuel

### Fait par moi (code)
Tout le Luau (serveur, client, UI, map, événements, configs), les tests unitaires, la configuration Rojo et des outils, la documentation, les commits/push de branches.

### À faire par toi dans Studio / sur le Creator Hub
| Quand | Action |
|---|---|
| Sprint 0 | Installer Rokit puis `rokit install` (ou Rojo seul) ; installer le **plugin Rojo** dans Studio ; créer/ouvrir une place et `rojo serve` + Connect. |
| Sprint 1+ | Tester en **Test > Clients and Servers** (2-4 clients) selon les checklists. |
| Sprint 4 | Publier la place sur Roblox, activer **Game Settings > Security > Enable Studio Access to API Services** (DataStores). |
| Sprint 7 | Fournir/charger les **animations d'emotes** (IDs) si on garde les emotes. |
| Sprint 9 | Créer les **Gamepasses** et **Developer Products** sur le Creator Hub et renseigner leurs IDs dans `MonetizationConfig`. |
| Sprint 10 | Uploader ou choisir les **sons/images** (Creator Store) et renseigner `AudioConfig`/icônes. |
| Lancement | Icône, miniatures, description, questionnaire de maturité, réglages serveur (max 30 joueurs), tests sur mobile réel et console. |

Chaque config à remplir sera documentée dans `docs/CONFIG.md` (champ, format, où trouver l'ID).

---

## 5. Décisions de design nécessitant ton avis

1. **Fin de partie au temps limite** avec plusieurs survivants : victoire partagée (récompense divisée) ? Ou mort subite (Final Chaos s'intensifie jusqu'à 1 survivant) ?
2. **Mode test solo en Studio** : autoriser `MinPlayers = 1` uniquement dans Studio ?
3. **Rising Water** : le fusionner comme variante visuelle de Lava Rising, ou le supprimer ? (Tsunami est gardé car mécanique différente : mur horizontal.)
4. **Giant Player** : quel effet ? Ma proposition : 1 à 3 joueurs aléatoires deviennent géants (x2,5), plus lents, plus visibles, gros hitbox face aux autres événements. Alternative : *tout le monde* géant (arène qui devient étroite).
5. **Proposition de vote** : imposer au moins 1 événement létal parmi les 3 (évite les parties qui traînent) ?
6. **Spectateurs et vote** : vote réservé aux vivants (comme spécifié) ou vote spectateur à poids réduit ?
7. **Chaos Master** : pouvoirs individuels avec cooldown (ma proposition) ou vote collectif des spectateurs sur un piège ? Ciblage par **zones prédéfinies** (ma proposition) plutôt que libre ?
8. **Chaos Master** : interdire les pouvoirs pendant Final Chaos et/ou quand il ne reste que 2 survivants ? Afficher le pseudo du spectateur qui lance un pouvoir ?
9. **StreamingEnabled** désactivé : OK ?
10. **Récompense Daily jour 7** : cosmétique exclusif + 1500 pièces ? Et reset de série après 48 h sans réclamation ?
11. **VIP Gamepass** : +20 % pièces acceptable, ou VIP 100 % cosmétique (tag, couleur de chat, trail exclusif) ?
12. **DataStore** : implémentation maison comme demandé (ma recommandation, pour garder le contrôle et zéro dépendance) ou **ProfileStore** via Wally (éprouvé, verrou de session robuste) ?
13. **Langue** du jeu : UI en anglais (audience Roblox mondiale) avec messages FR en option, ou français uniquement ? Je propose un module `Strings` anglais par défaut, prêt pour la localisation.
14. **Sprint 3** : le garder en un bloc ou le scinder en 3a (moteur + vote + UI) / 3b (5 événements) pour des merges plus petits ?
15. **Branche de départ** de chaque sprint : `main` à jour (après ton merge) comme prévu ? Si tu ne merges pas entre deux sprints, je pars de la branche du sprint précédent et je te le signale.
