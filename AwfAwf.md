
<?xml version="1.0" encoding="UTF-8"?>
<xsd:schema xmlns="http://www.w3.org/2001/XMLSchema"
		xmlns:xsd="http://www.w3.org/2001/XMLSchema"
		xmlns:awd="http://tolkin.org/awf/definition"
		targetNamespace="http://tolkin.org/awf/definition"
		elementFormDefault="qualified"
		attributeFormDefault="unqualified">
	<xsd:annotation>
		<xsd:documentation>
			Schema for instances of abstract workflows.
		</xsd:documentation>
	</xsd:annotation>

	<xsd:element name="workflow">
		<xsd:complexType>
			<xsd:sequence>
				<xsd:element name="actor" type="awd:ActorType" minOccurs="1" maxOccurs="unbounded"/>
				<xsd:element name="relation" type="awd:RelationType" minOccurs="0" maxOccurs="unbounded"/>
				<xsd:element name="link" type="awd:LinkType" minOccurs="0" maxOccurs="unbounded"/>
			</xsd:sequence>
			<xsd:attribute name="name" type="xsd:string" use="required"/>
			<xsd:attribute name="owner" type="xsd:string" use="required"/>
		</xsd:complexType>

		<!-- Actor name must be unique -->
		<xsd:unique name="actorNameUnique">
			<xsd:selector xpath="awd:actor"/>
			<xsd:field xpath="@name"/>
		</xsd:unique>

		<!-- Relation name must be unique -->
		<xsd:unique name="relationNameUnique">
			<xsd:selector xpath="awd:relation"/>
			<xsd:field xpath="@name"/>
		</xsd:unique>

		<xsd:key name="actorNameKey">
			<xsd:selector xpath="awd:actor"/>
			<xsd:field xpath="@name"/>
		</xsd:key>

		<xsd:key name="relationNameKey">
			<xsd:selector xpath="awd:relation"/>
			<xsd:field xpath="@name"/>
		</xsd:key>

		<!-- The actor attribute of link must come from
			 existing actors -->
		<xsd:keyref name="actorNameKeyRef" refer="awd:actorNameKey">
			<xsd:selector xpath="awd:link"/>
			<xsd:field xpath="@actor"/>
		</xsd:keyref>

		<!-- The relation attribute of link must come from
			 existing relations -->
		<xsd:keyref name="relationNameRef" refer="awd:relationNameKey">
			<xsd:selector xpath="awd:link"/>
			<xsd:field xpath="@relation"/>
		</xsd:keyref>
	</xsd:element>

	<xsd:complexType name="ActorType">
		<xsd:sequence>
			<xsd:element name="input" type="awd:InputType" 
				minOccurs="0" maxOccurs="unbounded"/>
			<xsd:element name="parameter" type="awd:ParameterType" 
				minOccurs="0" maxOccurs="unbounded"/>
			<xsd:element name="output" type="awd:OutputType"
				minOccurs="0" maxOccurs="unbounded"/>	
		</xsd:sequence>
		<xsd:attribute name="name" type="xsd:string" use="required"/>
		<xsd:attribute name="program" type="xsd:string" use="required"/>
	</xsd:complexType>

	<xsd:complexType name="RelationType">
		<xsd:attribute name="name" type="xsd:string" use="required"/>
	</xsd:complexType>

	<xsd:complexType name="LinkType">
		<xsd:attribute name="actor" type="xsd:string" use="required"/>
		<xsd:attribute name="port" type="xsd:string" use="required"/>
		<xsd:attribute name="type" type="awd:InOrOut" use="required"/>
		<xsd:attribute name="relation" type="xsd:string" use="required"/>
	</xsd:complexType>

	<xsd:simpleType name="InOrOut">
		<xsd:restriction base="xsd:string">
			<xsd:enumeration value="in"/>
			<xsd:enumeration value="out"/>
		</xsd:restriction>
	</xsd:simpleType>

	<xsd:complexType name="InputType">
		<xsd:sequence>
			<xsd:element name="value" type="xsd:string" minOccurs="0" maxOccurs="1"/>
		</xsd:sequence>
		<xsd:attribute name="name" type="xsd:string" use="required"/>
		<xsd:attribute name="type" type="xsd:string" use="optional"/>
	</xsd:complexType>

	<xsd:complexType name="ParameterType">
		<xsd:attribute name="name" type="xsd:string" use="required"/>
		<xsd:attribute name="value" use="required"/>
	</xsd:complexType>

	<xsd:complexType name="OutputType">
		<xsd:attribute name="name" type="xsd:string" use="required"/>
		<xsd:attribute name="type" type="xsd:string" use="optional"/>
	</xsd:complexType>
</xsd:schema>

