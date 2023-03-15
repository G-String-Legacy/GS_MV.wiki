[Return](steps)

<TABLE>
	<TR>
		<TD width = "60%">
			<img src = "img/AnaBird.png" style="width:700px;height:1100px;">
		</TD>
		<TD width = "40%">
			This Bird's eye view is important for IT professionals, in order to
			understand the code of <a href="https://github.com/Papa-26/GS_LV/blob/papaMaster/src/main/java/org/gsusers/gsmv/steps/AnaGroups.java">Anagroups.java</a>.<BR/><BR/>
			The first part of the <a href="https://github.com/Papa-26/GS_LV/blob/7a10801e1329bee926e5b948207c40aa5a22eef4/src/main/java/org/gsusers/gsmv/steps/AnaGroups.java#L243">step-by-Step workflow</a> is straightforward.
			It eventually leads to GS creating two files, a control file '~control.txt',
			and a data file '~data.txt', both of which are placed into the working directory,
			where urGENOVA is activated to produce an output file '~control.txt.lis'.<BR/><BR/>
			The control file can be saved as 'script', which then can be re-used as alternative to manual entry of parameters.<br><br>
			GS picks up the urGENOVA output file, copies the content to its own collective
			output, and interprets it. Specifically, it extracts the configurations and values of the
			individual variance components, and uses them to calculate &sigma;<sup>2</sup>(&tau;),
			&sigma;<sup>2</sup>(&delta;), and &sigma;<sup>2</sup>(&Delta;).</BR></BR>
			From these it calculates &Phi;, and E&rho;<sup>2</sup>, the generalizability coefficients.
</TABLE>
