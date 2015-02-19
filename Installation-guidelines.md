This page presents general guidelines for a generic installation. In alternative you can follow the reference installation adapted for some operative systems:
* [Installation-on-RHEL-6.x](../Installation-on-RHEL-6.x) based on yum.

## PRE REQUIREMENTS

GMP is tested on linux like operative system and OS X.

GMP relies on some open source components which are reported here as pre-requirement for the installation:
- httpd
- mysqld
- python
- php
- wget or curl

Several solution exist and may be used for hosting GMP, like:
- linux:   [LAMP](http://it.wikipedia.org/wiki/LAMP_(piattaforma))
- OS X:    [MAMP](http://www.mamp.info/en/)
- Windows: [WAMP](http://www.wampserver.com/en/)

On a fresh Windows installation you need the following components to be installed:
- [WAMP](http://www.wampserver.com/en/)
- [Python](http://www.python.it/download/)
- [Python easy_install tool](https://pypi.python.org/pypi/setuptools#windows-simplified)
- [git](http://git-scm.com/download/win)
- [wget](http://users.ugent.be/~bpuype/wget/)

On a fresh OS X installation you need the following components to be installed:
- [MAMP](http://www.mamp.info/en/)
- [git](http://git-scm.com/download/mac)

For the python environment few packages sometimes not included in standard distribution may be needed:
- argparse
- lxml
- MySQLdb

To install the packages use the setuptools procedure:

`sudo easy_install argparse `

`sudo easy_install lxml`

`sudo easy_install MySQL-python`


## INSTALLATION

For the installation you need to download the software from the official repository and configure it.

### Download the software

Open a shell and execute:

`git clone https://github.com/gisab/gmp.git`

### Configure

- edit the file lib/config.ini and set into the section [dbif] the credential for accessing mysql db; the db, if not existing, will be generated at the first run.

- edit the file lib/config.ini and set into the section [pluginDhus] the credential username and password for accessing SciHub.

- edit the file web/phpgen_settings.php and set into the function GetGlobalConnectionOptions the credential for accessing mysql db.

### Deploy

Link the folder web under your httpd folder; for example if you are using MAMP for OSX launch the command:

`ln -s {path of}/gmp/web/ /Applications/MAMP/htdocs/gmp`

On Windows installation you may simply copy the web folder under your httpd html root folder; if you are using WAMP refer to the WAMP documentation.

### Download latest patches

After the installation, at any time you may download the latest build of the software by running the command:

`git pull`

## USE

### Downloading imagery metadata
For getting the metadata on the available imagery execute the plugin:

`cd lib`

`python ./pluginDhus.py`

and let the program tun till the end.
At any time you can run this command again to get imagery updates from the scihub server

### Browsing the catalogue

According to your local httpd configuration and the link you set up in the step Installation/Deploy you may access the catalogue with any bworser.
For example, if you are using MAMP for OSX you can point your browser to:
[http://localhost:8888/gmp/](http://localhost:8888/gmp/)

### Adding a product in the download queue

To add a product in the download queue you need to click the button QUEUE present into Product and Queue pages

### Download product in the queue

To download the first product (based on queue request) in the queue you can simply run the on-shot command

`python ./downloader.py`

If you want to setup an automatic download daemon, you may use the download manager which run as a daemon and run an instance of the downloader for any available product
`python ./downloadManager.py`

### Accessing the product from your local file system

The downloaded imagery are stored according to the variable 'repository' set into the [downloader] section of the config.ini.