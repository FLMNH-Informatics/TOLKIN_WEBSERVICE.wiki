<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.RaxmlShellBuilder"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

</div>

<table id="wikimid" width="100%" cellspacing="0" cellpadding="0">

<tbody>

<tr>

<td id="wikileft" valign="top">

*   [HomePage](../Main.1.html)
*   [WikiSandbox](WikiSandbox.html)

[PmWiki](../PmWiki.1.html)

*   [Initial Setup Tasks](../PmWiki/InitialSetupTasks.html)
*   [Basic Editing](../PmWiki/BasicEditing.html)
*   [Documentation Index](../PmWiki/DocumentationIndex.html)
*   [PmWiki FAQ](../PmWiki/FAQ.html)
*   [PmWikiPhilosophy](../PmWiki/PmWikiPhilosophy.html)
*   [Release Notes](../PmWiki/ReleaseNotes.html)
*   [ChangeLog](../PmWiki/ChangeLog.html)

Administration

*   [Access Instructions](../Help/Access.html)
*   [Account Management](../SiteAdmin/AuthUser%3Faction=edit.html)
*   [Adding images](../Help/AddImage.html)
*   [Optional Changes](../Help/Changes.html)

<span style="font-size:83%">[edit SideBar](../Site/SideBar%3Faction=edit.html)</span>

</td>

<td id="wikibody" valign="top">

<div id="wikicmds">

*   [View](RaxmlShellBuilder.html)
*   [Edit](RaxmlShellBuilder%3Faction=edit.html)
*   [History](RaxmlShellBuilder%3Faction=diff.html)
*   [Print](RaxmlShellBuilder%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# RaxmlShellBuilder

</div>

<div id="wikitext">

<pre class="brush: java">package edu.ufl.flmnh;

import org.jdom.Element;
import edu.ufl.flmnh.WorkflowBuilder.AbstractActor;

final class RaxmlShellBuilder extends ShellBuilder {

	/* Should be configurable in the future. */
	private static final String RAXML_BINARY = "/opt/RAxML-7.1.0/bin/raxmlHPC-PTHREADS";

	/* Maximum number of runs that can be specified. */
	private static int MAX_RUNS = 8;

	private static final String INPUT_SEQUENCE_FILE_NAME = "sf";

	/* Package private constants. */
	static final String PROGRAM_NAME = "RAxML";
	static final String OUTPUT_FILE_NAME = "raxml-outtree";

	/*
	 * The following is based on RAxML 7.0.4 Manual, which can be downloaded
	 * from http://icwww.epfl.ch/~stamatak/index-Dateien/countManual7.0.4.php.
	 * 
	 * <program name="RAxML">
	 *   <input name="sequenceFileInput" type="relaxed-phylip" optional="false">
	 *   	<comment>RAxML only accepts relaxed PHYLIP format</comment>
	 *   </input>
	 *   
	 *   <parameter name="nucleotideSubstitutionModel" 
	 *   			optional="false"
	 *   			default="GTRCAT"
	 *   			xsi:type="sp:StringParameter">
	 *   	<comment>The model of nucleotide substitution to be used</comment>
	 *   	<choice>GTRCAT</choice>
	 *   	<choice>GTRMIX</choice>
	 *   	<choice>GTRGAMMA</choice>
	 *   	<choice>GTRCAT_GAMMA</choice>
	 *   	<choice>GTRGAMMAI</choice>
	 *   	<choice>GTRMIXI</choice>
	 *   	<choice>GTRCAT_GAMMAI</choice>
	 *   </parameter>
	 *   
	 *   <parameter name="numberOfRuns" optional="false" default="1" xsi:type="sp:IntegerParameter">
	 *   	<comment>The number of alternative runs on distinct starting trees</comment>
	 *   </parameter>
	 *   
	 *   <output name="treeOutput" type="newick">
	 *   	
	 *   </output>
	 * </program>
	 * 
	 * Three executives can be chosen for RAxML, namely raxmlHPC, raxmlHPC-MPI,
	 * and raxmlHPC-Pthreads. We will choose among them a suitable one according
	 * to specified parameters and system configuration.
	 */

	public String doBuild(AbstractActor aa) 
		throws ShellBuildException {
		if(!aa.program.equals(PROGRAM_NAME)) 
			throw new ShellBuildException("Shell builder for program " 
					+ aa.program + " is required.");
		makeRoot();

		//-----Deal with inputs-----

		// This input is mandatory.
		String sequenceFileInputType = aa.inputTypes.get("sequenceFileInput");
		if(sequenceFileInputType == null) {
			// We must get this input from another actor.
			Element inputLink = aa.inputLinks.get("sequenceFileInput");
			String outputPortName = inputLink.getAttributeValue("port");
			String outputActorName = inputLink.getAttributeValue("actor");
			AbstractActor outputActor = aa.getActorByName(outputActorName);
			if(outputActor.program.equals(MuscleShellBuilder.PROGRAM_NAME)) { 
				// Our input comes from muscle.
				// Now check which port it comes from and its type.
				if(outputPortName.equals("alignOutput")) { // Alignment output.
					builder.append("cp ../");
					builder.append(outputActorName);
					builder.append("/");
					builder.append(MuscleShellBuilder.ALIGN_OUTPUT_FILE_NAME);
					builder.append(" .;");

					String type = outputActor.outputTypes.get("alignOutput");
					// Do necessary type translation.
					if(type.equals("phylip-interleaved")) {
						//TODO: call type translators.
					}

				} else
					// We can't accept outputs from other ports of muscle.
					throw new ShellBuildException("In " + PROGRAM_NAME + 
							", port sequenceFileInput cannot accept output from port " +
							outputPortName + " of " + outputActor.program + ".");
			} else if(outputActor.program.equals("phylip")) { 
				// Our input comes from phylip.
				//TODO: read input from phylip

			} else
				// We can't accept outputs from other programs.
				throw new ShellBuildException("In " + PROGRAM_NAME +
						", port sequenceFileInput cannot accept output from any port of " +
						outputActor.program + ".");
		} else if(sequenceFileInputType.equals("relaxed-phylip")) {
			// User provide an input file with correct file format. we 
			// know this file is in the directory one level up. copy it
			// here and rename it to INPUT_SEQUENCE_FILE_NAME.
			builder.append("cp ../");
			builder.append(aa.name);
			builder.append(".sequenceFile ");
			builder.append(INPUT_SEQUENCE_FILE_NAME);
			builder.append("; ");
		} else
			// Perhaps user provided an input file with wrong file format?
			throw new ShellBuildException("In " + PROGRAM_NAME +
					", port sequenceFileInput cannot accept output of format " +
					sequenceFileInputType + ".");

		//-----Deal with parameters-----

		// Only nucleotide is supported in this program and this parameter
		// is mandatory.
		String nSubModel = aa.parameterValues.
				get("nucleotideSubstitutionModel");
		if(nSubModel == null)
			throw new ShellBuildException("In " + PROGRAM_NAME + 
					", parameter nucleotideSubstitutionModel must be specified.");

		// This parameter is optional.
		int nRuns = MAX_RUNS;
		String nRunsPara = aa.parameterValues.get("numberOfRuns");
		if(nRunsPara != null) {
			try { nRuns = Integer.parseInt(nRunsPara); }
			catch (NumberFormatException e) { nRuns = MAX_RUNS; }
		}
		if(nRuns > MAX_RUNS) nRuns = MAX_RUNS;

		//-----Deal with outputs-----

		// Currently RAxML only produces one kind of output, so there is no
		// need to do this right now.

		// Now build the command.
		builder.append(RAXML_BINARY);
		builder.append(" -s ");
		builder.append(INPUT_SEQUENCE_FILE_NAME);
		builder.append(" -m " + nSubModel);
		if(nRunsPara != null)
			builder.append(" -N " + nRuns);
		builder.append(" -n ");
		builder.append(OUTPUT_FILE_NAME);
		builder.append(" -T 4 >std.out; ");
		builder.append("tar czf ");
		builder.append(aa.name);
		builder.append(".tar.gz *");
		builder.append(OUTPUT_FILE_NAME);
		builder.append(" std.out; ");

		//System.out.println(builder.toString());
		return builder.toString();
	}
}
</pre>

</div>

</td>

</tr>

</tbody>

</table>

<div id="wikifoot">

<div class="footnav">[Edit](RaxmlShellBuilder%3Faction=edit.html) - [History](RaxmlShellBuilder%3Faction=diff.html) - [Print](RaxmlShellBuilder%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:04 PM</div>

</div>