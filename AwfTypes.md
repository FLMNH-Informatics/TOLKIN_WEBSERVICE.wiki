
<?xml version="1.0" encoding="UTF-8"?>
<xsd:schema 
	xmlns:xsd="http://www.w3.org/2001/XMLSchema" 
	xmlns="http://tolkin.org/awf/types" 
	attributeFormDefault="unqualified" 
	elementFormDefault="qualified" 
	targetNamespace="http://tolkin.org/awf/types">
    <xsd:complexType name="ArrayOfLong">
        <xsd:sequence>
            <xsd:element maxOccurs="unbounded" minOccurs="0" name="item" type="xsd:long"/>
        </xsd:sequence>
    </xsd:complexType>
    <xsd:simpleType name="WorkflowStatus">
        <xsd:restriction base="xsd:string">
            <xsd:enumeration value="not-started"/>
            <xsd:enumeration value="failed-to-start"/>
            <xsd:enumeration value="running"/>
            <xsd:enumeration value="stopped"/>
            <xsd:enumeration value="finished"/>
            <xsd:enumeration value="failed"/>
        </xsd:restriction>
    </xsd:simpleType>
    <xsd:simpleType name="ActorStatus">
        <xsd:restriction base="xsd:string">
            <xsd:enumeration value="not-started"/>
            <xsd:enumeration value="pending"/>
            <xsd:enumeration value="running"/>
            <xsd:enumeration value="finished"/>
            <xsd:enumeration value="failed"/>
        </xsd:restriction>
    </xsd:simpleType>
</xsd:schema>


