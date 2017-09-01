Deploying TightBlog to the Tomcat servlet container involves creating a TightBlog configuration file, adding some jars to Tomcat and then deploying the TightBlog WAR file. Apache Tomcat needs to be installed and configured before TightBlog, and it's assumed you're aware of how to deploy a WAR archive on Tomcat. See the <a href="http://tomcat.apache.org">Tomcat documentation</a> for more information if needed.

### Create TightBlog Configuration File

Normally, just a tightblog-custom.properties file, overriding any default values desired from the distribution's <a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/resources/tightblog.properties">tightblog.properties</a> file is sufficient.  Rarely if ever needed, but some configuration can be done by overriding <a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/resources/spring-beans.xml">Spring configuration settings</a> with a tightblog-custom.xml file.  For Tomcat, these files can simply be placed at the top-level `apache-tomcat-X.Y.Z\lib` folder and will be detected and used by the TightBlog war.

The below provides a sample tightblog-custom.properties file.  Good to review the tightblog.properties file for additional fields you may wish to override.  You'll just need one of the three blocks shown below for database access, so your actual file will likely be much smaller:

<pre>
installation.type=auto

mediafiles.storage.dir=/home/gmazza/tbfiles/mediafiles

search.enabled=false
#search.index.dir=/home/gmazza/tbfiles/searchindex

database.configurationType=jdbc

#MySQL sample
database.jdbc.driverClass=com.mysql.jdbc.Driver
database.jdbc.connectionURL=jdbc:mysql://localhost:3306/tightblogdb?autoReconnect=true&useUnicode=true&characterEncoding=utf-8&mysqlEncoding=utf8
database.jdbc.username=scott
database.jdbc.password=tiger

#PostgreSQL sample
#database.jdbc.driverClass=org.postgresql.Driver
#database.jdbc.connectionURL=jdbc:postgresql://localhost:5432/pgsqltightblog
#database.jdbc.username=scott
#database.jdbc.password=tiger

#Derby sample
#database.jdbc.driverClass=org.apache.derby.jdbc.ClientDriver
#database.jdbc.connectionURL=jdbc:derby://localhost:1527//home/gmazza/work/tightblog-dbs/MYTIGHTBLOGDB
#Derby doesn't use authentication, any values below would be fine.
#database.jdbc.username=app
#database.jdbc.password=app

# EclipseLink debugging (if needed for troubleshooting)
# eclipselink.logging.file=/home/gmazza/work/apache-tomcat-x.y.z/logs/eclipselink-tomcat.log
# eclipselink.logging.level=FINE

# Mail config sample for a gmail account, uncomment config once filled in with real data.
#If using Gmail, only the following two properties need be defined (rest configured in parent tightblog.properties)
#mail.smtp.user=blah.blah@gmail.com
#mail.smtp.password=blahspassword
#If not using Gmail, configure these values additionally
#mail.transport.protocol=smtp
#mail.smtp.host=smtp.gmail.com
#mail.smtp.port=587
#mail.smtp.auth=true
#mail.smtp.starttls.enable=true
#mail.smtp.socketFactory.class=javax.net.ssl.SSLSocketFactory
#mail.smtp.socketFactory.port=587
#mail.smtp.socketFactory.fallback=false
</pre>

Notes:

* The above configuration relies on the default `db` value for authentication.method, use 'ldap' for <a href="https://cwiki.apache.org/confluence/display/roller/roller+5.1+with+LDAP">LDAP Authentication</a>.

* TightBlog uses [EclipseLink](http://www.eclipse.org/eclipselink/#jpa) by default as its JPA implementation.  
<a href="http://stackoverflow.com/questions/15119095/eclipselink-connection-pooling">By default</a>, EclipseLink's connection pool uses a minimum and maximum of 32 connections.  This can be [customized](http://www.eclipse.org/eclipselink/documentation/2.4/jpa/extensions/p_connection_pool.htm) if desired, by adding <code>eclipselink.connection-pool.*</code> properties to the above configuration.  (For JNDI discussed below, this configuration should be done within your app container's context configuration instead.)

* The above installation.type=auto results in TightBlog conveniently creating (and on subsequent upgrades, updating) the database tables for you on initial startup, overriding the default of "manual".  If you wish to create the tables yourself using the scripts in `src/main/resources/sql/{your database}`, just remove this option.

* The Java mail properties listed above are defined <a href="https://javamail.java.net/nonav/docs/api/com/sun/mail/smtp/package-summary.html">here</a>.  Note the email account defined above will appear in the “From:” line of notification email messages sent to blog owners (and, if they select “Notify me of further comments”, blog commenters) so take care not to use a email account you wish to keep private.

### Spring XML Configuration Overriding (optional)

The Spring XML configuration files used by TightBlog are defined in the contextConfigLocation in its web.xml, but note in at least one case (spring-app.xml) a config file imports another (spring-beans.xml) not listed.  Should you wish to override any of the Spring XML configuration, that can be done by adding a tightblog-custom.xml similar to the below in your Tomcat lib folder.  This configuration will be picked up upon a restart of TightBlog.

In the below override file, the **commentValidatorList** bean defined in [spring-beans.xml](https://github.com/gmazza/tightblog/blob/master/app/src/main/resources/spring-beans.xml) is being overridden, adding the [Akismet](https://akismet.com/) comment validator plugin including the user-specific Akismet API key necessary to use the service.

<pre>
&lt;beans:beans xmlns="http://www.springframework.org/schema/security"
             xmlns:beans="http://www.springframework.org/schema/beans"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xmlns:context="http://www.springframework.org/schema/context"
             xsi:schemaLocation="http://www.springframework.org/schema/beans
          http://www.springframework.org/schema/beans/spring-beans-4.3.xsd
          http://www.springframework.org/schema/context
          http://www.springframework.org/schema/context/spring-context-4.3.xsd">

    &lt;!-- Below optional but allows for reading in values from the TightBlog properties file -->

    &lt;context:property-placeholder location="classpath:tightblog-custom.properties"
                                  order="1" ignore-unresolvable="true" ignore-resource-not-found="true"/>
    &lt;context:property-placeholder location="classpath:org/apache/roller/weblogger/config/tightblog.properties"
                                  order="2"/>

    &lt;!-- Comment Validators -->
    &lt;beans:bean id="commentValidatorList" class="org.springframework.beans.factory.config.ListFactoryBean">
        &lt;beans:property name="sourceList">
            &lt;beans:list>
                &lt;!-- Below three validators already defined in the spring-beans.xml file, no override needed if using just these -->
                &lt;beans:bean class="org.tightblog.rendering.comment.BlacklistCommentValidator">
                    &lt;beans:property name="weblogManager" ref="weblogManager"/>
                &lt;/beans:bean>
                &lt;beans:bean class="org.tightblog.rendering.comment.ExcessLinksCommentValidator"/>
                &lt;beans:bean class="org.tightblog.rendering.comment.ExcessSizeCommentValidator"/>
                &lt;!--Additional Akismet plugin being added to default configuration -->
                &lt;beans:bean class="org.tightblog.rendering.comment.AkismetCommentValidator">
                    &lt;beans:constructor-arg ref="urlStrategy"/>
                    &lt;beans:constructor-arg name="apiKey" value="...your API key here..."/>
                    &lt;beans:property name="deleteBlatantSpam" value="true"/>
                &lt;/beans:bean>
            &lt;/beans:list>
        &lt;/beans:property>
    &lt;/beans:bean>

&lt;/beans:beans>
</pre>

### JNDI configuration (optional)

The database and/or mail options can also be configured via JNDI instead of the property files, as explained in this <a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/webapp/META-INF/context.xml-example">sample context.xml</a> in the TightBlog distribution.  This would perhaps be done to take advantage of the application server's mail configuration or database connection pooling functionality.  Remove the above mail and/or database configuration from the properties file and replace with the following (using the JNDI name values appropriate for your configuration):

<pre>
   database.configurationType=jndi
   database.jndi.name=java:comp/env/jdbc/TightBlogdb
   mail.jndi.name=java:comp/env/mail/Session
</pre> 

Instead of creating and configuring a context.xml in the WAR, you may <a href="http://tomcat.apache.org/tomcat-8.5-doc/config/context.html#Defining_a_context">store this configuration with Tomcat</a> in the tomcat/conf/server.xml file.  For example, with the same mail connection as above:

<pre>
      &lt;Host name="localhost"  appBase="webapps" 
            unpackWARs="true" autoDeploy="true"> 

        &lt;Context 
          path="/TightBlog" 
          docBase="TightBlog" 
          antiResourceLocking="false"> 
          &lt;Resource name="mail/Session" 
            auth="Container" 
            type="javax.mail.Session" 

            mail.transport.protocol="smtp" 
            mail.smtp.host="smtp.gmail.com" 
            ...rest of properties same as above or (if using Gmail) in embedded tightblog.properties file...
          /> 
        &lt;/Context> 
      &lt;/Host> 
</pre>

* To use JNDI for mail, in addition to the servlet container configuration mentioned above, the following entries will need to be added to your Spring XML override file in the Tomcat lib folder, configured as follows:

<pre>
    &lt;beans:bean id="jndiMailSession" class="org.springframework.jndi.JndiObjectFactoryBean">
        &lt;beans:property name="jndiName" value="${mail.jndi.name}"/>
    &lt;/beans:bean>

    &lt;beans:bean id="mailSender" class="org.springframework.mail.javamail.JavaMailSenderImpl">
        &lt;beans:property name="session" ref="jndiMailSession"/>
    &lt;/beans:bean>
</pre>

The above will override the standard property file-based mail configuration.

### Add JDBC Driver and JavaMail API Files

You will also need to place some additional jars in the Tomcat `lib` directory (they won't work within the TightBlog WAR):

* JDBC Driver Jars, normally `mysql-connnector-java-xxx-bin.jar` if you're using MySQL, `postgresql-xxxx.jar` for PostgreSQL, or `derbyclient.jar` for Derby. Once they are in your classpath, TightBlog's database subsystem will be able to find and use them.  Download them from your database vendor/provider.

* Java Mail and Activation. Download from GitHub (https://javaee.github.io/javamail/).

### Tomcat: Set URI Encoding 
TightBlog supports internationalization (I18N), but on Tomcat some additional configuration is necessary. You must ensure that Tomcat's URI encoding is set to UTF-8. You can do this by editing the Tomcat configuration file conf/server.xml and adding URIEncoding=”UTF-8” to each connector element, as shown below:

<pre>
   &lt;Connector port="8080" maxThreads="150" minSpareThreads="25" maxSpareThreads="75"
      enableLookups="false" redirectPort="8443" debug="0" acceptCount="100"
      connectionTimeout="20000" disableUploadTimeout="true" URIEncoding="UTF-8" />
</pre>

Make sure you do this for every connector through which you use TightBlog. For example, if you use the AJP connector or HTTPS connector you need to add the URIEncoding="UTF-8" attribute to those connectors as well.

### Tomcat: Setup SSL

TightBlog's WAR is configured to use 100% SSL by default, make sure you follow the <a href="https://tomcat.apache.org/tomcat-8.5-doc/ssl-howto.html">Tomcat Guide</a> to activate SSL on the container.
  
### Tomcat: Deploy TightBlog 
Refer to the Tomcat documentation for information on the various ways to deploy a WAR. By renaming the TightBlog WAR to tightblog.war and placing it in the webapps directory of a running Tomcat instance (one method), you should be able to access TightBlog at `https://mydomain:port/tightblog`.  Or, rename it to ROOT.war to access the application from https://mydomain:port/` alone.  Another way to deploy is to use the <a href="https://tomcat.apache.org/tomcat-8.5-doc/manager-howto.html">Tomcat Manager application</a>.

### Start TightBlog!

Finally, navigate to https://localhost:8443/tightblog to complete the installation: create the database tables, set up the admin account, set server runtime config options, and create your first blog.