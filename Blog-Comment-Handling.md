## Enabling Blog Comments

Blogging comments are handled by both the global administrator and individual blog owner, with the latter able to choose more but not less restrictive options.

To enable comments for a particular blog, the global administrator must activate it system-wide on the global settings page and then the individual blogger will have an option to turn it on for his or her blog (the Weblog Settings page).

There are three options for allowing blog comments:

1. NONE - no comments
1. Must moderate, non-publisher - allowed but all comments except from that particular blog's publishers must be approved to appear.  (Recommended).
1. Must moderate, non-logged in user - allowed but all comments except from any TightBlog logged-in user must be approved to appear.

In the past, it was more common to allow for blog comments to instantly appear without moderation, but these tighter rules help protect against bad actors posting private information on a blog before the blog owner would have a chance to review it.

## Spam Detection and Processing

As TightBlog requires comment approval anyway in most cases as explained above, the need for spam handling is somewhat downgraded but still useful.  TightBlog's [CommentSpamChecker](https://github.com/gmazza/tightblog/blob/master/src/main/java/org/tightblog/rendering/service/CommentSpamChecker.java) provides up to three methods for spam checking, configurable via these settings:

