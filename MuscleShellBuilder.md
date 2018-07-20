<div id="wikilogo">[![PmWiki](../../../../pub/skins/headerlogo.jpg)](../../index.php.html)</div>

<div id="wikihead">

<form action="../../index.php.html"><span class="headnav">[Recent Changes](RecentChanges.html) -</span> <input type="hidden" name="n" value="Main.MuscleShellBuilder"> <input type="hidden" name="action" value="search"> [Search](../Site/Search.html): <input type="text" name="q" value="" class="inputbox searchbox"> <input type="submit" class="inputbutton searchbutton" value="Go"></form>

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

*   [View](MuscleShellBuilder.html)
*   [Edit](MuscleShellBuilder%3Faction=edit.html)
*   [History](MuscleShellBuilder%3Faction=diff.html)
*   [Print](MuscleShellBuilder%3Faction=print.html)

</div>

<div id="wikititle">

<div class="pagegroup">[Main](../Main.1.html) /</div>

# MuscleShellBuilder

</div>

<div id="wikitext">

<pre class="brush: java">package edu.ufl.flmnh;

import edu.ufl.flmnh.WorkflowBuilder.AbstractActor;

final class MuscleShellBuilder extends ShellBuilder {

	/* Should be configurable in the future. */
	private static final String MUSCLE_BINARY = "/opt/muscle-3.7/bin/muscle";

	private static final String FASTA_INPUT_FILE_NAME = "seqs.fa";
	private static final int MAX_ITERATIONS_DEFAULT = 16;

	/* Package private constants. */
	static final String PROGRAM_NAME = "muscle";
	static final String ALIGN_OUTPUT_FILE_NAME = "muscleout";

	/*
	 * The following is based on Muscle 3.6 Manual, which can be downloaded 
	 * from http://www.drive5.com/muscle/muscle.pdf.
	 * 
	 * <program name="muscle">
	 *     <input name="fastaInput" optional="false">
	 *         <comment>Muscle only accepts FASTA format input</comment>
	 *         <accept-type name="fasta"/>
	 *     </input>
	 *     
	 *     <parameter name="maxIterations" optional="true" default="16" xsi:type="sp:IntegerParameter">
	 *         <comment>Maximum number of iterations</comment>
	 *     </parameter>
	 *     
	 *     <parameter name="findDiagonals" optional="true" default="false" xsi:type="sp:BooleanParameter">
	 *         <comment>Enable optimization by finding common words (6-mers in a compressed amino acid 
	 *         		alphabet) between the two sequences as seeds for diagonals</comment>
	 *     </parameter>
	 *     
	 *     <output name="alignOutput" type="fasta">
	 *     	   <alternative-type name="clw"/>
	 *     	   <alternative-type name="html"/>
	 *         <alternative-type name="phylip-sequential"/>
	 *         <alternative-type name="phylip-interleaved"/>
	 *         <alternative-type name="msf"/>
	 *     </output>
	 * </program>
	 * 
	 */
	public String doBuild(AbstractActor aa) {
		if(!aa.program.equals(PROGRAM_NAME)) return null;
		makeRoot();

		//-----Deal with inputs, note we don't need to deal with embedded values-----
		//-----because it has already been extracted.-----

		// This input is mandatory.
		String fastaInputType = aa.inputTypes.get("fastaInput");
		if(fastaInputType == null) {
			// We must get this input from another actor.
			// TODO: find and process input from other actors.

		} else if(fastaInputType.equals("fasta")) {
			// User provided an input file with correct file format. we 
			// know this file is in the directory one level up. Copy it
			// here and rename it to FASTA_INPUT_FILE_NAME.
			builder.append("cp ../");
			builder.append(aa.name);
			builder.append(".fastaInput ");
			builder.append(FASTA_INPUT_FILE_NAME);
			builder.append("; ");
		} else
			// Perhaps user provide an input file with wrong file format?
			return null;

		//-----Deal with parameters-----

		// This parameter is optional.
		int maxIterations = MAX_ITERATIONS_DEFAULT;
		boolean maxIterSet = (aa.parameterValues.
				get("maxIterations") == null);
		if(maxIterSet) {
			try {
				maxIterations = Integer.parseInt(aa.
						parameterValues.get("maxIterations"));
			} catch (NumberFormatException e) {
				maxIterations = MAX_ITERATIONS_DEFAULT;
			}	
		}

		//-----Deal with outputs-----

		String alignOutputType = aa.outputTypes.get("alignOutput");
		if(alignOutputType == null)
			alignOutputType = "fasta";

		// Now build the command.
		builder.append(MUSCLE_BINARY);
		builder.append(" -in ");
		builder.append(FASTA_INPUT_FILE_NAME);
		if(maxIterSet) {
			builder.append(" -maxiters ");
			builder.append(maxIterations);
		}
		if(alignOutputType.equals("fasta"))
			builder.append(" -out ");
		else if(alignOutputType.equals("html"))
			builder.append(" -htmlout ");
		else if(alignOutputType.equals("clw"))
			builder.append(" -clwout ");
		else if(alignOutputType.equals("phylip-interleaved"))
			builder.append(" -phyiout ");
		else if(alignOutputType.equals("phylip-sequential"))
			builder.append(" -physout ");
		else // Oops, we can't recognize this type.
			return null;

		builder.append(ALIGN_OUTPUT_FILE_NAME);
		builder.append(" >std.out 2>&1; ");
		builder.append("tar czf ");
		builder.append(aa.name);
		builder.append(".tar.gz ");
		builder.append(ALIGN_OUTPUT_FILE_NAME);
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

<div class="footnav">[Edit](MuscleShellBuilder%3Faction=edit.html) - [History](MuscleShellBuilder%3Faction=diff.html) - [Print](MuscleShellBuilder%3Faction=print.html) - [Recent Changes](RecentChanges.html) - [Search](../Site/Search.html)</div>

<div class="lastmod">Page last modified on April 27, 2010, at 04:05 PM</div>

</div>