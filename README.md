# CustomCommands & GCore - Fork SkyXNetwork (Paper 26.1.2)

Fork maintenu par **SkyXNetwork** des plugins GCore et CustomCommands de **GuillaumeVDN**, spécifiquement patché pour fonctionner sur **Paper 26.1.2** (Minecraft 26.1.2, protocole 775).

> ⚠️ **Usage réservé**
> Ce fork est destiné **exclusivement aux serveurs SkyXNetwork**.
> Il est fourni tel quel, sans garantie : **SkyXNetwork décline toute responsabilité** en cas de problème si ce fork est utilisé en dehors de l'infrastructure SkyXNetwork.

## Structure du dépôt

| Dossier            | Contenu                                                            |
|--------------------|--------------------------------------------------------------------|
| [`gcore/`](gcore/) | GCore **8.50.3-skyxnetworkbeta** — bibliothèque cœur de GuillaumeVDN |
| [`customcommands/`](customcommands/) | CustomCommands **4.3.1-skyxnetworkbeta** — dépend de GCore |

Les deux projets sont des modules Maven : un seul `mvn package` à la racine construit les deux jars.

## Relation avec les dépôts upstream

Ce dépôt contient l'**historique git complet des deux projets upstream** (importé via `git subtree`), sur lequel les correctifs SkyXNetwork sont appliqués comme commits. Le badge GitHub « forked from » n'est pas affiché (GitHub limite un fork à un seul parent), mais la lignée git est bien celle des dépôts originaux.

Upstreams déclarés en remotes :

- `upstream-gcore` → https://github.com/GuillaumeVDN/plugin-gcore (branche `master`, base du fork GCore)
- `upstream-customcommands` → https://github.com/GuillaumeVDN/plugin-customcommands (branche `master`, base du fork CustomCommands)

Synchronisation avec l'upstream (exemple pour GCore) :

```bash
git fetch upstream-gcore
git subtree pull --prefix=gcore upstream-gcore master --message "Merge upstream gcore"
# puis rebuild + tests ; en cas de conflit, résolution manuelle standard
```

## Build

Prérequis : JDK 21+ (JDK 25 recommandé, c'est la JVM requise par Paper 26.1.2) et Maven 3.9+.

```bash
mvn -DskipTests package
```

Les jars finaux :

- `gcore/target/GCore.jar`
- `customcommands/target/CustomCommands.jar`

(Des jars prêts à l'emploi sont également attachés à chaque [release GitHub](https://github.com/XPaladiumyX/CustomCommands/releases).)

## Correctifs apportés par rapport aux versions originales

### GCore

- **Détection de version Paper 26.x** : ajout des entrées `MC_1_26_R1` / `MC_1_26_R2` dans `Version` avec prise en charge des deux formats de chaîne de version (`26.1.2.build.74-stable` sans préfixe `1.`, ou `1.26.1.2-…` selon le fork). Avant ce fix, le serveur était détecté comme `MC_1_21_R1` (via le fallback paquet NMS `net.minecraft`).
- **Correction de la table des matériaux** : `CHAIN` a été renommé `IRON_CHAIN` dans Minecraft 26.1 ; la table `materials.yml` mappe désormais `CHAIN` vers `IRON_CHAIN` sur `>=1.26.1`. C'était la cause du crash de chargement (`Couldn't register material CHAIN … don't exist even though we're running this version`) et de la NPE en cascade sur `ConfigGCore.mats`.
- **Sons sur Paper 26.x** : `org.bukkit.Sound` est devenu une interface adossée au registre (`OldEnum`) dont les constantes exposent des clés à points (`block.chain.break`) au lieu des anciens noms Bukkit (`BLOCK_CHAIN_BREAK`). La résolution des sons passe désormais aussi par les constantes historiques de l'interface (réflexion, résultat mis en cache), ce qui permet à tous les sons existants d'être résolus ; les quelques sons réellement supprimés en 26.x (`ENTITY_WOLF_HOWL`, `ENTITY_LEASH_KNOT_*`, `ENTITY_PUFFER_FISH_AMBIENT`) sont remappés dans `sounds.yml` vers leurs équivalents les plus proches (`ENTITY_WOLF_GROWL`, `ITEM_LEAD_BREAK`/`ITEM_LEAD_TIED`, `ENTITY_PUFFER_FISH_FLOP`).
- **Particules** : `SPELL_MOB_AMBIENT` → `ENTITY_EFFECT` et `BARRIER` → `BLOCK_MARKER` sur `>=1.20.5`.
- **Mappings NMS sur Paper 26.x** : `com.destroystokyo.paper.PaperConfig` a disparu de l'API Paper 26 ; la détection des mappings Mojang (`MOJANG_MAPPINGS`, nécessaire au NBT, aux NPCs et aux paquets) passe aussi par `io.papermc.paper.ServerBuildInfo`.

### CustomCommands

- **Correction indirecte** : le `ExceptionInInitializerError` au démarrage (via `CommonMats`) était une conséquence directe du crash de GCore décrit ci-dessus. Une fois GCore patché, CustomCommands s'active normalement - aucun changement fonctionnel n'a été nécessaire.
- Le build a été migré de l'ancien projet Eclipse vers Maven (aucun changement de code métier).

## Crédits

Plugins originaux : **GuillaumeVDN** ([GitLab](https://gitlab.com/GuillaumeVDN), [SpigotMC — GCore](https://www.spigotmc.org/resources/gcore.24180/)) — dépôts originaux : [gcore](https://gitlab.com/GuillaumeVDN/gcore) / [customcommands](https://gitlab.com/GuillaumeVDN/customcommands) (miroirs GitHub : [plugin-gcore](https://github.com/GuillaumeVDN/plugin-gcore), [plugin-customcommands](https://github.com/GuillaumeVDN/plugin-customcommands)).

Merci à l'auteur original pour son travail et son code open-source.

## Licence

Les plugins originaux sont © GuillaumeVDN. CustomCommands est distribué sous sa licence d'origine (voir `customcommands/LICENSE.txt` : utilisation non commerciale, crédit obligatoire) ; GCore est distribué tel que publié par son auteur sur SpigotMC. Ce fork conserve ces conditions, crédite l'auteur et est réservé à un usage interne SkyXNetwork (non commercial).
