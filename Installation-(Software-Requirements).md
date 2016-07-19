First, let's make sure you have everything you need to install and run TightBlog:

* Java Development Kit, specifically the Java 2 SE 1.8 JDK or more recent. The computer on which you install TightBlog should already have the JDK installed and configured.

* Tomcat 8+ or another servlet container, including a Java EE application server if desired.  The instructions here will cover Tomcat only.  You'll need to consult your application server documentation to find out the server-specific configuration changes needed to run a WAR file on that server.

* Relational database such as MySQL, PostgreSQL or Apache Derby. TightBlog has been tested on these three databases, but has scripts also for Oracle and H2 databases.

* An SMTP mail server or a Google gmail or similar account to send email notifications (new user, new comment, etc.).  For the latter, best to create a new account just for the server instead of a personal one, as you have to store its password in the configuration.  

* Apache Maven (any relatively recent version), to build the TightBlog WAR file.

* (Optional) Additional blog themes besides the five that TightBlog ships with.  While the TightBlog UI allows theme customization, you may find it faster to preload an already defined theme for bloggers to use.  Additional themes can be added (and others removed) from the src/main/webapp/themes folder of the TightBlog distribution.