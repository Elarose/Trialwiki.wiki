# This table contains mob template information


| Field  |
| ------------- |
| [TemplateId](#templateid) |
| [TranslationId](#translationid)  |
| [Name](#name)  |
| [Suffix](#suffix)  |
| [ClassType](#classtype)  | 
| [GuildName](#guildname)  |
| [ExamineArticle](#examinearticle)  |
| [MessageArticle](#messagearticle)  |
| [Model](#model)  |
| [Gender](#gender)  |
| [Size](#size)  |
| [Level](#level)  |
| [MaxSpeed](#maxspeed)  |
| [EquipmentTemplateID](#equipmenttemplateid)  |
| [ItemsListTemplateID](#itemslisttemplateid)  |
| [Flags](#flags)  |
| [MeleeDamageType](#meleedamagetype)  |
| [ParryChance](#parrychance)  |
| [EvadeChance](#evadechance)  |
| [BlockChance](#blockchance)  |
| [LeftHandSwingChance](#lefthandswingchance)  |
| [Spells](#spells)  |
| [Styles](#styles)  |
| [Strength](#strength)  |
| [Constitution](#constitution)  |
| [Dexterity](#dexterity)  |
| [Quickness](#quickness)  |
| [Intelligence](#intelligence)  |
| [Piety](#piety)  |
| [Charisma](#charisma)  |
| [Empathy](#empathy)  |
| [Abilities](#abilities)  |
| [AggroLevel](#aggrolevel)  |
| [Aggrorange](#aggrorange)  |
| [Race](#race)  |
| [BodyType](#bodytype)  |
| [MaxDistance](#maxdistance)  |
| [TetherRange](#tetherrange)  |
| [VisibleWeaponSlots](#visibleweaponslots)  |
| [ReplaceMobValues](#replacemobvalues)  |
| [PackageID](#packageid)  |
| [LastTimeRowUpdated](#lasttimerowupdated)  |
| [NpcTemplate_ID](#npctemplate_id)  |


# TemplateId
A unique guid string/id for the template

# TranslationId
TODO
# Name
Mob name displayed in game
# Suffix
These fields are related to in game translation, here you can describe the language article to be used when something is written about your mob. Example, females mobs are “She”, wisps mobs are “It”, when mob name is beginning with a vowel you can switch between “a” and “an”, and there is a lot of this specificity in other languages...
Unfortunately, I have no clue how to use this field... Get in contact with Urza!

# ClassType
| ClassType  | Description|
| ------------- | ----------- |
| DOL.GS.AlbionSITeleporter | ? |
| DOL.GS.AlbionTeleporter | ? |
| DOL.GS.AlchemistsMaster | ? |
| DOL.GS.ArmorCraftingMaster | ? |
| DOL.GS.ArtifactScholar | ? |
| DOL.GS.BasicCraftingMaster | ? |
| DOL.GS.Blacksmith | ? |
| DOL.GS.BuffMerchant | ? |
| DOL.GS.Cuuldurach | ? |
| DOL.GS.EmblemNPC | ? |
| DOL.GS.Enchanter | ? |
| DOL.GS.FletchingMaster | ? |
| DOL.GS.GameAtlanteanGlassMerchant | ? |
| DOL.GS.GameAuruliteMerchant | ? |
| DOL.GS.GameBoatStableMaster | ? |
| DOL.GS.GameBountyMerchant | ? |
| DOL.GS.GameDiamondSealsMerchant | ? |
| DOL.GS.GameDragonMerchant | ? |
| DOL.GS.GameEmeraldSealsMerchant | ? |
| DOL.GS.GameGuard | ? |
| DOL.GS.GameHastener | ? |
| DOL.GS.GameHealer | ? |
| DOL.GS.GameMerchant | ? |
| DOL.GS.GameNPC | ? |
| DOL.GS.GameSapphireSealsMerchant | ? |
| DOL.GS.GameStableMaster | ? |
| DOL.GS.GameTrainingDummy | ? |
| DOL.GS.GameVaultKeeper | ? |
| DOL.GS.Gjalpinulva | ? |
| DOL.GS.Golestandt | ? |
| DOL.GS.GuildRegistrar | ? |
| DOL.GS.HiberniaTeleporter | ? |
| DOL.GS.Keeps.FrontierHastener | ? |
| DOL.GS.Keeps.GuardCaster | ? |
| DOL.GS.Keeps.GuardFighter | ? |
| DOL.GS.Keeps.GuardHealer | ? |
| DOL.GS.Keeps.GuardStaticCaster | ? |
| DOL.GS.Keeps.GuardStealther | ? |
| DOL.GS.KingNPC | ? |
| DOL.GS.MarketExplorer | ? |
| DOL.GS.MidgardSITeleporter | ? |
| DOL.GS.MidgardTeleporter | ? |
| DOL.GS.NameRegistrar | ? |
| DOL.GS.Recharger | ? |
| DOL.GS.RoyalTreasuryClerk | ? |
| DOL.GS.Scholar | ? |
| DOL.GS.Scripts.GameHealer | ? |
| DOL.GS.Scripts.Recharger | ? |
| DOL.GS.SpellCraftingMaster | ? |
| DOL.GS.TailoringMaster | ? |
| DOL.GS.TaskMaster | ? |
| DOL.GS.ThroneRoomTeleporter | ? |
| DOL.GS.Trainer.AcolyteTrainer | ? |
| DOL.GS.Trainer.AlbionMaulerTrainer | ? |
| DOL.GS.Trainer.AlbionRogueTrainer | ? |
| DOL.GS.Trainer.AnimistTrainer | ? |
| DOL.GS.Trainer.ArmsmanTrainer | ? |
| DOL.GS.Trainer.BainsheeTrainer | ? |
| DOL.GS.Trainer.BardTrainer | ? |
| DOL.GS.Trainer.BerserkerTrainer | ? |
| DOL.GS.Trainer.BlademasterTrainer | ? |
| DOL.GS.Trainer.BonedancerTrainer | ? |
| DOL.GS.Trainer.CabalistTrainer | ? |
| DOL.GS.Trainer.ChampionTrainer | ? |
| DOL.GS.Trainer.ClericTrainer | ? |
| DOL.GS.Trainer.DiscipleTrainer | ? |
| DOL.GS.Trainer.DruidTrainer | ? |
| DOL.GS.Trainer.EldritchTrainer | ? |
| DOL.GS.Trainer.ElementalistTrainer | ? |
| DOL.GS.Trainer.EnchanterTrainer | ? |
| DOL.GS.Trainer.FighterTrainer | ? |
| DOL.GS.Trainer.ForesterTrainer | ? |
| DOL.GS.Trainer.FriarTrainer | ? |
| DOL.GS.Trainer.GuardianTrainer | ? |
| DOL.GS.Trainer.HealerTrainer | ? |
| DOL.GS.Trainer.HereticTrainer | ? |
| DOL.GS.Trainer.HeroTrainer | ? |
| DOL.GS.Trainer.HiberniaMaulerTrainer | ? |
| DOL.GS.Trainer.HunterTrainer | ? |
| DOL.GS.Trainer.InfiltratorTrainer | ? |
| DOL.GS.Trainer.MageTrainer | ? |
| DOL.GS.Trainer.MagicianTrainer | ? |
| DOL.GS.Trainer.MaulerTrainer | ? |
| DOL.GS.Trainer.MentalistTrainer | ? |
| DOL.GS.Trainer.MercenaryTrainer | ? |
| DOL.GS.Trainer.MidgardMaulerTrainer | ? |
| DOL.GS.Trainer.MidgardRogueTrainer | ? |
| DOL.GS.Trainer.MinstrelTrainer | ? |
| DOL.GS.Trainer.MysticTrainer | ? |
| DOL.GS.Trainer.NaturalistTrainer | ? |
| DOL.GS.Trainer.NecromancerTrainer | ? |
| DOL.GS.Trainer.NightshadeTrainer | ? |
| DOL.GS.Trainer.PaladinTrainer | ? |
| DOL.GS.Trainer.RangerTrainer | ? |
| DOL.GS.Trainer.ReaverTrainer | ? |
| DOL.GS.Trainer.RogueTrainer | ? |
| DOL.GS.Trainer.RunemasterTrainer | ? |
| DOL.GS.Trainer.SavageTrainer | ? |
| DOL.GS.Trainer.ScoutTrainer | ? |
| DOL.GS.Trainer.SeerTrainer | ? |
| DOL.GS.Trainer.ShadowbladeTrainer | ? |
| DOL.GS.Trainer.ShamanTrainer | ? |
| DOL.GS.Trainer.SkaldTrainer | ? |
| DOL.GS.Trainer.SorcererTrainer | ? |
| DOL.GS.Trainer.SpiritmasterTrainer | ? |
| DOL.GS.Trainer.StalkerTrainer | ? |
| DOL.GS.Trainer.ThaneTrainer | ? |
| DOL.GS.Trainer.TheurgistTrainer | ? |
| DOL.GS.Trainer.ValewalkerTrainer | ? |
| DOL.GS.Trainer.ValkyrieTrainer | ? |
| DOL.GS.Trainer.VampiirTrainer | ? |
| DOL.GS.Trainer.VikingTrainer | ? |
| DOL.GS.Trainer.WardenTrainer | ? |
| DOL.GS.Trainer.WarlockTrainer | ? |
| DOL.GS.Trainer.WarriorTrainer | ? |
| DOL.GS.Trainer.WizardTrainer | ? |
| DOL.GS.WeaponCraftingMaster | ? |

# GuildName
The guild name the NPC displays
# ExamineArticle
These fields are related to in game translation, here you can describe the language article to be used when something is written about your mob. Example, females mobs are “She”, wisps mobs are “It”, when mob name is beginning with a vowel you can switch between “a” and “an”, and there is a lot of this specificity in other languages...
Unfortunately, I have no clue how to use this field... Get in contact with Urza!

# MessageArticle
These fields are related to in game translation, here you can describe the language article to be used when something is written about your mob. Example, females mobs are “She”, wisps mobs are “It”, when mob name is beginning with a vowel you can switch between “a” and “an”, and there is a lot of this specificity in other languages...
Unfortunately, I have no clue how to use this field... Get in contact with Urza!

# Model
The ModelID of the mob which can be split for randomized appearances
# Gender
Gender of mob

| Value | Description|
| ------------- | ----------- |
| 0 | Male |
| 1 | Female |

# Size
The size of the mob which can be split for randomized heights
# Level
The level of the mob
# MaxSpeed
The maximum movement speed of the mob
# EquipmentTemplateID
The [NpcEquipment](https://github.com/Elarose/Trialwiki/wiki/npcequipment) of armor and weapons the mob uses
# ItemsListTemplateID
The [MerchantItem](https://github.com/Elarose/Trialwiki/wiki/merchantitem) Id of items the mob can sell
# Flags
Flags which can be added together for multiple behaviors or used singly to add special mob functions

| Flags | Description |
| -------- | ------------- |
| 1 | Ghost |
| 2 | Stealthed |
| 4 | Doesn't show name |
| 8 | Cannot Target |
| 16 | Friendly |
| 32 | Flying |
| 64 | Torch |
| 128 | Statue |
| 256 | Swimming |

# MeleeDamageType
The type of melee damage a mob will use

| Values | Description |
| -------- | ------------- |
| 1 | Crush |
| 2 | Slash |
| 3 | Thrust |

# ParryChance
The chance in percent from 1 - 100% the mob can parry
# EvadeChance
The chance in percent from 1 - 100% the mob can evade
# BlockChance
The chance in percent from 1 - 100% the mob can block
# LeftHandSwingChance
The chance in percent from 1 - 100% the mob can use the weapon in their left hand
# Spells
The [Spell](https://github.com/Elarose/Trialwiki/wiki/spell) table that describes the spells a mob or NPC can use. This is splittable

# Styles 
The [style](https://github.com/Elarose/Trialwiki/wiki/style) of the spell the mob or NPC uses. This is splittable

# Strength
How much strength stat the mob has, the base is 30
# Constitution
How much constitution stat the mob has, the base is 30
# Dexterity
How much dexterity stat the mob has, the base is 30
# Quickness
How much quickness stat the mob has, the base is 30
# Intelligence
How much intelligence stat the mob has, the base is 30
# Piety
How much piety stat the mob has, the base is 30
# Charisma
How much charisma stat the mob has, the base is 30
# Empathy
How much empathy stat the mob has, the base is 30
# Abilities
String that lists the [Ability](https://github.com/Elarose/Trialwiki/wiki/ability) KeyName of the Mob/NPC piped with Ability level for example: “Intercept|1;CCImmunity|1” will give the Mob/NPC the listed abilities

# Race
The [Race](https://github.com/Elarose/Trialwiki/wiki/race) of the mob
# AggroLevel
A number representing Aggressiveness of the Mob/NPC can be modified by Realm ownership and Faction relations

| Values | Description |
| -------- | ------------- |
| 0 - 25 | Friendly |
| 25 - 50 | Neutral |
| 50 - 75 | Hostile |
| 75 - 100 | Aggresive |

# Aggrorange
Range from Mob/NPC at which Aggro Level is used to check if Mob/NPC will attack or not (The higher the Aggro Level, the higher the chances are of being attacked within Aggro Range)

# BodyType
The type of mob

| Values | Description |
| -------- | ------------- |
| 0 | None |
| 1 | Animal |
| 2 | Demon |
| 3 | Dragon |
| 4 | Elemental |
| 5 | Giant |
| 6 | Humanoid |
| 7 | Insect |
| 8 | Magical |
| 9 | Reptile |
| 10 | Plant |
| 11 | Undead |

# MaxDistance
The maximum distance a mob will travel before returning to its position
# TetherRange
A range checked for pulling purposes
# VisibleWeaponSlots TODO
Values used to display which weapons the mob has out

| Value | Description|
| ------------- | ----------- |
| 0 | None Loaded |
| 1 | Nothing?? |
| 2 | Ranged bow too??|
| 16 | One Handed & Shield |
| 31 | One Handed & Shield too? left sheath shield same side ghost mob |
| 34 | Two Handed |
| 51 | Ranged |
| 240 | One Handed |
| 243 | One Handed & Ranged |
| 255 | No Weapon |

# ReplaceMobValues
Used to tell the server whether to overwrite the [Mob](https://github.com/Elarose/Trialwiki/wiki/mob) values

| Value | Description|
| ------------- | ----------- |
| 0 | Don't Overwrite |
| 1 | Overwrite |

# PackageID
This is just a comment field

# LastTimeRowUpdated
The last time this database row was updated
# NpcTemplate_ID
A unique guid string/id for the template



