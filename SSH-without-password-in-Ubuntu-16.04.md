**Prepare**   
login Ubuntu by account of root. 

**Using RSA:**   
1. Change "PermitRootLogin prohibit-password" to "**PermitRootLogin yes**" in **/etc/ssh/sshd_config**.   
Then restart the service of sshd(_service sshd restart_)

2. Create RSA:   
_ssh-keygen -trsa -P'' -f/root/.ssh/id_rsa_

3. Append Pub Key to authorized file:   
_ssh-copy-id -iid_rsa root@localhost_   
Need input password for root once in processing.

4. Verify SSH without password:   
_SSH localhost_   
Success by showing SSH into without password.

**Using DSA:**   
1. Change "PermitRootLogin prohibit-password" to "**PermitRootLogin yes**" in **/etc/ssh/sshd_config**, and add the line of "**PubkeyAcceptedKeyTypes=+ssh-dss**" into it.   
Then restart the service of sshd(_service sshd restart_)

2. Create DSA:   
_ssh-keygen -tdsa -P'' -f/root/.ssh/id_dsa_

3. Create the file named **config** at **/root/.ssh**.   
Then add the line of "**PubkeyAcceptedKeyTypes=+ssh-dss**" into it.

4. Append Pub Key to authorized file:   
_ssh-copy-id -iid_dsa root@localhost_   
Need input password for root once in processing.

5. Verify SSH without password:   
_SSH localhost_   
Success by showing SSH into without password.