
<pre class="brush: xml">&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;xsd:schema 
	xmlns:xsd="http://www.w3.org/2001/XMLSchema" 
	xmlns="http://tolkin.org/awf/types" 
	attributeFormDefault="unqualified" 
	elementFormDefault="qualified" 
	targetNamespace="http://tolkin.org/awf/types"&gt;
    &lt;xsd:complexType name="ArrayOfLong"&gt;
        &lt;xsd:sequence&gt;
            &lt;xsd:element maxOccurs="unbounded" minOccurs="0" name="item" type="xsd:long"/&gt;
        &lt;/xsd:sequence&gt;
    &lt;/xsd:complexType&gt;
    &lt;xsd:simpleType name="WorkflowStatus"&gt;
        &lt;xsd:restriction base="xsd:string"&gt;
            &lt;xsd:enumeration value="not-started"/&gt;
            &lt;xsd:enumeration value="failed-to-start"/&gt;
            &lt;xsd:enumeration value="running"/&gt;
            &lt;xsd:enumeration value="stopped"/&gt;
            &lt;xsd:enumeration value="finished"/&gt;
            &lt;xsd:enumeration value="failed"/&gt;
        &lt;/xsd:restriction&gt;
    &lt;/xsd:simpleType&gt;
    &lt;xsd:simpleType name="ActorStatus"&gt;
        &lt;xsd:restriction base="xsd:string"&gt;
            &lt;xsd:enumeration value="not-started"/&gt;
            &lt;xsd:enumeration value="pending"/&gt;
            &lt;xsd:enumeration value="running"/&gt;
            &lt;xsd:enumeration value="finished"/&gt;
            &lt;xsd:enumeration value="failed"/&gt;
        &lt;/xsd:restriction&gt;
    &lt;/xsd:simpleType&gt;
&lt;/xsd:schema&gt;

</pre>
