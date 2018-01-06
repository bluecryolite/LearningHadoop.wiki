**Prepare**   
login Ubuntu by account of root. 

**Using RSA:**   
1. Change "PermitRootLogin prohibit-password" to "**PermitRootLogin yes**" in **/etc/ssh/sshd_config**.   
Then restart the service of sshd(<span style="color:blue">service sshd restart</span>)

2. Create RSA:   
<span style="color: blue">ssh-keygen -trsa -P'' -f/root/.ssh/id_rsa</span>

3. Append Pub Key to authorized file:   
<span style="color: blue">ssh-copy-id -iid_rsa root@localhost</span>   
Need input password for root once in processing.

4. Verify SSH without password:   
<span style="color: blue">ssh localhost</span>   
Success by showing SSH into without password.

**Using DSA:**   
1. Change "PermitRootLogin prohibit-password" to "**PermitRootLogin yes**" in **/etc/ssh/sshd_config**, and add the line of "**PubkeyAcceptedKeyTypes=+ssh-dss**" into it.   
Then restart the service of sshd(<span style="color: blue">service sshd restart</span>)

2. Create DSA:   
<span style="color: blue">ssh-keygen -tdsa -P'' -f/root/.ssh/id_dsa</span>

3. Create the file named **config** at **/root/.ssh**.   
Then add the line of "**PubkeyAcceptedKeyTypes=+ssh-dss**" into it.

4. Append Pub Key to authorized file:   
<span style="color: blue">ssh-copy-id -iid_dsa root@localhost</span>   
Need input password for root once in processing.

5. Verify SSH without password:   
<span style="color: blue">ssh localhost</span>   
Success by showing SSH into without password.