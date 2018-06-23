Below is an illustration of the templates list page in TightBlog:

![Templates Tab](https://raw.githubusercontent.com/gmazza/tightblog/master/etc/Templates.png)

A blog theme consists of multiple templates, where each template is of a given [ComponentType](https://github.com/gmazza/tightblog/blob/master/app/src/main/java/org/apache/roller/weblogger/pojos/Template.java#L42).  The templating language for all templates is [Thymeleaf](https://www.thymeleaf.org/).  TightBlog comes pre-packaged with three different themes, the TightBlog installer may choose to add or remove themes as explained in the Installation wiki pages.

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
<tr><td>Custom External</td><td>0 - unlimited</td><td>A template which has its own URL `.../bloghandle/page/{page name}` for viewing in a browser.  Used when bloggers wish to create a webpage containing arbitrary information (not necessarily blog related).</td><td>(none in standard themes, meant for bloggers to create, but same format as other templates)</td></tr>
</tbody>
</table>

Of note in the table above is the Source (or <a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/java/org/apache/roller/weblogger/pojos/Template.java#L104">Template Derivation</a>) column, it has three values determining where the template source is maintained:

<table>
<thead>
<tr><th>TemplateDerivation</th><th>Where Stored</th><th>Meaning/Purpose</th></tr>
</thead>
<tr><td>Shared</td><td>In the <a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/webapp/themes">source code</a> and subsequently generated WAR file, `\themes` folder</td><td>Common templates for a theme which are the same for all blogs using that theme.  They are overridable (see below) but not directly editable and their contents are not read from or stored in the database.</td>
<tr><td>Overridden</td><td>In the database, `weblog_template` and `weblog_template_rendition` tables.</td><td>When a user chooses to edit a shared theme by clicking on its name in the first column in the illustration above, upon making a save, a copy of the shared theme with the changes gets placed in the database just for that blog (other blogs using that template continue on with the unchanged shared theme.)  From then on that database copy rather than the shared theme will be used for rendering by the blog.  If the user deletes the overridden template, the theme goes back to using the shared one. <em>Warning:</em> Switching to a different theme results in overridden templates from the old theme being erased, so you may wish to back up template changes offline if you expect to return to them someday.</td></tr>
<tr><td>Blog-Only</td><td>Same database tables as overridden</td><td>For additional templates that do not overwrite a shared template, e.g., a new stylesheet or a weblog page that will be referenced from another template.  Blog-Only templates are listed only with the blog they are defined in, and will carry over if the blogger switches to a different theme (if the new theme has a template with the name of the blog-only template, however, the blogger will first be required to either delete or rename the blog-only template before switching.)</td></tr>
</tbody>
</table>
