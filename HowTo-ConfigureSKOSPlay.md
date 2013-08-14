# How to configure SKOS Play #

## skosplay-application.properties ##

SKOS Play is configured with a main properties file called skosplay-application.properties.

### Where is located skosplay-application.properties ? ###

1. By default, the application tries to read the system property "skosplay.home", and tries to read the configuration file under <skosplay.home>/conf/skosplay-application.properties;
2. If the "skosplay.home" system property is not present, the application tries to read the file skosplay-application.properties in the current folder; this defaults to the Tomcat bin directory;

### Configuration properties ###

#### skosplay.thesaurus.directory ####

* Path to the directory containing additionnal thesaurus examples
* Exemple :
skosplay.thesaurus.directory=/home/thomas/skosplay/data

#### skosplay.concepts.limit ####

* Maximum number of concepts that the installation can process
* Exemple :
skosplay.concepts.limit=5000