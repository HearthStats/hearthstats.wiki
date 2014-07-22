We recently added Vagrant support and this is a quick walkthrough on how to get started.

## Getting into our VM
1. Clone the repo
2. Cd into the repo and type ```vagrant up ```
3. SSH into the VM by typing ``` vagrant ssh```
4. Cd into ```/vagrant```

## Install gems
_Need to automate this_

1. ```apt-get update```
2. ```sudo apt-get install libcurl4-openssl-dev```
3. ```sudo apt-get install libmysql-ruby libmysqlclient-dev```
4. ```sudo apt-get install imagemagick libmagickwand-dev```
5. Bundle

## DB Setup

1. ```rake db:create```
2. ```rake db:migrate```