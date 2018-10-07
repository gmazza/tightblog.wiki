## Build Requirements

First, let's make sure you have everything you need to install and run TightBlog.  List below is for deploying a WAR on a standalone Tomcat server.  The README on the main page lists two other deployment options (executable JAR with embedded Tomcat and Docker deployment), options which may remove the need for some of the items below.

* JDK such as OpenJDK, version 10 or more recent. The computer on which you install TightBlog should already have the JDK installed and configured.

* Tomcat 8+ or another servlet container.  The instructions here will cover Tomcat only.  You'll need to consult your application server documentation to find out the server-specific configuration changes needed to run a WAR file on that server.

* MySQL, PostgreSQL or Apache Derby. TightBlog has out-of-the-box support for these three databases.

* An SMTP mail server or a Google gmail or similar account to send email notifications (new user, new comment, etc.).  For the latter, best to create a new account just for the server instead of a personal one, as you have to store its password in the configuration and it is that email in the From: header when emails are sent out.  

* Gradle (any recent version), to build the TightBlog WAR file.

* (Optional) Additional blog themes besides the three that TightBlog ships with.  While the TightBlog UI allows theme customization, you may find it faster to preload an already defined theme for bloggers to use.

## Building TightBlog

1. From the [releases page](https://github.com/gmazza/tightblog/releases), download and uncompress either the ZIP or .tar.gz versions.  

1. If you have any weblog themes you wish to add (or remove) from your TightBlog installation, do so now from the `tightblog/src/main/webapp/blogthemes` folder.

1. From the tightblog folder, run `gradle clean build` to generate your TightBlog war.  (It may take a few minutes to download needed dependencies the first time, but afterwards a full build should take less than a minute.)  Once done, the tightblog-*.war that you will deploy on your servlet container will be located in the `build/libs` folder.  If you plan on making this the default application for Tomcat, rename the file to ROOT.war before deploying it.
