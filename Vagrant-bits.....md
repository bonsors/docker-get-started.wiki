I'm not going to rewrite the world- but a few pointers help. I really like Vagrant.
Get it here: it's pretty well documented.

https://www.vagrantup.com/


Running a `vagrant up` should give you four VMs like so

    vagrant status
    Current machine states:
    
    master                    running (virtualbox)  
    slave1                    running (virtualbox)
    slave2                    running (virtualbox)
    slave3                    running (virtualbox)


To change the memory for the manager or workers modify the modifyvm lines.


Creation of the master will create two files containing manager and worker tokens. 
The slave nodes are build using the worker tokens. 
If you fancy having more than one master then create a new VM with a different IP address and use a `cat /vagrant/tokenmaster` to set it up. 