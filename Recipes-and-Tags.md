# Recipes and Tags
## Diamond Converter Recipe JSON
### How to make custom Diamond Converter recipes:
Firstly, you need to have a datapack to put them in, if you don't know how to do that, there are many good tutorials on YouTube.<br>
Once you have a datapack, inside the "data" folder you need to create a folder named "tbbmod", one inside that called "recipes". This is where you'd put your JSON files. <br>
These files need to be named with the casing "recipe_name.json". Inside this file, which can be opened in notepad, the recipe type needs to be "tbbmod:diamond_converting". Then there needs to be an array of two items called "ingredients", these two items correspond with the two input slots of the Diamond Converter. You cannot specify the item count in the input slots. The output item can have a custom output count of 64 or under.<br><br>
As an example, here is the recipe file for the Diamond to BeastBoss Banana (diamond_to_beastboss_banana.json):<br>
> { <br>
&nbsp;&nbsp;&nbsp;"type": "tbbmod:diamond_converting",<br>
&nbsp;&nbsp;&nbsp;"ingredients": [<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"item": "minecraft:diamond"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"item": "tbbmod:beastboss_banana"<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;],<br>
&nbsp;&nbsp;&nbsp;"output": {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"item": "tbbmod:beastboss_banana",<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"count": 8<br>
&nbsp;&nbsp;&nbsp;}<br>
}
## Wood Changer Valuables Tag
### What is it used for?
This tag is used by the BeastBoss Wand to determine what blocks are considered valuable. It includes all ores, chests, resource blocks and spawners.<br>
### How to add blocks to the tag
There are two ways, one is for adding custom ores, chests or resource blocks while the other is for registering any other blocks as valuable.<br><br>
The first way is to add your custom blocks to the "forge/ores", "forge/chests" and the "forge/storage_blocks" tag files. This will automatically work with the BeastBoss Wand.<br>
The second one is to have a datapack with a tag addition. This is done in the "data/forge/tags/blocks" folder, where you need to create a file called "wood_changer_valuables.json".<br> Here you can list all of the blocks you want to _add_ to the valuables list. Make sure that the replace value is set to false. This is what that would look like:<br>
> {<br>
&nbsp;&nbsp;"replace": false,<br>
&nbsp;&nbsp;"values": [<br>
&nbsp;&nbsp;&nbsp;&nbsp;"#minecraft:example_tag",<br>
&nbsp;&nbsp;&nbsp;&nbsp;"#forge:another_tag",<br>
&nbsp;&nbsp;&nbsp;&nbsp;"minecraft:example_block",<br>
&nbsp;&nbsp;&nbsp;&nbsp;"mod_id:another_block"<br>
&nbsp;&nbsp;]<br>
}<br>
### How to change the tag's values
This is just like the second way to add blocks to the tag, however the replace value would need to be true. This will delete any instances of the tag lower in datapack priority than yours. For quick reference, here is the original tag code:<br>
> {<br>
&nbsp;&nbsp;"replace": false,<br>
&nbsp;&nbsp;"values": [<br>
&nbsp;&nbsp;&nbsp;&nbsp;"#forge:ores",<br>
&nbsp;&nbsp;&nbsp;&nbsp;"#forge:chests",<br>
&nbsp;&nbsp;&nbsp;&nbsp;"#forge:storage_blocks",<br>
&nbsp;&nbsp;&nbsp;&nbsp;"minecraft:spawner",<br>
&nbsp;&nbsp;&nbsp;&nbsp;"minecraft:gilded_blackstone"<br>
&nbsp;&nbsp;]<br>
}<br>