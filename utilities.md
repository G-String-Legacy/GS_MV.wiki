[Return](Block-Diagram)

[Block Diagram](img/block.png)

Package utilities (_GS_LV/src/main/java/org/gsusers/gsmv/utilities_) contains a collection of ten smaller objects that provide specific functions to various other parts of G_String.

**['About.java'](https://github.com/Papa-26/GS_LV/blob/papaMaster/src/main/java/org/gsusers/gsmv/utilities/About.java)** is a short function to display  'AboutXX.txt' files.

**['CompConstrct.java'](https://github.com/Papa-26/GS_LV/blob/papaMaster/src/main/java/org/gsusers/gsmv/utilities/CombConstrct.java)** constructs the various facet combinations for each of the configurations that has a separate variance component. It is used in <a href="https://github.com/Papa-26/GS_LV/blob/7a10801e1329bee926e5b948207c40aa5a22eef4/src/main/java/org/gsusers/gsmv/steps/SynthGroups.java#L1047">'SynthGroups.java'</a>.

**['constructSimulation,java'](https://github.com/Papa-26/GS_LV/blob/papaMaster/src/main/java/org/gsusers/gsmv/utilities/ConstructSimulation.java)** assembles the synthetic data file from the random configuration components. It is used in <a href = "https://github.com/Papa-26/GS_LV/blob/7a10801e1329bee926e5b948207c40aa5a22eef4/src/main/java/org/gsusers/gsmv/steps/SynthGroups.java#L330">'SynthGroups.java']</a>.

**['FacetModView.java'](https://github.com/Papa-26/GS_LV/blob/papaMaster/src/main/java/org/gsusers/gsmv/utilities/FacetModView.java)** provides the JavaFX snippet allowing to change the facet levels for D-Studies in  <a href="https://github.com/Papa-26/GS_LV/blob/7a10801e1329bee926e5b948207c40aa5a22eef4/src/main/java/org/gsusers/gsmv/steps/AnaGroups.java#L1396">'AnaGroups.java'</a>.

**['Factor.java'](https://github.com/Papa-26/GS_LV/blob/papaMaster/src/main/java/org/gsusers/gsmv/utilities/Factor.java)** is used for synthesis. It calculates the total number of possible states, each factor making up a configuration, can assume for all possible indices of its constituent facets. It is used in <a href="https://github.com/Papa-26/GS_LV/blob/7a10801e1329bee926e5b948207c40aa5a22eef4/src/main/java/org/gsusers/gsmv/model/SampleSizeTree.java#L1080">'SampleSizeTree.java'</a>.

**['Filer.java'](https://github.com/Papa-26/GS_LV/blob/papaMaster/src/main/java/org/gsusers/gsmv/utilities/Filer.java)** is an I/O utility, wherever G_String performs file input or output.

**['Lehmer.java'](https://github.com/Papa-26/GS_LV/blob/papaMaster/src/main/java/org/gsusers/gsmv/utilities/Lehmer.java)** is a small routine that signs synthetic data sets, so they can be distinguished from genuine experimental data. It is used in <a href="https://github.com/Papa-26/GS_LV/blob/7a10801e1329bee926e5b948207c40aa5a22eef4/src/main/java/org/gsusers/gsmv/steps/SynthGroups.java#L1347">'SynthGroups.java'</a>.

**['Normal.java'](https://github.com/Papa-26/GS_LV/blob/papaMaster/src/main/java/org/gsusers/gsmv/utilities/Normal.java)** is a small routine that generates an array of Double numbers, distributed normally with a given mean and standard deviation. Such arrays are needed to generate a synthetic data set in <a href = "https://github.com/Papa-26/GS_LV/blob/7a10801e1329bee926e5b948207c40aa5a22eef4/src/main/java/org/gsusers/gsmv/steps/SynthGroups.java#L1409">SynthGroups</a>.

**['SampleSizeView.java'](https://github.com/Papa-26/GS_LV/blob/papaMaster/src/main/java/org/gsusers/gsmv/utilities/SampleSizeView.java)** is a specialized text field for entering sample size values in <a href = "https://github.com/Papa-26/GS_LV/blob/7a10801e1329bee926e5b948207c40aa5a22eef4/src/main/java/org/gsusers/gsmv/model/SampleSizeTree.java#L498">SampleSizeTree</a>.

**['TextStack.java'](https://github.com/Papa-26/GS_LV/blob/papaMaster/src/main/java/org/gsusers/gsmv/utilities/TextStack.java)** a simple markup text rendering engine for help screens.

**['VarianceComponent.java'](https://github.com/Papa-26/GS_LV/blob/papaMaster/src/main/java/org/gsusers/gsmv/utilities/VarianceComponent.java)** uses Brennan's rules when calculating , &sigma;<sup>2</sup>(&tau;), &sigma;<sup>2</sup>(&delta;), and &sigma;<sup>2</sup>(&Delta;) .


