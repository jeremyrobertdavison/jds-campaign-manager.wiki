> **Development preview — v0.5.0:** Based on the `development/v0.5.0-ability-library` branch. Not a published release; final release gates remain open. Interface details may change.

# Reusing creature abilities

The reusable Ability Library transfers structured abilities into the current creature as independent copies.

## Example: Aboleth Tentacle

1. Open Creature Creator and start or open a draft.
2. Find the Ability Library and search for `Aboleth`.
3. Locate `Tentacle` and drag it into Assigned components, or use its Add button.
4. Review the transferred description and available attack/damage mechanics, activation, reach and usage details. Unmodeled mechanics require manual review.
5. Rename or edit the copied ability. Confirm the source remains unchanged.
6. Test supported clickable attack and damage rolls, save the creature and reopen it to confirm persistence.

The library also supports source and activation filters. Custom reusable templates and structured sequences are described in the development README; review sequence dependencies and warnings before export. The library transfer is not a guarantee of complete mechanical extraction from every SRD ability.

See [recorded ability-library acceptance](https://github.com/jeremyrobertdavison/jds-campaign-manager/blob/development/v0.5.0-ability-library/docs/CREATURE_CREATOR_ABILITY_LIBRARY_ACCEPTANCE.md) for the maintainer-reported test scope.
