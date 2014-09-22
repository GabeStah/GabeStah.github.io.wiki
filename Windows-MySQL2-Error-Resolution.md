See: https://github.com/brianmario/mysql2/issues/372#issuecomment-35859968

To download:
(1) https://structure-svm-map.googlecode.com/files/svm-map-win.zip
(2) http://sourceforge.net/projects/mingw/files/Installer/

Step 0.
Uninstall mysql2 by entering the command in the command prompt:
gem uninstall mysql2

Step 1.
Copy gendef.exe from svm-map (1) to the MySql server directory and run the following the command in the command line:
gendef.exe libmysql.dll

Step 2.
Install MinGW (2) and install the basic repository
Remember where the MinGW is installed
Add "E:\MinGW\bin" (change depending where your application is installed) to PATH (environment variables)

Step 3.
Open a new instance of the command line and navigate to your MySql Server directory (mine's E:\Program Files\MySQL\MySQL Server 5.6)
Run the following the command line:
dlltool -v --dllname libmysql.dll --def libmysql.def --output-lib libmysql.lib

Step 4.
Install mysql2 using rubygems in the command line with the following options (change depending where your MySQL Server is located):
gem install mysql2 --no-rdoc --no-ri -- '--withmysql-dir="E:\Program Files\MySQL\MySQL Server 5.6\bin" --with-mysql-lib="E:\Program Files\MySQL\MySQL Server 5.6\lib" --with-mysql-include="E:\Program Files\MySQL\MySQL Server 5.6\include"'

Step 5.
Copy over libmysql.dll from your MySQL server directory to "E:\Ruby200-x64\bin" (change depending on where the application is installed)

Step 6.
Try "rails server" in the command line to ensure if installation is done correctly