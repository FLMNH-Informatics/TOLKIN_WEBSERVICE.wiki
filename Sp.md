
<?xml version="1.0" encoding="UTF-8"?>
<sp:service-provider
	xmlns="http://tolkin.org/service-provider"
	xmlns:sp="http://tolkin.org/service-provider"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <sp:types>
        <sp:type name="fasta"/>
        <sp:type name="genbank"/>
        <sp:type name="phylip"/>
        <sp:type name="html"/>
    </sp:types>
    <sp:type-translation from="fasta" to="phylip"/>
    <sp:program name="muscle" group="multi-alignment">
         <sp:input name="sequenceInput" type="fasta" optional="false">
            <sp:comment>sequence file to be aligned</sp:comment> 
            <sp:alternative-type name="genbank"/>
         </sp:input>
        <sp:parameter name="fastMode" optional="true" default="false" xsi:type="BooleanParameter"/>
        <sp:output name="alignResult" type="fasta">
            <sp:comment>aligned sequence</sp:comment>
            <sp:alternative-type name="html"/>
            <sp:alternative-type name="phylip"/>
        </sp:output>
    </sp:program>
</sp:service-provider>


