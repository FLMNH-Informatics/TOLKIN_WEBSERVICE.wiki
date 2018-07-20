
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
	 * &lt;program name="RAxML"&gt;
	 *   &lt;input name="sequenceFileInput" type="relaxed-phylip" optional="false"&gt;
	 *   	&lt;comment&gt;RAxML only accepts relaxed PHYLIP format&lt;/comment&gt;
	 *   &lt;/input&gt;
	 *   
	 *   &lt;parameter name="nucleotideSubstitutionModel" 
	 *   			optional="false"
	 *   			default="GTRCAT"
	 *   			xsi:type="sp:StringParameter"&gt;
	 *   	&lt;comment&gt;The model of nucleotide substitution to be used&lt;/comment&gt;
	 *   	&lt;choice&gt;GTRCAT&lt;/choice&gt;
	 *   	&lt;choice&gt;GTRMIX&lt;/choice&gt;
	 *   	&lt;choice&gt;GTRGAMMA&lt;/choice&gt;
	 *   	&lt;choice&gt;GTRCAT_GAMMA&lt;/choice&gt;
	 *   	&lt;choice&gt;GTRGAMMAI&lt;/choice&gt;
	 *   	&lt;choice&gt;GTRMIXI&lt;/choice&gt;
	 *   	&lt;choice&gt;GTRCAT_GAMMAI&lt;/choice&gt;
	 *   &lt;/parameter&gt;
	 *   
	 *   &lt;parameter name="numberOfRuns" optional="false" default="1" xsi:type="sp:IntegerParameter"&gt;
	 *   	&lt;comment&gt;The number of alternative runs on distinct starting trees&lt;/comment&gt;
	 *   &lt;/parameter&gt;
	 *   
	 *   &lt;output name="treeOutput" type="newick"&gt;
	 *   	
	 *   &lt;/output&gt;
	 * &lt;/program&gt;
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
		if(nRuns &gt; MAX_RUNS) nRuns = MAX_RUNS;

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
		builder.append(" -T 4 &gt;std.out; ");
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
