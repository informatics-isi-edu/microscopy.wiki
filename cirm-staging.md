The real host names of the production CIRM printers are not present in Github. 

If the webcli is re-installed, the "**/var/www/html/webcli/js/app.js**" file needs to be 
updated with those real names, as the current "**microscopy_webcli_install**" is not doing that thing. 

The real names can be found in the **ermrest_config.json** file from the **division** repository under the **cirm-staging** VM.

The above problem was already fixed in the recipe by applying the `patch` command.

For the **chaise**, the annotations defined at this time are just the **Microscopy** as the default schema and the **Experiment** as the default table. This is currently a process in progress.

To enable the printer working through the GUI, the following command was ran:
```
setsebool -P httpd_can_network_connect=on 
```

The command was already included in the recipe in the `local-extras.sh` file, so it will be present the next time the `provision.sh` will be run.
