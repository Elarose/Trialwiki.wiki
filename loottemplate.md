# This table contains the drop information of mobs


| Field  |
| ------------- |
| [TemplateName](#templatename) |
| [ItemTemplateID](#itemtemplateid)  |
| [Chance](#chance)  |
| [Count](#count)  |
| [LastTimeRowUpdated](#lasttimerowupdated)  | 
| [LootTemplate_ID](#loottemplate_id)  |

Name FROM NPC NAME FIELD

Name of the Mob/NPC that will be displayed, if this is set through the NPCTemplate table this means your Mob/NPC is templated, the LootTemplate table lookup will occur on the TemplateID before doing a lookup on Name! In current Public Database most of the NPCTemplate are match against LootTemplate table using Name field, this should be set to TemplateID field for better customization. For example you can create a NPCTemplate for a New Frontier “Basilisk” attached to LootTemplate using TemplateID and have “Stones of reward” dropping only in NF, for others inland “Basilisk” you just attach to the Name field in LootTemplate for common loots, this will make all “Basilisk” drop common loots but those in NF are dropping more stuff due to the TemplateID matching LootTemplate!


# TemplateName
The ItemTemplate
# ItemTemplateID
The Id_nb name from [ItemTemplate](https://github.com/Elarose/Trialwiki/wiki/itemtemplate#Id_nb)
# Chance
# Count
# LastTimeRowUpdated
The last time this database row was updated
# LootTemplate_ID