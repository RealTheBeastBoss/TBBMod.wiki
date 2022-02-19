# Enchantments
### Auto MLG
This is an enchantment that can only go on your boots. It has 6 levels and is an uncommon enchantment.<br> 
It is mutually exclusive with BeastBoss Kick and Frost Walker. Its effects are useless in the Nether.<br>
When you take fall damage with this enchantment equipped, your boots have a chance to automatically MLG Bucket for you. These chances are:
* Level 1: 5% Chance (1 in 20)
* Level 2: 10% Chance (1 in 10)
* Level 3: 14.29% Chance (1 in 7)
* Level 4: 25% Chance (1 in 4)
* Level 5: 50% Chance (1 in 2)
* Level 6: 75% Chance (1 in 1.25)
* Level 7: 80% Chance (1 in 1.2) This won't come up in vanilla but there are Ancient Tomes in the Quark mod so this is necessary.
### BeastBoss Kick
This is an enchantment that can only go on your boots. It has 4 Levels and is an uncommon enchantment.<br>
It is mutually exclusive with MLG Bucket. When you get attacked with this enchantment equipped, you have a chance to kick them 15 blocks into the air.
* Level 1: 2.5% Chance ()
* Level 2: 3.33% Chance ()
* Level 3: 5% Chance (1 in 20)
* Level 4: 10% Chance (1 in 10)
* Level 5: 20% Chance (1 in 5) Quark only.
### Reaper
This is an enchantment that can only go on a hoe. It has 3 levels and is a rare enchantment.<br>
It does not have any mutual exclusivity. If you attack with this equipped, you have a chance of dealing the wither effect to what you attack:<br>
> switch (pLevel) { // Enchantment Level <br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;case 1:<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;chance = 0.8f; // 20% chance (1 in 5)<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;duration = 8 * 20; // 8 seconds<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;case 2:<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;chance = 0.75f; // 25% chance (1 in 4)<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;duration = 12 * 20; // 12 seconds<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;case 3:<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;chance = 0.6667f; // 33.33% chance (1 in 3)<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;duration = 20 * 20; // 20 seconds<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;default: // This is in case Quark increases the enchant level<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;chance = 0.5f; // 50% chance (1 in 2)<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;duration = 25 * 20; // 25 seconds<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;<br>
 }