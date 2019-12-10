TightBlog starting with version 3.6 provides the ability to embed GitHub source code into blog entries.  (Example [here](https://glenmazza.net/blog/entry/cxf-usernametoken-profile#UTCXF3))  This is implemented as an endpoint in TightBlog that queries the GitHub source code and returns the source code to the blog entry via a JavaScript document.write(...) command.

The Thymeleaf template used to output the source code is located [here](https://github.com/gmazza/tightblog/blob/master/src/main/webapp/thymeleaf/github-source.html), and customizable styling for same is located in the main CSS file for both the "gaurav" and "rolling" blogthemes (see the div.github* properties [here](https://github.com/gmazza/tightblog/blob/master/src/main/webapp/blogthemes/rolling/rolling.css)).  

To activate this functionality:

1. In your application-tbcustom.properties file, set external.github.enabled=true
1. To help avoid this endpoint being used externally (it's publicly available if enabled), recommended to also set the external.github.whitelist property to just the specific projects you wish to show source code from.  See [the comments](https://github.com/gmazza/tightblog/blob/master/src/main/resources/application.properties) for this property for more details.
1. GitHub's servers by default are hit once every six hours to get the source code (if a blog page containing the source code is requested), subsequent requests during this period retrieve a cached object stored by TightBlog.  This means if you change the source code, it will take up to six hours to refresh on the blog page.  This wait period can be adjusted via the githubSourceCache.timeoutHours property.
1. Up to 500 source code files will be cached by TightBlog, this can be adjusted via the githubSourceCache.maxEntries.

To display source code in a blog entry:

