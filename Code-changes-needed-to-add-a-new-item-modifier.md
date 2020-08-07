Adding a new mod requires at least seven steps. I could get this down to four if I got rid of the object inheritance schema...

- Add the declaration to IYsITemTooltipInfo
- Add the declaration to classes that implement IYsITemTooltipInfo.
- Add serialization/deserialization routines (in YsItem or GenericItem, as appropriate).
- Add to client tooltip generation code.
- Add the sum code to YsItemSystem.
- Override the declaration (in MedievaItem or GenericItem), which references YsItemSystem.
- Finally, add the game logic code. This could be in GenericPlayer, YsPlayer, YsBattleMechanics, YsSpellSystem, YsSkillSystem...