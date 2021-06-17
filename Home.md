# Welcome
Mosim task editor server is PHP + javascript implementation of task editing software with project and user management, as well as with MOSIM component libraries. Installation procedure is presented below, currently only manual installation is possible, but automatic installer is under development.

# Installation prerequisites
* HTTP server (suggested Nginx)
* PHP 7.4 or higher
* MariaDB or MySQL database engine

# Installation procedure for Windows
MariaDB - database server

1. Database server compatible with MySQL server is the first component that need to be installed. I suggest using MariaDB fork which is truelly open source as compared to MySQL. The configuration is very simmilar in both cases anyway.
1. Download it from here: https://mariadb.org/download/
1. Select the newest windows package and MSI installer. During installation two things are important:
1. Install all components including the HeidiSQL client which is handy visual tool for managing databases, therefore, it is worth keeping it in.
1. You need to set password for the root user (admin) - you will need it anytime you access database directly.
1. **DO not** select "Enable access from remote machines for root"
1. Select "Use UTF8 as default server's charset" - this will eliminate any issues with national characters stored in databases.
1. Select "install as service" then mysql will run in the background automatically, this is the best option as database server will start with Windows and you won't have to remember to start it individually.
1. Select "enable networking" and use default port 3306 - if port is in use you can use some of the next ones, just note down which one you enter as it will be needed later on for other components configuration.
1. Leave default value for the buffer settings.
1. To test the MariaDB is functioning start HeidiSQL and just type the password and port for connecting to localhost session. if everything works you will see list of databases on left side of the screen (it includes mysql, test, information_schema, performance_schema) those databases are default and they should not be edited directly. Except test database which is for test pursposes only and you can delete it if you want once you are done testing.

Nginx - web server

1. Download NginX http server: https://nginx.org/en/download.html - pick stable version for windows
1. Extract the folder to directory you like for example c:\nginx
1. Run the executable file nginx.exe if smartscreen monits that the file cannot be verified just allow the program to run. Within a few seconds the server in basic configuration should be running you can check it by entering http://localhost address to your web browser. It should show you similar page:
![](https://raw.githubusercontent.com/wiki/Lappeenranta-University-of-Technology/mosim-task-editor-server/nginx.png)

PHP

1. Now you need to install PHP which is server-side scripting language utilized by the task editor. You can download PHP from here: https://windows.php.net/download/ , Pick version 7.4 (or higher), threaded safe, zip archive can be fetched directly from this link https://windows.php.net/downloads/releases/php-7.4.15-Win32-vc15-x64.zip
1. Unzip the content to folder of your choosing, to keep things simple c:\php would be a good choice.
1. Now you need to change configuration of NginX to use PHP. First let's copy the index.php sample file from Install branch of this repository to nginx\html folder. This file shows just settings of php when it is served by the web server.
1. Then open the nginx directory and go to conf\nginx.conf file this file can be opened with any notepad like application.
1. To enable PHP usage in nginx you need to insert the following code to the nginx config:<br>
`         location ~ \.php$ {`<br>
`            root           html;`<br>
`            fastcgi_pass   127.0.0.1:9000;`<br>
`            fastcgi_index  index.php;`<br>
`            fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;`<br>
`            include        fastcgi_params;`<br>
`        }`<br>
this block should be within the first `server {}` block. This should be enough to let NginX use PHP. NginX does not interact with database directly so no configuration related to database needs to be done on the NginX side. Example configuration file for NginX is available at install branch. It should work out of the box without any modifications. The configuration example runs nginx on port 8080, so to access it you need to use http://localhost:8080 on your web browser.
1. PHP is configured through `php.ini` file that is located in the installation directory. Out of the box there are two template php.ini files, one called `php.ini-development` and the other `php.ini-production`. The latter one uses strict settings and hides errors from appearing on the web pages. Therefore, it is better in case of single computer installation to use the development version. Simply rename the `php.ini-development` to `php.ini` for the PHP to use this configuration.
1. You can use example php.ini available in the install branch, make sure you update all absolute paths to match your installation folder structure, alternatively keep reading and do modifications manualy.
1. In `php.ini` file which you can open with any text editor, find `"upload_max_filesize"` parameter and change the default value of `2M` to `10M`. This is important to allow processing uploads of larger files. `10M` to `20M` should be sufficient for the MOSIM case as MMUs are uploaded in chunks that will not exceed even the default limit.
1. Then find section with extensions searching for `"Dynamic Extensions"` enable - by removing semicolon from the beginning of the line - the following extensions: `bz2`, `gd2`, and `mysqli`.
1. Below you will find detailed settings for each of the extension just look for `"[MySQLi]"` and verify the following settings in this section:
 - `mysqli.default_port` is what you set in MySQL installation,
 - `mysqli.default_host` is empty
 - `mysqli.default_user` is empty
 - `mysqli.default_pw` is empty,
those values will be given directly by task editor when it makes connection to database and does not need to be given in the PHP configuration file.
there is also setting called `session.gc_maxlifetime` someplece lower in the file, this indicates how many seconds your logon session in task editor will be valid. if you do not want to log in frequently you can put here number as high as 86400 which is one day.
uncomment `extension_dir =` parameter and set it to the ext folder in php folder, by default php assumes it is c:\php\ext, but even if you have installed PHP to this folder it is good to fill in this parameter value explicitly.

# Task editor web site installation
Once all the backend components are installed, the task editor web module can be used. Nginx uses c:\web\html as the default root folder for serving pages. This setting can be checked from nginx configuration file just search for `root` parameter. You can also define it to any folder you like that NginX has access to.
1. Clone git repository with the task editor source to the root folder or download it as zip package and extract to the root folder.
1. Finally, database needs to be initialized for the task editor. This can be done through setup process that will run on the first access of the web page.
1. Alternatively you can use the `install` branch of this repository to get database template sql file. Using HeidiSQL you can import it into the database. SQL file is a text file so you can just open it in a notepad anc copy paste content to HeidiSQL query dialog. After the database is initialized the web page should be available under http://localhost address.
Be aware that database structure might change between versions of task editor in some cases making it backward incompatible, so everytime you update the main web page code check that the version.txt for SQL statements that should be executed on the database to update it to the new version.






 
