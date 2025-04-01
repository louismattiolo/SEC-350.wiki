## What is OSQuery? 
OSQuery is a free open source tool that collects infomation about your computer and stores it in a database that can be accessed using SQL queries. It was originally developed by Facebook and is now maintained by the open-source community. It's commonly used for security monitoring, incident response, and system auditing. Instead of writing scripts to check system info, you can just run SQL queries to get data about processes, users, networks, and more!

# Installing OSQuery

1. **Install yum-utils**

    ```sudo yum install yum-utils ```

2. **Import osquery GPG Key**

    ```sudo curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery```

3. **Add osquery repository**

    ```sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo```

4. **Enable osquery repository**

   ```sudo yum-config-manager --enable osquery-s3-rpm-repo```

5. **Install osquery**

   ```sudo yum install osquery```

6. **Verify Install**

   ```osqueryi --version```

***

## Using OSQuery 

OSQuery runs as a daemon (osqueryd) or an interactive shell (osqueryi), that allow you to query various aspects of the system. OSQuery collects data by exposing OS internals as virtual tables that can be used with SQL. So Now that we have OSQuery installed lets see how we can use SQL commands to interact with our machines.


1. **To start OSQuery:**

    ```sudo systemctl start osqueryd```

2. **To start the virtual database**

   ```Sudo osqureiy``` 
The output should look like this 

![image](https://github.com/user-attachments/assets/967f4abb-7453-48d9-923c-2ed30da6564e)<br>
Now, you’re in the interactive shell, where you can run queries.



### Basic Commands


1. **To see all available tables in osquery, run:** ```.tables```

>    This lists all system tables that osquery can query, such as processes, users, listening_ports, file, etc.


2. **To check basic system information, use:**
    ```SELECT * FROM system_info;```
    
> This is useful for quickly identifying the system's architecture, hostname, and model.

3. **To view all currently logged-in users:**
    ```SELECT * FROM logged_in_users;```
> Useful for tracking active users on a system and detecting unauthorized access.

4. **Checking Running Processes** 
   ```SELECT pid, name, path FROM processes LIMIT 5;```
> Helps identify running applications, locate potential malware, or check if critical processes are active.


**To exit osquery, simply type:** ```.exit```<br>
or press **Ctrl + D.**

Now that we’ve explored some basic queries, let’s move on to setting up osquery with Wazuh for real-time security monitoring and log analysis.

***

# Configuring OSQuery with Wazuh-Agent

Now let's set up a configuration file. Edit the osquery configuration file ```/etc/osquery/osquery.conf```. Here is the configuration file I used 
```json
{
    "options": {
        "utc": "true"
    },
    "schedule": {
        "logged_in_users": {
            "query": "SELECT * from logged_in_users WHERE type = 'user';",
            "interval": 60
        },
        "process_with_open_port": {
            "query": "SELECT processes.name, listening_ports.port FROM processes INNER JOIN listening_ports ON processes.pid = listening_ports.pid WHERE port != 0;",
            "interval": 60
        }
    }
}
```
### Breakdown of the Configuration:

**Logged-in Users Query:**

```json
"logged_in_users": {
    "query": "SELECT * from logged_in_users WHERE type = 'user';",
    "interval": 60
}
```
This query will run every 60 seconds and retrieves details of logged-in users with the type `'user'`

**Process with Open Port Query:**

```json
"process_with_open_port": {
    "query": "SELECT processes.name, listening_ports.port FROM processes INNER JOIN listening_ports ON processes.pid = listening_ports.pid WHERE port != 0;",
    "interval": 60
}
```
Every 60 seconds this query checks which processes are listening on network ports.<br>
***

After you have created your conf file, **make sure the osquery daemon is enabled and will boot on start up.** ```sudo systemctl enable --now osqueryd```
<br>

We will also need to make an adjustments to the Wazuh configuration file in order to enable osquery integration. Navigate over to ```/var/ossec/etc/ossec.conf``` and find the osquery integration line. Change it to be enabled.

```XML
<!-- Osquery integration -->
<wodle name="osquery">
    <disabled>no</disabled>
```
Update the disabled line to "no" to activate the osquery integration within Wazuh.


***
# Enabling OSQuery with Wazuh 

Head over to the Wazuh GUI webpage. Go to ```Settings > Modules > Threat Detection & Response``` and enable OSQuery:
<br><br>
![image](https://github.com/user-attachments/assets/7332d920-b05f-42ec-8972-ab3b3d41800f)
![image](https://github.com/user-attachments/assets/dee40962-fdef-4cf4-ae59-f5a78af64500)

Restart the Wazuh-Agent on the machine to apply the changes:
```sudo systemctl restart wazuh-agent```


***
# Viewing Osquery logs 

Head over to ```Modules > osquery```

![image](https://github.com/user-attachments/assets/52b6867b-349e-4c19-83ac-44cf63310534)

And here you will find all your osquery logs

![image](https://github.com/user-attachments/assets/d89f21b6-7cfd-4f73-a521-669ee4cd3ec9)


***
## [DEMO VIDEO ](https://drive.google.com/file/d/1U335gOub-S5BODG0GS6WOXZzHvObk67i/view?usp=sharing)
***

For further learning and deeper insights, consider exploring these resources:

OSQuery docs are well written and very useful
[https://osquery.readthedocs.io/en/stable/installation/install-linux/](https://osquery.readthedocs.io/en/stable/installation/install-linux/) 

Wazuh community is great help! 
[https://wazuh.com/community/](https://wazuh.com/community/)

More Wazuh Documentation!!
[https://documentation.wazuh.com/current/user-manual/capabilities/system-inventory/osquery.html](https://documentation.wazuh.com/current/user-manual/capabilities/system-inventory/osquery.html)