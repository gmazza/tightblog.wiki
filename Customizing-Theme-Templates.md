Below is an illustration of the templates list page in TightBlog:

![Templates Tab](https://raw.githubusercontent.com/gmazza/tightblog/master/docs/Templates.png)

A blog theme consists of multiple templates, where each template is of a given [ComponentType](https://github.com/gmazza/tightblog/blob/master/app/src/main/java/org/apache/roller/weblogger/pojos/Template.java#L42).

<table>
<thead>
<tr><th>ComponentType</th><th>Min - Max</th><th>Purpose</th><th>Sample</th></tr>
</thead>
<tbody>
<tr><td>Weblog</td><td>1 - 1</td><td>Renders the front (main) page of the weblog</td><td><a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/webapp/themes/basic/weblog.vm">weblog.vm from basic theme</a></td></tr>
<tr><td>permalink</td><td>1 - 1</td><td>Renders a single blog entry on its own page, e.g., a URL ending `bloghandle/entry/my-blog-entry`</td><td><a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/webapp/themes/basic/permalink.vm">permalink.vm from basic theme</a></td></tr>
<tr><td>search</td><td>0 - 1</td><td>A search results page (if using TightBlog's internal search functionality instead of external tools like Google)</td><td><a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/webapp/themes/gaurav/search.vm">search.vm from gaurav theme</td></tr>
<tr><td>tagsIndex</td><td>0 - 1</td><td>The page that appears when one does a search on a particular blog entry tag (i.e., `bloghandle/tags/pokemon`)</td><td><a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/webapp/themes/gaurav/tags_index.vm">tagsIndex from gaurav theme</td></tr>
<tr><td>stylesheet</td><td>0 - unlimited</td><td>Any CSS file called by another template.</td><td><a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/webapp/themes/basic/basic-custom.css">basic-custom.css from basic theme</a></td></tr>
<tr><td>javascript</td><td>0 - unlimited</td><td>Any JavaScript file called by another template.</td><td><a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/webapp/themes/fauxcoly/searchhi.js">searchhi.js from fauxcoly theme</a></td></tr>
<tr><td>Custom Internal</td><td>0 - unlimited</td><td>A template which is not directly retrievable from a URL (i.e., externally viewable as-is) but is instead activated from another template.</td><td><a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/webapp/themes/basic/_day.vm">_day.vm from basic theme</a></td></tr>
<tr><td>Custom External</td><td>0 - unlimited</td><td>A template which has its own URL `.../bloghandle/page/{page name}` for viewing in a browser.  Used when bloggers wish to create a webpage containing arbitrary information (not necessarily blog related).</td><td>(none in standard themes, meant for bloggers to create)</td></tr>
</tbody>