# GCore — Fork SkyXNetwork (8.50.3-skyxnetworkbeta)

Fork maintenu par **SkyXNetwork** de GCore de GuillaumeVDN ([GitLab](https://gitlab.com/GuillaumeVDN/gcore) / [SpigotMC](https://www.spigotmc.org/resources/gcore.24180/) / [miroir GitHub](https://github.com/GuillaumeVDN/plugin-gcore)), patché pour **Paper 26.1.2**.

Base du fork : branche `master` upstream (version 8.50.2, support 1.21.3) + correctifs SkyXNetwork → **8.50.3-skyxnetworkbeta**.

## Correctifs (résumé)

- **Version** : entrées `MC_1_26_R1` / `MC_1_26_R2` dans `lib/compatibility/Version.java`, avec prise en charge des formats de version Paper 26.x avec et sans préfixe `1.` (`26.1.2.build.74-stable` / `1.26.1.2-…`).
- **Matériaux** : `CHAIN` → `IRON_CHAIN` (`materials.yml`, `>=1.26.1`) — corrige le crash de chargement et la NPE `ConfigGCore.mats`.
- **Sons** : résolution par constantes historiques de l'interface `Sound` (Paper 26.x / `OldEnum`) dans `ObjectUtils.soundTypeOrNull`, et remappages `sounds.yml` pour les sons supprimés en 26.x.
- **Particules** : `SPELL_MOB_AMBIENT` → `ENTITY_EFFECT`, `BARRIER` → `BLOCK_MARKER` (`>=1.20.5`).
- **Mappings NMS** : détection `MOJANG_MAPPINGS` compatible Paper 26.x (`io.papermc.paper.ServerBuildInfo`).

## Build

```bash
mvn -DskipTests package
# jar : gcore/target/GCore.jar
```

Voir le [README racine](../README.md) pour le contexte, l'avertissement d'usage et les crédits.
