
package edu.ufl.flmnh;

import edu.ufl.flmnh.WorkflowBuilder.AbstractActor;

class PaloverdeShellBuilder extends ShellBuilder {

	public String doBuild(AbstractActor aa) {
		makeRoot();
		return builder.toString();
	}

}

