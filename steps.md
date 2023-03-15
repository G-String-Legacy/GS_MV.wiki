[Return](https://github.com/Papa-26/GS_LV/wiki/Block-Diagram)

[Block Diagram](https://github.com/Papa-26/GS_LV/wiki/img/block.png)  

The package 'steps' (_GS_LV/src/main/java/org/gsusers/gsmv/steps_) contains the three major work horses of GS_L: 
['AnaGroups.java'](https://github.com/Papa-26/GS_LV/blob/papaMaster/src/main/java/org/gsusers/gsmv/steps/AnaGroups.java), 
['SynthGroups.java'](https://github.com/Papa-26/GS_LV/blob/papaMaster/src/main/java/org/gsusers/gsmv/steps/SynthGroups.java), and ['gSetup.java'](https://github.com/Papa-26/GS_LV/blob/papaMaster/src/main/java/org/gsusers/gsmv/steps/GSetup.java).

['AnaGroups'](AnaGroups) and ['SynthGroups'](SynthGroups) share a similar overall structure. They are based on one big 'switch case: iStep' ladder (<a href="https://github.com/Papa-26/GS_LV/blob/7a10801e1329bee926e5b948207c40aa5a22eef4/src/main/java/org/gsusers/gsmv/steps/AnaGroups.java#L243">code</a>). The first serves data analysis, the second generates synthetic data files. Both use the same graphical input strategy for collecting the design information.

On the other hand, 'gSetup' is a little runt, mainly used for the init setup.
