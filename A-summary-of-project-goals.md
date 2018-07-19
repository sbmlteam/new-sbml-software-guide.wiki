The overall goal is to replace the system that runs the [SBML Software Guide](http://sbml.org/SBML_Software_Guide).  This system stores information about the characteristics of different software tools that support the SBML file format.  The information for each entry is basically just field names + values.  There are several dozen fields for each entry.  The current interface is a simple matrix with a few columns, a text-based list of tools with paragraph descriptions, and a "showcase" view.

Currently the back end is a home-grown, Windows-based software system.  Going forward, the goal is to replace it with a system that provides a better interface than the "matrix" view, and uses a software framework that is more common (or at least more likely to be understandable to more people who work in academic software development) -- thus the goal to reimplement this in Python.

There are roughly the following components:

  1. a data storage scheme of some kind (maybe a database, or a json file, something easy -- the amount of data is not big, so a lot of things will work because it's not going to be very demanding).  However, see meta requirement (a) below.

  2. something that serves a network API, for access from web browsers and Javascript widgets.

  3. a login/password mechanism for people to be able to edit entries, along with a password recovery mechanism for when they forget their password.

  4. a form interface, so people can create new entries as well as edit existing entries.  (This implies that the system must be able to populate the form with values pulled out of the database for a given entry, for the situation where someone wants to update an existing entry.)

  5. a couple of front-end viewers.  A basic one would be a spreadsheet-like view.  A more complicated interface would be a "pivot viewer"

Meta requirements:

&nbsp;&nbsp;a. support for concurrent access.  There may be several people viewing the data, and more than one person may attempt to update/edit entries in the database, so the underlying server+database combination should support that.  This is something to check with using Flask: how hard will it be to allow concurrent access and editing?

&nbsp;&nbsp;b. the ability to associate a single email address with multiple entries in the database.  This is because the same person (or same contact person) may be the author of multiple software tools.  The implication is that things like the recovery scheme have to work for the case where a user has multiple database entries associated with them.

&nbsp;&nbsp;c. a "superuser" for administrative actions.  For instance, we may need to go in and edit data for an entry, or change the owner of an entry, and so on.  It would be best if that didn't require mucking around with the database directly, but rather using the same interface as everyone else -- perhaps simply by having permissions associated with users, and letting us designate specific users (i.e., the developers) as being able to edit any database entry.

&nbsp;&nbsp;d. clean separation between front-end viewers (table, pivot) and the data services, so that we can try alternative front ends without having to change the data storage and communication scheme.

&nbsp;&nbsp;e. text-based search.  A request from current users is the ability to search entries using a simple text box.

A new draft list of questions is available as a Google Form just for discussion purposes (but the final thing won't be a Google Form, since that's what part of this project is about):

 https://docs.google.com/forms/d/e/1FAIpQLSfnN7zO1pkXaxxl74pwHvA8Exh39L093-uqOJOC1R6bz9Ostg/viewform?usp=sf_link
