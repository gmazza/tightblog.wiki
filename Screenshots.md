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

### Blogger Home Page

This is the page bloggers normally see upon login.  It lists all the blogs the blogger has created as well as providing an option to create additional blogs.  Should the admin wish to limit bloggers to just one blog and/or create the blogs for the blogger, the admin on the Global Settings page can provide just the BLOGGER (instead of BLOGCREATOR) role for new registrants and change to this role for already existing users on the User Admin page.  Then, create new blogs and assign the user "OWNER" role for them on the blog Members page (shown below).

![Home Page](https://github.com/gmazza/tightblog/blob/master/etc/tb-bloglisting.png)

### Create New (or configure already existing) Weblog

Pressing the "Create New Blog" button on the previous page takes the blogger here, where he or she can specify desired parameters for the new blog (within the permissions set by the Blog Server Admin on the Global Settings page).  Items such as desired theme, whether or not to allow comments, blog entries per page, desired blogging language (HTML/CommonMark/WYSIWYG) etc.

![Weblog Settings 1](https://github.com/gmazza/tightblog/blob/master/etc/tb-weblogsettings1.png)
![Weblog Settings 2](https://github.com/gmazza/tightblog/blob/master/etc/tb-weblogsettings2.png)

### Blog Entry Edit Page

This is where blog entries are created and updated.  There's a preview button to see final results prior to publishing.  Nothing is sent to the server without hitting the "Save" button (indeed, that is needed even for Preview).  There is a summary field, that if set, appears by default along with a "Read More" button for multi-entry blog pages (it is not used with the blog entry's permalink), also a Notes page not meant for publishing but just a place for the Blogger to write things down for future reference.

![Edit Entry 1](https://github.com/gmazza/tightblog/blob/master/etc/tb-editentry1.png)
![Edit Entry 2](https://github.com/gmazza/tightblog/blob/master/etc/tb-editentry2.png)

### Entries Page

Paginated list of all blog entries in the weblog, their publication status, search option as well as buttons for convenient maintenance of them.

![Entries](https://github.com/gmazza/tightblog/blob/master/etc/tb-entries.png)

### Comments Page

Likewise, list of comments for maintenance.  Spam-detected comments are in pink, those not yet approved for display are in yellow.  Bloggers have the ability to edit the commentor's message (be nice!) to fix typos, etc., prior to display.

![Comments](https://github.com/gmazza/tightblog/blob/master/etc/tb-comments.png)

### Categories Page

Blogs must have at least one category (even if not displayed on the blog).  Here you can maintain, add, delete categories as well as see how frequently you are using them.  If you choose to delete a category that has blog entries you must first choose another category to move those entries to.

![Categories](https://github.com/gmazza/tightblog/blob/master/etc/tb-categories.png)

### Tags page

Similar to the Categories Page but a little more functional.  Here you have the ability to add a new tag for all articles having a given tag, delete a tag, or rename a tag.  If you rename a tag to a tag that already exists, all articles not already having that latter tag will have it added, e.g., if 5 articles have just a Programming tag, 3  have just a Java tag, and 2 have both Java and Programming, renaming Java to Programming will result in ten articles having just the Programming tag.

![Tags](https://github.com/gmazza/tightblog/blob/master/etc/tb-tags.png)

### Blogroll page

If you choose to use (blogrolls can also be manually stored within the theme), a convenient way of keeping your blogroll items if you switch between themes.

![Blogroll](https://github.com/gmazza/tightblog/blob/master/etc/tb-blogroll.png)
