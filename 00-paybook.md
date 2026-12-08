## different modules and their use cases ##
    use case                        module 
 IP valid or not                ansible.utils.ipv4
 ping the server                ansible.builtin.ping 
 print any data                 ansible.builtin.debug
 package installation           ansible.builtin.package
 any service related            ansible.builtin.service
 shell module                   ansible.builtin.shell 
 command module                 ansible.builtin.command
 user  related tasks            ansible.builtin.user
 copy any data                  ansible.builtin.copy
 dnf                            ansible.builtin.dnf
 replace any data in file       ansible.builtin.replace
 create directory               ansible.builtin.file
 register                       taking the output from any command executed and storing in it.
 dynamically pass variables     ansible.builtin.set_fact
 conditions                     when 
 loops                          loop --> "item" keyword
 filters/funxtions              VAR_NAME | filter
 list starts with                -/ [
 dictonary/map  starts with       {
    

 playbook is nothing but list of plays, we can write multiple plays in one playbook 
 


