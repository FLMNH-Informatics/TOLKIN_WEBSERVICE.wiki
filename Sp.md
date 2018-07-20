
<pre class="brush: xml">&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;sp:service-provider
	xmlns="http://tolkin.org/service-provider"
	xmlns:sp="http://tolkin.org/service-provider"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"&gt;
    &lt;sp:types&gt;
        &lt;sp:type name="fasta"/&gt;
        &lt;sp:type name="genbank"/&gt;
        &lt;sp:type name="phylip"/&gt;
        &lt;sp:type name="html"/&gt;
    &lt;/sp:types&gt;
    &lt;sp:type-translation from="fasta" to="phylip"/&gt;
    &lt;sp:program name="muscle" group="multi-alignment"&gt;
         &lt;sp:input name="sequenceInput" type="fasta" optional="false"&gt;
            &lt;sp:comment&gt;sequence file to be aligned&lt;/sp:comment&gt; 
            &lt;sp:alternative-type name="genbank"/&gt;
         &lt;/sp:input&gt;
        &lt;sp:parameter name="fastMode" optional="true" default="false" xsi:type="BooleanParameter"/&gt;
        &lt;sp:output name="alignResult" type="fasta"&gt;
            &lt;sp:comment&gt;aligned sequence&lt;/sp:comment&gt;
            &lt;sp:alternative-type name="html"/&gt;
            &lt;sp:alternative-type name="phylip"/&gt;
        &lt;/sp:output&gt;
    &lt;/sp:program&gt;
&lt;/sp:service-provider&gt;

</pre>
