# Creating the Database Tables

At the moment it is necessary to create the `ecosystem` database tables manually. _A future update may add the facility for a new installation of `ecosystem` to create the database tables that it required._

If you have reached this page, it is assumed that you have already created your database (using the Wizard or phpMyAdmin) and your database username/password and permissions are set.

## Using phpMyAdmin

Creating the database tables are done from within the `phpMyAdmin` package. Find it on your CPanel homepage and click it.

![CPanel Homepage](https://github.com/peacenews/ecosystem/blob/master/docs/images/cpanel.png)

### For those that used the Wizard

If you used the MySQLWizard to create your database, the following image shows an example of the phpMyAdmin screen.

![phpMyAdmin Start](https://github.com/peacenews/ecosystem/blob/master/docs/images/phpmyadmin_start.png)

## Entering the SQL Script

### Notepad

To help set up the database, the `ecosystem` GitHub repository has a file named `zylum_plain.sql` in the root of the project. Download this file and open it in Windows `Notepad` or any other text editor your system supports.

![ecosystem SQL script in notepad](https://github.com/peacenews/ecosystem/blob/master/docs/images/notepad_sql.png)

In Notepad, click `Edit -> Select All` then `Edit -> Copy` to copy the entire SQL script to the clipboard.

### phpMyAdmin SQL Tab

Now switch back to your web browser showing the phpMyAdmin homepage.

**IMPORTANT: You must now click the name of the database that you created.** It is listed in the left-hand column. In this example I have clicked `admin_ecosystem`.

After clicking your database name, click the `SQL` tab in the menu bar ...

![phpMyAdmin SQL tab](https://github.com/peacenews/ecosystem/blob/master/docs/images/phpmyadmin_sql1.png)

... notice that the caption tells you the name of your database in which it will run the SQL query.


Click inside the script window and paste the copied SQL script into it ...

![phpMyAdmin SQL pasted into script area](https://github.com/peacenews/ecosystem/blob/master/docs/images/phpmyadmin_sql2.png)

... now click `Go`.

If all goes well, you should see an `empty result set` message ...

![phpMyAdmin SQL results](https://github.com/peacenews/ecosystem/blob/master/docs/images/phpmyadmin_sql3.png)

Click on the `Structure` tab and (assuming all went well) you will see all the database tables that the SQL script created ...

![phpMyAdmin Structure](https://github.com/peacenews/ecosystem/blob/master/docs/images/phpmyadmin_structure.png)

## All Done

You now have your `ecosystem` database set up, with all the necessary database tables and user permissions.

You can now [[Configure Ecosystem PHP|home]]
