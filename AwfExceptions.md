
<?xml version="1.0" encoding="UTF-8"?>
<xsd:schema xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="http://www.w3.org/2001/XMLSchema" xmlns:faults="http://tolkin.org/awf/faults" attributeFormDefault="unqualified" elementFormDefault="qualified" targetNamespace="http://tolkin.org/awf/faults">
    <xsd:element name="AuthorizationFault" type="faults:AuthorizationFault"/>
    <xsd:element name="InternalServerFault" type="faults:InternalServerFault"/>
    <xsd:element name="InvalidArgumentFault" type="faults:InvalidArgumentFault"/>
    <xsd:element name="ParseFault" type="faults:ParseFault"/>
    <xsd:element name="WorkflowValidationFault" type="faults:WorkflowValidationFault"/>
    <xsd:element name="DataSizeLimitFault" type="faults:DataSizeLimitFault"/>
    <xsd:element name="ItemNotFoundFault" type="faults:ItemNotFoundFault"/>
    <xsd:element name="InvalidStatusFault" type="faults:InvalidStatusFault"/>
    <xsd:complexType name="Argument">
        <xsd:sequence>
            <xsd:element name="name" type="string"/>
            <xsd:element name="value" type="string"/>
        </xsd:sequence>
    </xsd:complexType>
    <xsd:complexType name="ArrayOfArgument">
        <xsd:sequence>
            <xsd:element maxOccurs="unbounded" minOccurs="0" name="argument" type="faults:Argument"/>
        </xsd:sequence>
    </xsd:complexType>
    <xsd:complexType name="AuthorizationFault">
        <xsd:complexContent>
            <xsd:extension base="faults:TolkinFault">
                <xsd:sequence>
                    <xsd:element name="token" type="string"/>
                </xsd:sequence>
            </xsd:extension>
        </xsd:complexContent>
    </xsd:complexType>
    <xsd:complexType name="InternalServerFault">
        <xsd:complexContent>
            <xsd:extension base="faults:TolkinFault">
                <xsd:sequence/>
            </xsd:extension>
        </xsd:complexContent>
    </xsd:complexType>
    <xsd:complexType name="InvalidArgumentFault">
        <xsd:complexContent>
            <xsd:extension base="faults:TolkinFault">
                <xsd:sequence>
                    <xsd:element name="arguments" type="faults:ArrayOfArgument"/>
                </xsd:sequence>
            </xsd:extension>
        </xsd:complexContent>
    </xsd:complexType>
    <xsd:complexType name="ParseFault">
        <xsd:complexContent>
            <xsd:extension base="faults:TolkinFault">
                <xsd:sequence/>
            </xsd:extension>
        </xsd:complexContent>
    </xsd:complexType>
    <xsd:complexType name="WorkflowValidationFault">
        <xsd:complexContent>
            <xsd:extension base="faults:TolkinFault">
                <xsd:sequence/>
            </xsd:extension>
        </xsd:complexContent>
    </xsd:complexType>
    <xsd:complexType name="DataSizeLimitFault">
        <xsd:complexContent>
            <xsd:extension base="faults:TolkinFault">
                <xsd:sequence>
                    <xsd:element name="sizeLimit" type="int"/>
                </xsd:sequence>
            </xsd:extension>
        </xsd:complexContent>
    </xsd:complexType>
    <xsd:complexType name="ItemNotFoundFault">
        <xsd:complexContent>
            <xsd:extension base="faults:TolkinFault">
                <xsd:sequence>
                    <xsd:element name="arguments" type="faults:ArrayOfArgument"/>
                </xsd:sequence>
            </xsd:extension>
        </xsd:complexContent>
    </xsd:complexType>
    <xsd:complexType name="InvalidStatusFault">
        <xsd:complexContent>
            <xsd:extension base="faults:TolkinFault">
                <xsd:sequence>
                    <xsd:element name="status" type="string"/>
                </xsd:sequence>
            </xsd:extension>
        </xsd:complexContent>
    </xsd:complexType>
    <xsd:complexType name="TolkinFault">
        <xsd:sequence>
            <xsd:element name="errorCode" type="string"/>
            <xsd:element name="errorMessage" type="string"/>
            <xsd:element name="timestamp" type="dateTime"/>
        </xsd:sequence>
    </xsd:complexType>
</xsd:schema>

