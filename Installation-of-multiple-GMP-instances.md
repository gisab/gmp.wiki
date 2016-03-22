GMP is usually installed in:
```
/usr/local/gmp/
```
For example, let's consider the case to have a second instance installed in:
```
/usr/local/newgmp/
```
Once copied the new folder, the new directory shall be configured in the following files:
```
bin/gmp-env
bin/gmp-service
bin/*_launcher
dbcron
dbcron_launcher
downloader
downloader_launcher
downloadmanager
downloadmanager_launcher
finaliser
finaliser_launcher
gmp-env
gmp-service
libQueue
libQueue_launcher
notify_product.test
odatun
pluginDhus
pluginDhus_launcher
pluginoda
pluginoda_launcher
os-configuration/gmp-crond
os-configuration/gmp-httpd.conf
os-configuration/gmp-logrotated
```

Configure Database access
