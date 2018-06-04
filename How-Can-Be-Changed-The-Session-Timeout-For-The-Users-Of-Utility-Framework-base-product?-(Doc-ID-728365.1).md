
Applies to: 
 Oracle Enterprise Taxation and Policy Management - Version 2.1.5 and later
Oracle Utilities Customer Care and Billing - Version 2.1.0 and later
Oracle Utilities Business Intelligence - Version 2.2.0 and later
Oracle Utilities Framework - Version 2.1.0 to 4.2.0.0 [Release 2.1 to 4.2]
Oracle Utilities Mobile Workforce Management - Version 2.0.0.1 to 2.1.0.5 [Release 2.0 to 2.1]
Information in this document applies to any platform.

Goal

After several minutes, users of CC&B are timed-out and must log on again.

The client wants to either increase this timeout value or eliminate it. Where is the timeout value maintained and how do we change it?



Solution

Using a Timeout to Cancel a Session

OAS:
You can change the default for a specific application by setting the <session-timeout> subelement under the <session-config> element in web.xml. Specify the timeout in minutes, as an integer. For example, to reduce the session timeout to five minutes, add the following lines to the application web.xml file: 



<session-config> 
<session-timeout>5</session-timeout> 
</session-config>

 

According to the servlet specification, a negative value specifies the default behavior that a session never times out. For example: 



<session-config> 
<session-timeout>-1</session-timeout> 
</session-config>


A value of 0 results in an immediate timeout.

1)edit the $SPLEBASE/etc/conf/WEB-INF/web.xml
2)run genupdatewar
3)redeploy

 

 

WebLogic:

Timeout can be overridden by the session-timeout element (defined in minutes) in web.xml. The number of minutes after which sessions in this Web Application expire. The value set in this element overrides the value set in the TimeoutSecs parameter of the <session-descriptor> element in the WebLogic-specific deployment descriptor weblogic.xml, unless one of the special values listed here is entered. 



<session-config>  
<session-timeout>5</session-timeout>  
</session-config>


Special values: 
-2 = Use the value set by TimeoutSecs in <session-descriptor> element of weblogic.xml 
-1 = Sessions do not timeout. The value set in <session-descriptor> element of weblogic.xml is ignored.

1)edit the $SPLEBASE/etc/conf/WEB-INF/web.xml 
2)run genupdatewar
3)redeploy

WebSphere:

 

http://www-01.ibm.com/support/docview.wss?rs=180&context=SSEQTP&q1=httpsession&uid=swg21163875&loc=en_US&cs=utf-8â©=en

The application developer can also select to set the HTTP Session time-out parameter when the application is packaged. This value is stored in the web.xml file for the Web application.

This setting overrides any session time-outs defined from the Administrative Console. Alter this setting by repackaging the application with a new value, or by modifying the web.xml file. The entry in the web.xml will be as follows:

<session-config> 
<session-timeout>60</session-timeout>
</session-config>


Where the "session-timeout" is an integer value for the desired session time-out in minutes. 

 

1)edit the $SPLEBASE/etc/conf/WEB-INF/web.xml
2)run genupdatewar
3)redeploy 
