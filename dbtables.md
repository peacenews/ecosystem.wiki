# Creating the Database Tables

At the moment it is necessary to create the `ecosystem` database tables manually. _A future update may add the facility for a new installation of `ecosystem` to create the database tables that it required._

If you have reached this page, it is assumed that you have already created your database (using the Wizard or phpMyAdmin) and your database username/password and permissions are set.

## Using phpMyAdmin

Creating the database tables are done from within the `phpMyAdmin` package. Find it on your CPanel homepage and click it.

> [cpanel homepage image here]

### For those that used the Wizard

If you used the MySQLWizard to create your database, the following image shows an example of the phpMyAdmin screen.

> [phpMyAdmin start page image here]

## Entering the SQL Script

### Notepad

To help set up the database, the `ecosystem` GitHub repository has a file named `zylum_plain.sql` in the root of the project. Download this file and open it in Windows `Notepad` or any other text editor your system supports.

> [sql script in notepad image here]

In Notepad, click `Edit -> Select All` then `Edit -> Copy` to copy the entire SQL script to the clipboard.

### phpMyAdmin SQL Tab

Now switch back to your web browser showing the phpMyAdmin homepage.

**IMPORTANT: You must now click the name of the database that you created.** It is listed in the left-hand column. In this example I have clicked `admin_ecosystem`.

After clicking your database name, click the `SQL` tab in the menu bar ...

> [phpMyAdmin sql tab image 1 here]

... notice that the caption tells you the name of your database in which it will run the SQL query.


Click inside the script window and paste the copied SQL script into it ...

> [phpMyAdmin sql tab image 2 here]

... now click `Go`.

If all goes well, you should see an `empty result set` message ...

> [phpMyAdmin sql tab image 3 here]

Click on the `Structure` tab and (assuming all went well) you will see all the database tables that the SQL script created ...

> [phpMyAdmin structure tab image here]

## All Done

You now have your `ecosystem` database set up, with all the necessary database tables and user permissions.

You can now [[Configure Ecosystem PHP|home]]
