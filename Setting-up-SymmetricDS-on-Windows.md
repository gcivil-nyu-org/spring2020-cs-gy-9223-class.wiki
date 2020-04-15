# TL;DR
* You can use the makefile but will have to comment out some lines to make it windows compatible as well as do the configuration of engine files manually.
* In order to run the makefile, you will have to install some dependencies that will help you run linux commands on windows.


## SymmetricDS setup

1. Install [curl](https://curl.haxx.se/), then install [unzip and zip](http://stahlworks.com/dev/index.php?tool=zipunzip#unzipexamp) and add their `.exe` to the curl installation folder. Add curl installation folder to your `Path` environment variable as well.

2. Now, install [Gnu on windows](https://github.com/bmatzelle/gow) and install the `.exe`. Then add the installation location of Gow/bin (Usually in Program Files x86 folder) to your `Path` environment variable.

3. Make sure you have java installed and [location of installation in your `Path` variable](https://www.javatpoint.com/how-to-set-path-in-java). Additionally, you should have a [`JAVA_HOME` environment variable](https://confluence.atlassian.com/doc/setting-the-java_home-variable-in-windows-8895.html) that points to your java installation.

4. After this, use the makefile in symmetricds folder to install symmetricds, comment out lines 28 and 29 using `#`(under check properties) and then run `make install` command.

5. By now, you will have symmetricds installation folder in your project under `.../symmetricds/` and probably some error message regarding symmetricds/bin command not found in your cmd. You can ignore that as we will now manually configure symmetricds.

6. Setup a heroku instance (make sure to [add Postgres to this instance](https://elements.heroku.com/addons/heroku-postgresql) ) and then follow the instructions in `Readme.md` in symmetricds folder. 

7. Edit engine files using instructions commented in the engine files. Use your local instance to fill details in `engine0`. This will be your master node. Use Heroku instance to fill details in `engine1`. This will be your slave node.

8. Make sure the `db.user` you fill in the engine0 file is present as a user in your local installation of Postgres and has a password. If not, create/alter the user with a password. This is very important.

9. Finally, add `.../symmetricds/bin` in your `Path` environment variable. Now you should be able to run symmetricds on your machine so open command prompt in the project repository and then type `sym`. Symmetricds will automatically start synchronization between local and herkou instance.