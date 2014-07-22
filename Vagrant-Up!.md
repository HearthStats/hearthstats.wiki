We recently added Vagrant support and this is a quick walkthrough on how to get started.

## Getting into our VM
1. Clone the repo
2. Cd into the repo and type ```vagrant up ```
3. SSH into the VM by typing ``` vagrant ssh```
4. Cd into ```/vagrant```

## Setup Rails
1. ```Bundle```
2. ```rake db:create```
3. ```rake db:migrate```
4. ```rake db:seed```

**Done!**

To learn more about Vagrant, check out their [documentation](https://docs.vagrantup.com/v2/)