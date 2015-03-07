**# SERVICES ENDPOIONTS**

The following Services have endpoints than be accessed and used by the end user. These end points and their purposes are as follows:

### Resources

**Node**
* **CRUD Operations**
**  Retrieve—allows the end user to retrieve (load and view) a requested webpage. 
**  Update—allows the end user to update the content found on a specific webpage.
**  Delete—allows the end user to delete a specific webpage.
**  Index—allows the end user to perform a search for a specific webpage or pages.
* **Relationships**
** Files—this relationship finds and returns all files associated with a specific webpage. This would include images (gif, jpeg, png, and so on), PDFs, compressed files (for example .zip), or even executables (.exe).
** Comments—this relationship displays the latest comments added to a specific webpage to the end user.

**User**
* **CRUD Operations**
** Retrieve—allows the end user to retrieve a requested user.
** Update—allows the end user to update the content concerning a specific user.
** Index—allows the end user to perform a search for all users.
* **Actions**
** Login—logins the user in for a new session.
** Token—find and returns the CRSF token for the current session.