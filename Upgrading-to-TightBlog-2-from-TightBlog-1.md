(This page should not be considered complete until TightBlog 2 is released as additional database changes may occur.)  

The data model has changed in the following ways between TightBlog 1 and the not-yet-released TightBlog 2.  After making the following changes (perhaps good to back up your database first in case of problems occurring), upgrading to TightBlog 2 should be as simple as swapping out the TightBlog 1 WAR with the TightBlog 2 WAR.

TightBlog 1.0 Database table script: <a href="https://github.com/gmazza/tightblog/blob/79e86aadf2a066608f7c890292407add3a7a9b53/app/src/main/resources/sql/createdb.vm">here</a>

TightBlog 2.0 Database table script (as of mid-Jan 2017): <a href="https://github.com/gmazza/tightblog/blob/master/app/src/main/resources/sql/createdb.vm">here</a>

Database Changes:

1.) Table weblog_entry_tag has a uniqueness constraint added:

alter table weblog_entry_tag add constraint wtag_name_uq unique (weblogid, entryid, name);

2.) Add "not null" constraints to table weblog_entry_comment's name and email columns, following the SQL syntax used by your database for such commands.

3.) Table weblogger_properties has changed from roughly 20 rows of (name, value) pairs to one row with 20 specific columns for those values.  To convert:

a.) Rename weblogger_properties to weblogger_properties_old
b.) Create a new weblogger_properties table, following its definition in createdb.vm.  Insert the sample row and foreign key constraint given in that file.
c.) As soon as you start up TightBlog 2.0, go to Global Configuration settings and reset your properties to desired values (reviewing the data in 
weblogger_properties_old if helpful)
d.) Once happy properties are set correctly, delete table weblogger_properties_old.

4.) Planet functionality is gone, so delete tables planet, planet_subscription, and planet_subscription_entry.

