# CustomCommands — Fork SkyXNetwork (4.3.1-skyxnetworkbeta)

Fork maintenu par **SkyXNetwork** de CustomCommands de GuillaumeVDN ([GitLab](https://gitlab.com/GuillaumeVDN/customcommands) / [miroir GitHub](https://github.com/GuillaumeVDN/plugin-customcommands)), patché pour **Paper 26.1.2**.

Base du fork : version upstream **4.3.0** + correctifs SkyXNetwork → **4.3.1-skyxnetworkbeta**.

## Correctifs (résumé)

Aucun changement fonctionnel n'a été nécessaire : le `ExceptionInInitializerError` au démarrage (`ActionTypeNone.<init>` → `CommonMats`) était une conséquence directe du crash de GCore sur Paper 26.1.2 (voir [gcore/README.md](../gcore/README.md)). Une fois GCore patché, CustomCommands s'active normalement.

Le seul changement est la migration du build de l'ancien projet Eclipse vers Maven, et le bump de version.

## Build

```bash
# nécessite d'abord le build de GCore dans le même réacteur (voir README racine)
mvn -DskipTests package
# jar : customcommands/target/CustomCommands.jar
```

Voir le [README racine](../README.md) pour le contexte, l'avertissement d'usage et les crédits.
