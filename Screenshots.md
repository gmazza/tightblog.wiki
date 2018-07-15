Below are the screenshots for the TightBlog UI.  Note TightBlog is a blog server as opposed to a single-blog editing tool, so there are administration pages for handling users and setting rules for all blogs which are accessible only by those defined as blog server admins.  There are also the normal blog-specific editing and administration pages handled usually by each individual blogger.

### New User Registration 
Shown the very first time TightBlog starts.  The first user created is automatically the blog server admin, additional admins may also be declared on the User Administration page (shown later).  This page is also used for regular new bloggers thereafter when the "Register" link is clicked.

![New User Registration](https://github.com/gmazza/tightblog/blob/master/etc/tb-newuserreg.png)

### Scan QR Code
By default, Google Authenticator (i.e., 6-number entry from one's smartphone) is required for all logins.  This feature can be disabled by setting mfa.user=OFF in your tightblog-custom.properties override file.

![Scan QR Code](https://github.com/gmazza/tightblog/blob/master/etc/tb-qrcode.png)

### Login Window

![Login](https://github.com/gmazza/tightblog/blob/master/etc/tb-login.png)

### Blog Server Administration

This screen is accessible only to blog server admins.  It appears after initial registration of the admin as well as by selecting "Global Admin" in the upper right menu.  It is here where you define the runtime rules for all blogs in the system, whether or not new users may register manually, size limits for media file uploads, etc.
![Global Admin - One](https://github.com/gmazza/tightblog/blob/master/etc/tb-globaladmin1.png)
![Global Admin - Two](https://github.com/gmazza/tightblog/blob/master/etc/tb-globaladmin2.png)
![Global Admin - Three](https://github.com/gmazza/tightblog/blob/master/etc/tb-globaladmin3.png)
![Global Admin - Four](https://github.com/gmazza/tightblog/blob/master/etc/tb-globaladmin4.png)

### User Administration

Again only for blog server admins.  Can reset passwords and QR codes for bloggers needing it.  It is here also where you approve or reject new blogger registration requests, deactivate users, etc.  TB presently does not have "delete user" functionality, that would have to be done through the database, however deactivation alone prevents further logins by the user.

![User Admin](https://github.com/gmazza/tightblog/blob/master/etc/tb-useradmin.png)

### Cache Statistics

Provides information on how efficiently TightBlog is caching incoming HTTP requests, reducing the amount of database and other work needed to return blog pages.

![Cache Statistics](https://github.com/gmazza/tightblog/blob/master/etc/tb-cacheddata.png)
