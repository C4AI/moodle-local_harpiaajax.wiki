# Installing HarpIA Ajax

### Development environments

Please use the [HarpIA Survey](../../HarpIA_Survey) repository.

### Production and test environments: 

1. Set up [HarpIA Model Gateway](../../HarpIA_Model_Gateway) and take a note of its address.
2. Upload the plugin to the server by using one of these methods:<br>
   - **Method _a_: upload from the web interface.** This method only works if the web server's user (e.g. `www-data`) can write on the `local/` subdirectory of Moodle (often `/var/www/html/local/`). <br>
     ⤷ Download this repository as ZIP. On your Moodle instance, log in as an administrator and go to _Site Administration_ > _Plugins_ > _Install plugins_. Click _Choose a file_, _Upload a file_, and select the ZIP file containing the plugin. Click _Upload this file_ and _Install plugin from the ZIP file_. Then, click _Continue_ and _Continue_.  
    - **Method _b_: manual installation.** This method only works if you have access to a shell on the server where Moodle is running.<br>
      ⤷ Obtain the contents of this repository by downloading it as ZIP or cloning it with Git. Create the directory `harpiaajax/` under the `local/` subdirectory of Moodle (the path will usually be `/var/www/html/local/harpiaajax/`) and move the contents of this repository to the newly created directory. 
4. On the web interface as an administrator, click _Continue_, _Upgrade Moodle database now_ and _Continue_. 
5. Under _New settings - HarpIA AJAX_, fill in the value of _HarpIA Model Gateway address_ (e.g. `http://localhost:42774`), which must be accessible from the Moodle server, and click _Save changes_. This setting will be available at _Site administration_ > _Plugins_ > _Local plugins_ > _HarpIA AJAX_, in case it needs to be updated later. 
6. . 