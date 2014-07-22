We recently added Vagrant support and this is a quick walkthrough on how to get started.

**First of all, download Vagrant [here.](https://www.vagrantup.com/downloads.html)**

## Getting into our VM
1. Clone the repo
2. Cd into the repo and type ```vagrant up ```
3. SSH into the VM by typing ``` vagrant ssh```
4. Cd into ```/vagrant``` once you are inside the VM

## Setup Rails
1. ```Bundle```
2. ```rake db:create db:migrate db:seed```

**Done!**

To learn more about Vagrant, check out their [documentation](https://docs.vagrantup.com/v2/)