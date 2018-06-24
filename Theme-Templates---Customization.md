Templates used to support a blog are written in HTML, CSS, JavaScript, etc. and frequently employ <a href="https://www.thymeleaf.org/">Thymeleaf</a> to retrieve object data and generate more code in its place.  See the templates in the <a href="https://github.com/gmazza/tightblog/tree/master/app/src/main/webapp/blogthemes">blogthemes subdirectories</a> for many examples.  Good to review this code to see how everything works for designing your own themes and templates.

TightBlog provides several <em>models</em>, or objects, to templates for which it can obtain the data necessary to render blog entries, comments, blogroll listings, etc.  The models made available by TightBlog are defined within the <a href="https://github.com/gmazza/tightblog/tree/master/app/src/main/java/org/tightblog/rendering/model">models</a> package, and the precise models available for each type of weblog request (a <em>ModelSet</em>) are defined (and customizable) in the <a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/resources/spring-beans.xml">spring-beans.xml</a> configuration file.

<table>
<caption>Models provided by TightBlog</caption>
<thead>
<tr><td>Model</td><td>Subclass Of</td><td>Name in Thymeleaf</td><td>Purpose</td></tr>
</thead>
<tbody>
<tr><td><a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/java/org/tightblog/rendering/model/PageModel.java">PageModel</a></td><td></td><td>$model</td><td>Most common model, retrieves all blog-specific information: entries, comments, categories, etc.</td></tr>
<tr><td><a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/java/org/tightblog/rendering/model/FeedModel.java">FeedModel</a></td><td></td><td>$model</td><td>Used in generation of Atom feeds for blog entries and comments.</td></tr>
<tr><td><a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/java/org/tightblog/rendering/model/SearchResultsModel.java">SearchResultsModel</a></td><td>PageModel</td><td>$model</td><td>Subclass of PageModel providing additional data for a reader's blog search.</td></tr>
<tr><td><a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/java/org/tightblog/rendering//model/SiteModel.java">SiteModel</a></td><td></td><td>$site</td><td>Provides site-wide statistics (most popular blogs, blog listings, recent entries across all blogs, etc.)  Normally available just to the default front-page blog.</td></tr>
<tr><td><a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/java/org/tightblog/rendering/model/URLModel.java">URLModel</a></td><td></td><td>$url</td><td>Used to dynamically generate URLs to blog entries, comments, feeds, etc., taking into account the server's context path, the blog handle, etc.</td></tr>
<tr><td><a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/java/org/tightblog/rendering/model/UtilitiesModel.java">UtilitiesModel</a></td><td></td><td>$utils</td><td>Obtain message resource strings for i18N and various date and text formatting utilities.</td></tr>
</tbody>
</table>

These Models are in turn grouped together in the <a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/resources/spring-beans.xml">spring-beans.xml</a> in specific ways depending on what is being generated:

<table>
<thead>
<tr><th>Model Set</th><th>Purpose</th><th>*Models contained</th></tr>
</thead>
<tbody>
<tr><td>PageModelSet</td><td>Standard rending of blog pages</td><td>page, utilities, url</td></tr>
<tr><td>PreviewModelSet</td><td>Blog entry previews prior to publishing and theme-switch previews for bloggers prior to switching themes</td><td>page, utilities, url</td></tr>
<tr><td>FeedModelSet</td><td>Atom Feed generation</td><td>feed, utilities, url</td></tr>
<tr><td>SearchModelSet</td><td>Blog reader text searching</td><td>searchResults, utilities, url</td></tr>
<tr><td>SiteModelSet</td><td>Additional model added to front-page weblog, both page and feeds for site-wide data</td><td>site</td></tr>
</tbody>
</table>

<em>Note:</em>  The Thymeleaf names given above ($utils, $model, etc.) are defined by the getModelName() method in each of the Models, and are tied via a Java Map to the Model class using them (i.e., Map&lt;String, Model>) in the <a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/java/org/tightblog/rendering/processors/AbstractProcessor.java#L37">Model.getModelMap()</a> method called by the Processors (e.g., <a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/java/org/tightblog/rendering/processors/PageProcessor.java">PageProcessor</a>) when tasked with rendering a page.  Any two or more models which should not be provided at the same time (due to overlapping functionality) are given the same name (`$model`) to guard against them being simultaneously available in the model map.

The public methods of any model provided to the templates may be called by the template, and in cases where those methods return objects, those object's public methods are also available to the template.  The objects that may be retrieved from the Models are generally a subset of those available in the <a href="https://github.com/gmazza/tightblog/tree/master/app/src/main/java/org/tightblog/pojos">pojos</a> folder.  For example, URLModel defines the following method to get the URL of a resource (image, etc.) associated with a theme:

<pre>
public String getThemeResourceURL(String theme, String filePath) {
        return urlStrategy.getThemeResourceURL(theme, filePath);
    }
</pre>

Within a Thymeleaf template, the above method may be called as follows:

<pre>
&lt;script type="application/x-javascript" th:src="${url.getThemeResourceURL('gaurav', 'js/searchhi.js')}">&lt;/script>
</pre>

Another example, of getting a pojo's data from a model, the PageModel defines the following method:

<pre>
public Weblog getWeblog() { return ...; }
</pre>

...from which in the Thymeleaf template, any of Weblog's fields having a public getXXX() accessor can be obtained as follows:

<pre>
&lt;h1 class="page-header" th:utext="${model.weblog.name + ' '}">
   &lt;small th:utext="${model.weblog.tagline}">xxx&lt;/small>
&lt;/h1>
</pre>

Note the model.weblog.name in the example above is an abbreviated way of requesting model.getWeblog().getName().