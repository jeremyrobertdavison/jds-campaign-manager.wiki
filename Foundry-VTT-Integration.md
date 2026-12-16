> **Documentation status:** Based on the v0.4.0 feature documentation on `main` and the published v0.4.1 release. Instructions have not been independently walked through in the installed application. JDCM is alpha software.

# Foundry VTT integration

The published feature set supports standalone reference Items: spells, weapons, armor, equipment, magic items and feats. Export individual JSON documents or a ZIP of individual documents (up to 500 selected records). Extract bulk ZIPs before importing.

JDCM can also preview and import one supported D&D5e Item JSON as independent homebrew. No Foundry server credentials are required for these file-based workflows.

| Foundry version | Target D&D5e system |
| --- | --- |
| 12 | 4.4.4 |
| 13 | 5.2.4 |
| 14 | 6.1.2 |

These are conversion schema targets, not a promise that every feature works in every Foundry installation. Published standalone Item support is reference-level; Activities, Active Effects, full automation and lossless round trips are not supported. Review imported data before use. See [technical integration notes](https://github.com/jeremyrobertdavison/jds-campaign-manager/blob/main/docs/FOUNDRY_INTEGRATION.md).

## Development preview: v0.5.0 NPC Actors

The development branch adds native NPC Actor export with embedded Items and Activities. Save a creature, select **Export to Foundry VTT**, choose a target and artwork options, and review warnings. Extract the resulting ZIP; upload artwork to the specified paths in Foundry user data and import `actor.json` into a disposable NPC Actor using Import Data. Do not install the ZIP as a module.

Check attacks, damage, save DCs, healing, activation, usage and recharge. Passive traits remain passive. Complex targeting, conditional effects, multiattack automation and some overrides require manual handling. See [development export guide](https://github.com/jeremyrobertdavison/jds-campaign-manager/blob/development/v0.5.0-ability-library/docs/CREATURE_CREATOR_FOUNDRY_EXPORT.md).
