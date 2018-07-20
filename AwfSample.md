
<pre class="brush: xml">&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;awd:workflow xmlns:awd="http://tolkin.org/awf/definition" name="test" owner="hzhu"&gt;
	&lt;awd:actor name="Muscle1" program="muscle"&gt;
		&lt;awd:input name="fastaInput" type="fasta"/&gt;
		&lt;awd:output name="alignOutput" type="phylip-interleaved"/&gt;
	&lt;/awd:actor&gt;
	&lt;awd:actor name="RAxML1" program="RAxML"&gt;
		&lt;awd:parameter name="likelihoodEpsilon" value="0.00001"/&gt;
		&lt;awd:parameter name="nucleotideSubstitutionModel" value="GTRCAT"/&gt;
	&lt;/awd:actor&gt;
	&lt;awd:relation name="relation1"/&gt;
	&lt;awd:link actor="Muscle1" port="alignOutput" type="out" relation="relation1"/&gt;
	&lt;awd:link actor="RAxML1" port="sequenceFileInput" type="in" relation="relation1"/&gt;
&lt;/awd:workflow&gt;
</pre>
