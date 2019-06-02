This table contains the maximum amount of loot a mob can drop per kill


| Field  |
| ------------- |
| [MobName](#mobname) |
| [LootTemplateName](#loottemplatename)  |
| [DropCount](#dropcount)  |
| [Count](#count)  |
| [LastTimeRowUpdated](#lasttimerowupdated)  | 
| [MobXLootTemplate_ID](#mobxloottemplate_id)  |


Name FROM NPC NAME FIELD

Name of the Mob/NPC that will be displayed, if this is set through the NPCTemplate table this means your Mob/NPC is templated, the LootTemplate table lookup will occur on the TemplateID before doing a lookup on Name! In current Public Database most of the NPCTemplate are match against LootTemplate table using Name field, this should be set to TemplateID field for better customization. For example you can create a NPCTemplate for a New Frontier “Basilisk” attached to LootTemplate using TemplateID and have “Stones of reward” dropping only in NF, for others inland “Basilisk” you just attach to the Name field in LootTemplate for common loots, this will make all “Basilisk” drop common loots but those in NF are dropping more stuff due to the TemplateID matching LootTemplate!



# MobName
The ItemTemplate
# loottemplatename
# DropCount
# Count
# LastTimeRowUpdated
The last time this database row was updated
# MobxLootTemplate_ID