
<pre class="brush: java"> 
/**
 * AuthorizationFault.java
 *
 * This file was auto-generated from WSDL
 * by the Apache Axis2 version: 1.4.1  Built on : Aug 13, 2008 (05:03:35 LKT)
 */

package org.tolkin.awf;

public class AuthorizationFault extends java.lang.Exception{

    private org.apache.axiom.om.OMElement faultMessage;

    public AuthorizationFault() {
        super("AuthorizationFault");
    }

    public AuthorizationFault(java.lang.String s) {
       super(s);
    }

    public AuthorizationFault(java.lang.String s, java.lang.Throwable ex) {
      super(s, ex);
    }

    public void setFaultMessage(org.apache.axiom.om.OMElement msg){
       faultMessage = msg;
    }

    public org.apache.axiom.om.OMElement getFaultMessage(){
       return faultMessage;
    }
}

</pre>
