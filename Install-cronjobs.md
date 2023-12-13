# h1. Install cronjobs and scripts

h2. Install scripts for to.science

p. The scripts constitute a set of helpful tools about the administration of a to.science installation.
  Most of the scripts have been written for the use in cronjobs, such as 
   - backups of database, of the search index
   - re-indexing the search index
   - nightly web crawling
   - update OAI sets
   - export webserver logs to a statistics tool
   - and more
  They can also be run on demand from Linux console.
  Most scripts have been written in Linux bash (Bourne Again Shell) scripting language.

  Install the scripts:
bc .. cd /opt/toscience/
  git clone "https://github.com/hbz/to.science.scripts.git" bin
  cd bin
  ln -s ../git/to.science.install/variables.conf
  p. The latter command line adds the link to the global configuration file of to.science. The configuration file is needed by almost all scripts to run.
 
  