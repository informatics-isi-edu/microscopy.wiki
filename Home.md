The real host names of the production CIRM printers are not present in Github. 

If the webcli is re-installed, the "**/var/www/html/webcli/js/app.js**" file needs to be 
updated with those real names, as the current "**microscopy_webcli_install**" is not doing that thing. 

The real names can be found in the **ermrest_config.json** file from the **division** repository under the **cirm-staging** VM.


For the **chaise**, the annotations defined at this time are just the **Microscopy** as the default schema and the **Experiment** as the default table. This is currently a process in progress.