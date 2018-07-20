
<pre class="brush: xml">&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;xsd:schema xmlns="http://www.w3.org/2001/XMLSchema"
		xmlns:xsd="http://www.w3.org/2001/XMLSchema"
		xmlns:sp="http://tolkin.org/service-provider"
		targetNamespace="http://tolkin.org/service-provider"
		elementFormDefault="qualified"
		attributeFormDefault="unqualified"&gt;
	&lt;xsd:annotation&gt;
		&lt;xsd:documentation&gt;
			Schema for service provider description document.
		&lt;/xsd:documentation&gt;
	&lt;/xsd:annotation&gt;

	&lt;xsd:element name="service-provider"&gt;
		&lt;xsd:complexType&gt;
			&lt;xsd:sequence&gt;
				&lt;xsd:element name="types" type="sp:TypesType" minOccurs="1" maxOccurs="unbounded"/&gt;
				&lt;!-- Type translation functionality is optional --&gt;
				&lt;xsd:element name="type-translation" type="sp:TypeTranslationType" 
					minOccurs="0" maxOccurs="unbounded"/&gt;
				&lt;xsd:element ref="sp:program" minOccurs="1" maxOccurs="unbounded"/&gt;
			&lt;/xsd:sequence&gt;
		&lt;/xsd:complexType&gt;

		&lt;!-- Type name must be unique --&gt;
		&lt;xsd:unique name="typeNameUnique"&gt;
			&lt;xsd:selector xpath="sp:types/sp:type"/&gt;
			&lt;xsd:field xpath="@name"/&gt;
		&lt;/xsd:unique&gt;

		&lt;!-- Program name must be unique --&gt;
		&lt;xsd:unique name="programNameUnique"&gt;
			&lt;xsd:selector xpath="sp:program"/&gt;
			&lt;xsd:field xpath="@name"/&gt;
		&lt;/xsd:unique&gt;

		&lt;xsd:key name="typeNameKey"&gt;
			&lt;xsd:selector xpath="sp:types/sp:type"/&gt;
			&lt;xsd:field xpath="@name"/&gt;
		&lt;/xsd:key&gt;

		&lt;!-- The from and to attribute of type-translation 
		     must come from existing types --&gt;
		&lt;xsd:keyref name="fromKeyRef" refer="sp:typeNameKey"&gt;
			&lt;xsd:selector xpath="sp:type-translation"/&gt;
			&lt;xsd:field xpath="@from"/&gt;
		&lt;/xsd:keyref&gt;

		&lt;xsd:keyref name="toKeyRef" refer="sp:typeNameKey"&gt;
			&lt;xsd:selector xpath="sp:type-translation"/&gt;
			&lt;xsd:field xpath="@to"/&gt;
		&lt;/xsd:keyref&gt;

		&lt;xsd:keyref name="acceptTypeRef" refer="sp:typeNameKey"&gt;
			&lt;xsd:selector xpath="sp:program/sp:input/sp:accept-type"/&gt;
			&lt;xsd:field xpath="@name"/&gt;
		&lt;/xsd:keyref&gt;

		&lt;xsd:keyref name="alternativeTypeRef" refer="sp:typeNameKey"&gt;
			&lt;xsd:selector xpath="sp:program/sp:output/sp:alternative-type"/&gt;
			&lt;xsd:field xpath="@name"/&gt;
		&lt;/xsd:keyref&gt;
	&lt;/xsd:element&gt;

	&lt;xsd:complexType name="TypeType"&gt;
		&lt;xsd:simpleContent&gt;
			&lt;xsd:extension base="xsd:string"&gt;
				&lt;xsd:attribute name="name" type="xsd:string" use="required"/&gt;
			&lt;/xsd:extension&gt;	
		&lt;/xsd:simpleContent&gt;
	&lt;/xsd:complexType&gt;

	&lt;xsd:complexType name="TypesType"&gt;
		&lt;xsd:sequence&gt;
			&lt;xsd:element name="type" type="sp:TypeType" minOccurs="1" maxOccurs="unbounded"/&gt;
		&lt;/xsd:sequence&gt;
	&lt;/xsd:complexType&gt;

	&lt;!-- An empty type with two attributes from and to --&gt;
	&lt;xsd:complexType name="TypeTranslationType"&gt;
		&lt;xsd:attribute name="from" type="xsd:string" use="required"/&gt;
		&lt;xsd:attribute name="to" type="xsd:string" use="required"/&gt;
	&lt;/xsd:complexType&gt;

	&lt;xsd:element name="program" type="sp:ProgramType"&gt;
		&lt;!-- Input name must be unique  --&gt;
		&lt;xsd:unique name="inputNameUnique"&gt;
			&lt;xsd:selector xpath="sp:program/sp:input"/&gt;
			&lt;xsd:field xpath="@name"/&gt;
		&lt;/xsd:unique&gt;

		&lt;!-- Parameter name must be unique --&gt;
		&lt;xsd:unique name="parameterNameUnique"&gt;
			&lt;xsd:selector xpath="sp:program/sp:parameter"/&gt;
			&lt;xsd:field xpath="@name"/&gt;
		&lt;/xsd:unique&gt;

		&lt;!-- Output name must be unique --&gt;
		&lt;xsd:unique name="outputNameUnique"&gt;
			&lt;xsd:selector xpath="sp:program/sp:output"/&gt;
			&lt;xsd:field xpath="@name"/&gt;
		&lt;/xsd:unique&gt;
	&lt;/xsd:element&gt;

	&lt;xsd:complexType name="ProgramType"&gt;
		&lt;xsd:sequence&gt;
			&lt;xsd:element name="comment" type="xsd:string" minOccurs="0" maxOccurs="1"/&gt;
			&lt;xsd:element name="input" type="sp:InputType" minOccurs="0" maxOccurs="unbounded"/&gt;
			&lt;xsd:element name="parameter" type="sp:ParameterType" minOccurs="0" maxOccurs="unbounded"/&gt;
			&lt;!-- A program must produce at least one output --&gt;
			&lt;xsd:element name="output" type="sp:OutputType" minOccurs="1" maxOccurs="unbounded"/&gt;
		&lt;/xsd:sequence&gt;
		&lt;xsd:attribute name="name" type="xsd:string" use="required"/&gt;
		&lt;xsd:attribute name="group" type="xsd:string" use="required"/&gt;
	&lt;/xsd:complexType&gt;

	&lt;xsd:complexType name="InputType"&gt;
		&lt;xsd:sequence&gt;
			&lt;xsd:element name="comment" type="xsd:string" minOccurs="0" maxOccurs="1"/&gt;
			&lt;xsd:element name="alternative-type" type="sp:AlternativeTypeType" 
				minOccurs="0" maxOccurs="unbounded"/&gt;
		&lt;/xsd:sequence&gt;
		&lt;xsd:attribute name="name" type="xsd:string" use="required"/&gt;
		&lt;xsd:attribute name="type" type="xsd:string" use="required"/&gt;
		&lt;xsd:attribute name="optional" type="xsd:boolean" default="true"/&gt;
	&lt;/xsd:complexType&gt;

	&lt;xsd:complexType name="ParameterType" abstract="true"&gt;
		&lt;xsd:sequence&gt;
			&lt;xsd:element name="comment" type="xsd:string" minOccurs="0" maxOccurs="1"/&gt;
		&lt;/xsd:sequence&gt;
		&lt;xsd:attribute name="name" type="xsd:string" use="required"/&gt;
		&lt;xsd:attribute name="optional" type="xsd:boolean" default="true"/&gt;
	&lt;/xsd:complexType&gt;

	&lt;xsd:complexType name="IntegerParameter"&gt;
		&lt;xsd:complexContent&gt;
			&lt;xsd:extension base="sp:ParameterType"&gt;
				&lt;xsd:attribute name="default" type="xsd:integer" use="optional"/&gt;
			&lt;/xsd:extension&gt;
		&lt;/xsd:complexContent&gt;
	&lt;/xsd:complexType&gt;

	&lt;xsd:complexType name="DoubleParameter"&gt;
		&lt;xsd:complexContent&gt;
			&lt;xsd:extension base="sp:ParameterType"&gt;
				&lt;xsd:attribute name="default" type="xsd:double" use="optional"/&gt;
			&lt;/xsd:extension&gt;
		&lt;/xsd:complexContent&gt;
	&lt;/xsd:complexType&gt;

	&lt;xsd:complexType name="BooleanParameter"&gt;
		&lt;xsd:complexContent&gt;
			&lt;xsd:extension base="sp:ParameterType"&gt;
				&lt;xsd:attribute name="default" type="xsd:boolean" use="optional"/&gt;
			&lt;/xsd:extension&gt;
		&lt;/xsd:complexContent&gt;
	&lt;/xsd:complexType&gt;

	&lt;xsd:complexType name="StringParameter"&gt;
		&lt;xsd:complexContent&gt;
			&lt;xsd:extension base="sp:ParameterType"&gt;
				&lt;xsd:sequence&gt;
					&lt;xsd:element name="choice" type="xsd:string" minOccurs="0" maxOccurs="unbounded"/&gt;
				&lt;/xsd:sequence&gt;
				&lt;xsd:attribute name="default" type="xsd:string" use="optional"/&gt;
			&lt;/xsd:extension&gt;
		&lt;/xsd:complexContent&gt;
	&lt;/xsd:complexType&gt;

	&lt;xsd:complexType name="OutputType"&gt;
		&lt;xsd:sequence&gt;
			&lt;xsd:element name="comment" type="xsd:string" minOccurs="0" maxOccurs="1"/&gt;
			&lt;xsd:element name="alternative-type" type="sp:AlternativeTypeType" 
				minOccurs="0" maxOccurs="unbounded"/&gt;
		&lt;/xsd:sequence&gt;
		&lt;xsd:attribute name="name" type="xsd:string" use="required"/&gt;
		&lt;xsd:attribute name="type" type="xsd:string" use="required"/&gt;
	&lt;/xsd:complexType&gt;

	&lt;xsd:complexType name="AlternativeTypeType"&gt;
		&lt;xsd:attribute name="name" type="xsd:string" use="required"/&gt;
	&lt;/xsd:complexType&gt;
&lt;/xsd:schema&gt;
</pre>
