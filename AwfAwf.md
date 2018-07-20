
<pre class="brush: xml">&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;xsd:schema xmlns="http://www.w3.org/2001/XMLSchema"
		xmlns:xsd="http://www.w3.org/2001/XMLSchema"
		xmlns:awd="http://tolkin.org/awf/definition"
		targetNamespace="http://tolkin.org/awf/definition"
		elementFormDefault="qualified"
		attributeFormDefault="unqualified"&gt;
	&lt;xsd:annotation&gt;
		&lt;xsd:documentation&gt;
			Schema for instances of abstract workflows.
		&lt;/xsd:documentation&gt;
	&lt;/xsd:annotation&gt;

	&lt;xsd:element name="workflow"&gt;
		&lt;xsd:complexType&gt;
			&lt;xsd:sequence&gt;
				&lt;xsd:element name="actor" type="awd:ActorType" minOccurs="1" maxOccurs="unbounded"/&gt;
				&lt;xsd:element name="relation" type="awd:RelationType" minOccurs="0" maxOccurs="unbounded"/&gt;
				&lt;xsd:element name="link" type="awd:LinkType" minOccurs="0" maxOccurs="unbounded"/&gt;
			&lt;/xsd:sequence&gt;
			&lt;xsd:attribute name="name" type="xsd:string" use="required"/&gt;
			&lt;xsd:attribute name="owner" type="xsd:string" use="required"/&gt;
		&lt;/xsd:complexType&gt;

		&lt;!-- Actor name must be unique --&gt;
		&lt;xsd:unique name="actorNameUnique"&gt;
			&lt;xsd:selector xpath="awd:actor"/&gt;
			&lt;xsd:field xpath="@name"/&gt;
		&lt;/xsd:unique&gt;

		&lt;!-- Relation name must be unique --&gt;
		&lt;xsd:unique name="relationNameUnique"&gt;
			&lt;xsd:selector xpath="awd:relation"/&gt;
			&lt;xsd:field xpath="@name"/&gt;
		&lt;/xsd:unique&gt;

		&lt;xsd:key name="actorNameKey"&gt;
			&lt;xsd:selector xpath="awd:actor"/&gt;
			&lt;xsd:field xpath="@name"/&gt;
		&lt;/xsd:key&gt;

		&lt;xsd:key name="relationNameKey"&gt;
			&lt;xsd:selector xpath="awd:relation"/&gt;
			&lt;xsd:field xpath="@name"/&gt;
		&lt;/xsd:key&gt;

		&lt;!-- The actor attribute of link must come from
			 existing actors --&gt;
		&lt;xsd:keyref name="actorNameKeyRef" refer="awd:actorNameKey"&gt;
			&lt;xsd:selector xpath="awd:link"/&gt;
			&lt;xsd:field xpath="@actor"/&gt;
		&lt;/xsd:keyref&gt;

		&lt;!-- The relation attribute of link must come from
			 existing relations --&gt;
		&lt;xsd:keyref name="relationNameRef" refer="awd:relationNameKey"&gt;
			&lt;xsd:selector xpath="awd:link"/&gt;
			&lt;xsd:field xpath="@relation"/&gt;
		&lt;/xsd:keyref&gt;
	&lt;/xsd:element&gt;

	&lt;xsd:complexType name="ActorType"&gt;
		&lt;xsd:sequence&gt;
			&lt;xsd:element name="input" type="awd:InputType" 
				minOccurs="0" maxOccurs="unbounded"/&gt;
			&lt;xsd:element name="parameter" type="awd:ParameterType" 
				minOccurs="0" maxOccurs="unbounded"/&gt;
			&lt;xsd:element name="output" type="awd:OutputType"
				minOccurs="0" maxOccurs="unbounded"/&gt;	
		&lt;/xsd:sequence&gt;
		&lt;xsd:attribute name="name" type="xsd:string" use="required"/&gt;
		&lt;xsd:attribute name="program" type="xsd:string" use="required"/&gt;
	&lt;/xsd:complexType&gt;

	&lt;xsd:complexType name="RelationType"&gt;
		&lt;xsd:attribute name="name" type="xsd:string" use="required"/&gt;
	&lt;/xsd:complexType&gt;

	&lt;xsd:complexType name="LinkType"&gt;
		&lt;xsd:attribute name="actor" type="xsd:string" use="required"/&gt;
		&lt;xsd:attribute name="port" type="xsd:string" use="required"/&gt;
		&lt;xsd:attribute name="type" type="awd:InOrOut" use="required"/&gt;
		&lt;xsd:attribute name="relation" type="xsd:string" use="required"/&gt;
	&lt;/xsd:complexType&gt;

	&lt;xsd:simpleType name="InOrOut"&gt;
		&lt;xsd:restriction base="xsd:string"&gt;
			&lt;xsd:enumeration value="in"/&gt;
			&lt;xsd:enumeration value="out"/&gt;
		&lt;/xsd:restriction&gt;
	&lt;/xsd:simpleType&gt;

	&lt;xsd:complexType name="InputType"&gt;
		&lt;xsd:sequence&gt;
			&lt;xsd:element name="value" type="xsd:string" minOccurs="0" maxOccurs="1"/&gt;
		&lt;/xsd:sequence&gt;
		&lt;xsd:attribute name="name" type="xsd:string" use="required"/&gt;
		&lt;xsd:attribute name="type" type="xsd:string" use="optional"/&gt;
	&lt;/xsd:complexType&gt;

	&lt;xsd:complexType name="ParameterType"&gt;
		&lt;xsd:attribute name="name" type="xsd:string" use="required"/&gt;
		&lt;xsd:attribute name="value" use="required"/&gt;
	&lt;/xsd:complexType&gt;

	&lt;xsd:complexType name="OutputType"&gt;
		&lt;xsd:attribute name="name" type="xsd:string" use="required"/&gt;
		&lt;xsd:attribute name="type" type="xsd:string" use="optional"/&gt;
	&lt;/xsd:complexType&gt;
&lt;/xsd:schema&gt;
</pre>
