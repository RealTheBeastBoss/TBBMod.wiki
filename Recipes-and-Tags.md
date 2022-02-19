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
This tag is used by the BeastBoss Wand to determine what blocks are considered valuable.<br>
