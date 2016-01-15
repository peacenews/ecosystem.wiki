Here's how the ecosystem works...

1. index.php is loaded
2. index.php gets the current URL and splits it into the correct page and template file
3. control/config.php is loaded (and connects to the DB)
4. control/security.php is loaded (and presents the login page if relevant)
5. control/functions.php is loaded
6. control/processes.php is loaded
7. processes.php looks at any incoming FORM data and processes it by calling functions in functions.php
8. the specified Page file is loaded
9. the specified Template file is loaded
10. the Page content is injected into the Template and displayed.

eg. There are 2 forms in the mailing_list.php file:

When the 'Send' button is clicked, it submits a form with a field named 'send_mailing_list'.
When the 'Add' button is clicked, it submits a form with a field named 'add_lister'.

As no 'target' is specified in the forms, the forms submit back to themselves, which in this case is the index.php file, and it starts the process from 1 to 10 indicated above.

When step 7 is reached, the processes.php file recognises an incoming FORM field and runs the relevant code to handle it - which normally results in a call to a function in functions.php