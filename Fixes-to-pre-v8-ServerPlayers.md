I ran this code to fix my mistakes with allowing people to push their attributes much higher than would have been allowed in the base game, and to fix bugs with initial attributes and the thieves shrine.

        public virtual void Deserialize(IReader reader) {
            int version = reader.ReadInt();
            Read(reader, version);
            MapData.Deserialize(reader);
            if (version >= 6) {
                _CanReturnToSavedPosition = reader.ReadBool();
            }
            if (version < 8) {
                RetroactivelyCalculateAttributeMaxes();
            }
            // Deserialize_FixMaxesBug(); -- only needs to be run once.
            // Deserialize_FixThievesShineBug(); -- only needs to be run once.
            _SavedMapID = reader.ReadShort();
            _SavedPosition = new MapPoint(reader);
            if (version >= 10) {
                LastOnline = DateTime.FromBinary(reader.ReadLong());
            }
        }

        private void RetroactivelyCalculateAttributeMaxes() {
            StringBuilder sb = new StringBuilder();
            sb.AppendLine($"{Name} ({Race} {Class})");
            CanoProgInitial initial = LegacyAssets.GetProgressionInitial((int)Race, (int)Class);
            // set initial maxes:
            StrengthMax = initial.StrengthMax;
            DefenseMax = initial.DefenseMax;
            AgilityMax = initial.AgilityMax;
            InitiativeMax = initial.InitiativeMax;
            sb.AppendLine($"    Initial maxes:");
            sb.AppendLine($"        Str {StrengthMax}");
            sb.AppendLine($"        Def {DefenseMax}");
            sb.AppendLine($"        Agi {AgilityMax}");
            sb.AppendLine($"        Ini {InitiativeMax}");
            // map 14 - "Blessed X or X, you may continue the quest":
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_HumanThief) == 1 && 
                (Race == ECharacterRace.Human || Class == ECharacterClass.Thief)) {
                sb.AppendLine($"    Blessed Hum/Thf Door: +1 Str, +1 Dex");
                StrengthMax += 1;
                DefenseMax += 1;
            }
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_OrcCleric) == 1 &&
                (Race == ECharacterRace.Orc || Class == ECharacterClass.Cleric)) {
                sb.AppendLine($"    Blessed Orc/Clr Door: +1 Str, +1 Dex");
                StrengthMax += 1;
                DefenseMax += 1;
            }
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_ElfBarb) == 1 &&
                (Race == ECharacterRace.Elf || Class == ECharacterClass.Barbarian)) {
                sb.AppendLine($"    Blessed Elf/Brb Door: +1 Str, +1 Dex");
                StrengthMax += 1;
                DefenseMax += 1;
            }
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_TrollRanger) == 1 &&
                (Race == ECharacterRace.Troll || Class == ECharacterClass.Ranger)) {
                sb.AppendLine($"    Blessed Trl/Rng Door: +1 Str, +1 Dex");
                StrengthMax += 1;
                DefenseMax += 1;
            }
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_DwarfKnight) == 1 &&
                (Race == ECharacterRace.Dwarf || Class == ECharacterClass.Knight)) {
                sb.AppendLine($"    Blessed Dwf/Kgt Door: +1 Str, +1 Dex");
                StrengthMax += 1;
                DefenseMax += 1;
            }
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_GnomeWizard) == 1 &&
                (Race == ECharacterRace.Gnome || Class == ECharacterClass.Wizard)) {
                sb.AppendLine($"    Blessed Gnm/Wiz Door: +1 Str, +1 Dex");
                StrengthMax += 1;
                DefenseMax += 1;
            }
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_HalflingKeyCleo) == 1 &&
                (Race == ECharacterRace.Halfling)) {
                sb.AppendLine($"    Blessed Hlf Door:     +1 Str, +1 Dex");
                StrengthMax += 1;
                DefenseMax += 1;
            }
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_GremlinPickCleo) == 1 &&
                (Race == ECharacterRace.Gremlin)) {
                sb.AppendLine($"    Blessed Grm Door:     +1 Str, +1 Dex");
                StrengthMax += 1;
                DefenseMax += 1;
            }
            // map 20 - Visited Wyn's Fountain
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_WynFountain) == 1) {
                sb.AppendLine($"    Wyn fountain:         +3 Ini");
                InitiativeMax += 3;
            }
            // map 24 - Troll Fountain
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_TrollFountain) == 1) {
                sb.AppendLine($"    Troll fountain:       +2 Str, +2 Def");
                StrengthMax += 2;
                DefenseMax += 2;
            }
            // --- you can have access to JUST ONE of these bonuses from map 24 ------------------
            // orcs and trolls have access to strength:
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_Map24Str) == 1 &&
                (Race == ECharacterRace.Orc || Race == ECharacterRace.Troll)) {
                sb.AppendLine($"    Map24 Orc/Trl bonus:  +3 Str");
                StrengthMax += 3;
            }
            // gremlins and dwarves have access to defense:
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_Map24Def) == 1 &&
                (Race == ECharacterRace.Gremlin || Race == ECharacterRace.Dwarf)) {
                sb.AppendLine($"    Map24 Grm/Dwf bonus:  +3 Def");
                DefenseMax += 3;
            }
            // elves and gnomes have access to agility:
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_Map24Agi) == 1 &&
                (Race == ECharacterRace.Elf || Race == ECharacterRace.Gnome)) {
                sb.AppendLine($"    Map24 Elf/Gnm bonus:  +3 Agi");
                AgilityMax += 3;
            }
            // humans and halflings have access to initiative:
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_Map24Ini) == 1 &&
                (Race == ECharacterRace.Human || Race == ECharacterRace.Halfling)) {
                sb.AppendLine($"    Map24 Hum/Hlf bonus:  +3 Ini");
                InitiativeMax += 3;
            }
            // --- end selective map 24 bonuses --------------------------------------------------
            // map 25 - blackjack and cribbage fountains
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_BlackjackFountain) == 1) {
                sb.AppendLine($"    Blackjack Fountain:   +3 Agi");
                AgilityMax += 3;
            }
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_CribbageFountain) == 1) {
                sb.AppendLine($"    Cribbage Fountain:    +3 Ini");
                InitiativeMax += 3;
            }
            // map 26
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_Map26Dex) == 1) {
                // do nothing here, as dex capping is built into the level up system, not handled here
            }
            // map 29 - fountain of attributes:
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_FountainOfAttr) == 1) {
                sb.AppendLine($"    Attrib Fountain:      +2 Str, +1 Def");
                StrengthMax += 2;
                DefenseMax += 1;
            }
            // map 31
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagModAttr_DragonBreathFountain) == 1) {
                sb.AppendLine($"    Dragon Breath Fn:     +1 Str, +1 Def, +1 Agi, +1 Ini");
                StrengthMax += 1;
                DefenseMax += 1;
                AgilityMax += 1;
                InitiativeMax += 1;
            }
            sb.AppendLine($"    Current maxes:");
            sb.AppendLine($"        Str {StrengthMax}");
            sb.AppendLine($"        Def {DefenseMax}");
            sb.AppendLine($"        Agi {AgilityMax}");
            sb.AppendLine($"        Ini {InitiativeMax}");
            // cap attributes:
            bool didCap = false;
            if (Strength > StrengthMax) {
                didCap = true;
                sb.AppendLine($"    str>max: {Strength}>{StrengthMax}");
                _AttributePointsRemaining += (ushort)(Strength - StrengthMax);
                Strength = StrengthMax;
            }
            if (Defense > DefenseMax) {
                didCap = true;
                sb.AppendLine($"    def>max: {Defense}>{DefenseMax}");
                _AttributePointsRemaining += (ushort)(Defense - DefenseMax);
                Defense = DefenseMax;
            }
            if (Agility > AgilityMax) {
                didCap = true;
                sb.AppendLine($"    agi>max: {Agility}>{AgilityMax}");
                _AttributePointsRemaining += (ushort)(Agility - AgilityMax);
                Agility = AgilityMax;
            }
            if (Initiative > InitiativeMax) {
                didCap = true;
                sb.AppendLine($"    ini>max: {Initiative}>{InitiativeMax}");
                _AttributePointsRemaining += (ushort)(Initiative - InitiativeMax);
                Initiative = InitiativeMax;
            }
            if (didCap) {
                Console.WriteLine(sb.ToString());
            }
            /*int maxAttributePoints = (StrengthMax - Strength) + (DefenseMax - Defense) - (AgilityMax - Agility) - (InitiativeMax - Initiative);
            if (_AttributePointsRemaining > maxAttributePoints) {
                _AttributePointsRemaining = (ushort)maxAttributePoints;
            }*/
        }
        
        /// <summary>
        /// Fixes a bug introduced with maxes. This only needs to be run one time, and after that, can be deleted.
        /// </summary>
        private void Deserialize_FixMaxesBug() {
            if (StrengthMax == 0) { // fix bug - one time thing
                CanoProgInitial initial = LegacyAssets.GetProgressionInitial((int)Race, (int)Class);
                Strength = initial.Strength;
                Defense = initial.Defense;
                Agility = initial.Agility;
                Initiative = initial.Initiative;
                StrengthMax = initial.StrengthMax;
                DefenseMax = initial.DefenseMax;
                AgilityMax = initial.AgilityMax;
                InitiativeMax = initial.InitiativeMax;
                _AttributePointsRemaining -= (ushort)(Strength + Defense + Agility + Initiative);
            }
        }

        /// <summary>
        /// Fixes a bug introduced with the IsMoveForward change. This only needs to be run one time, and after that, can be deleted.
        /// </summary>
        private void Deserialize_FixThievesShineBug() {
            if (MapData.GetFlag(AMap.FlagTypeDungeon, AMap.FlagLabryinthITeachSkill) == 1) {
                if (GetSkillLevelOneIndexed(0x0D) == 0) {
                    SetSkillLevelOneIndexed(0x0D, 1);
                    Console.WriteLine($"{Name} visited the Thieves Shrine, but did not gain Detection.");
                }
                if (GetSkillLevelOneIndexed(0x0E) == 0) {
                    SetSkillLevelOneIndexed(0x0E, 1);
                    Console.WriteLine($"{Name} visited the Thieves Shrine, but did not gain Lockpicking.");
                }
                if (GetSkillLevelOneIndexed(0x0C) == 0) {
                    SetSkillLevelOneIndexed(0x0C, 1);
                    Console.WriteLine($"{Name} visited the Thieves Shrine, but did not gain Bard.");
                }
                if (GetSkillLevelOneIndexed(0x0F) == 0) {
                    SetSkillLevelOneIndexed(0x0F, 1);
                    Console.WriteLine($"{Name} visited the Thieves Shrine, but did not gain Pickpocketing.");
                }
            }
        }