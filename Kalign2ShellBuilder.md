
<pre class="brush: java">package edu.ufl.flmnh;

import edu.ufl.flmnh.WorkflowBuilder.AbstractActor;

class Kalign2ShellBuilder extends ShellBuilder {

	public String doBuild(AbstractActor aa) {
		makeRoot();
		return builder.toString();
	}

}
</pre>
