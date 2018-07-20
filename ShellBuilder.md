
<pre class="brush: java">package edu.ufl.flmnh;

import edu.ufl.flmnh.WorkflowBuilder.AbstractActor;

abstract class ShellBuilder {

	public static String WORKING_DIR_ENVIRONMENT_VIRIABLE = 
		"$ROOT_WORKING_DIR";

	public ShellBuilder() {
		builder = new StringBuilder();
	}

	/* A StringBuilder where the shell command is being built. */
	protected StringBuilder builder;

	/* 
	 * Build the shell command for abstract actor aa.
	 */
	public abstract String doBuild(AbstractActor aa);

	/* 
	 * Determine how many CPUs are needed for running this actor. Should
	 * be overriden if a shell builder determines the number of cpus 
	 * according to the user supplied command and its parameters.
	 */
	public int getNumberOfCPUs() {
		return 1;
	}

	/* 
	 * Make the root directory for the actor and cd to it. This is the 
	 * first step for each actor.
	 */
	protected void makeRoot() {
		builder.append("mkdir -p " + WORKING_DIR_ENVIRONMENT_VIRIABLE + "; ");
		builder.append("cd " + WORKING_DIR_ENVIRONMENT_VIRIABLE + "; ");
	}
}
</pre>
