# How to configure SKOS Play #

## skosplay-application.properties ##

SKOS Play is configured with a main properties file called skosplay-application.properties.

### Where is located skosplay-application.properties ? ###

1. If that file is not present, the application assumes default or empty values for every properties.
2. By default, the application tries to read the system property "skosplay.home", and tries to read the configuration file under <skosplay.home>/conf/skosplay-application.properties;
3. If the "skosplay.home" system property is not present, the application tries to read the file skosplay-application.properties in the current folder; this defaults to the Tomcat "bin" directory if you have installed tomcat manually (not with the packages);

### Configuration properties ###

#### skosplay.thesaurus.directory ####

* Path to the directory containing additionnal thesaurus examples. This directory should contain one subdirectory for every thesaurus you wish to make available by default in the application. Each subdirectory should contain one or more RDF files containing the thesaurus data.
* Exemple :
skosplay.thesaurus.directory=/home/thomas/skosplay/data

#### skosplay.concepts.limit ####

* Maximum number of concepts that the installation can process
* Exemple :
skosplay.concepts.limit=5000