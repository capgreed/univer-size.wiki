## How to install MAMP server on your MAC computer 

Go to ;

> https://www.mamp.info/en/downloads/

And download the Mac version of MAMP ... Install on your Mac computer .

Click on the MAMP icon when done and start the servers !

Now automatically the MAMP server local web page opens .

You can then start phpmysql locally .

Ok , so the installation of MAMP server is now complete !

## How to upload your large database on MAMP server .

OK , so now there will be a problem because the root password is set at 'root' ( or blank depending on your installation ) , so you need to reset it !
Open your terminal and type ;

> /Applications/MAMP/Library/bin/mysqladmin -u root -p password {your new password without quote marks}

then a command line prompt will appear telling you to enter a password , you'll need to enter the OLD password for mysql so 'root' or blank if there wasn't any password set 

You can check the old password here ;

Type enter and you're all set !

Now go to the file located in Applications/MAMP/bin/phpmyadmin/config.inc.php
Open the file with sublime text , and change the line ;

> $cfg['Servers'][$i]['password']      = 'root';          // MySQL password (only needed)

to 

> $cfg['Servers'][$i]['password']      = 'your new password';          // MySQL password (only needed)

Save the file and close sublime text

Now you must validate the change of the password by shutting down your servers , close the local webpages for MAMP and phpmyadmin ..

Then start the servers back again ...All changes could be applied !

Now you must execute the upload of the database to your installation of phpmyadmin , for that , first , in phpmyadmin create a new empty database named for example 'bat' ..

Then go back to your terminal and type ,

> /Applications/MAMP/library/bin/mysql -u root -p bat < /the path to where your sql file is in your computer /bat.sql

A command line prompt will appear asking you to type in your password ( enter the NEW password you juts set up ) .
And voila ! Your large database in in your phpmyadmin 'bat' database !



ps ; the following link has been very useful for the edition of this wiki page 

http://nickhardeman.com/308/export-import-large-database-using-mamp-with-terminal/