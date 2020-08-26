### Important information:

This guide is written and tested for the following versions of REDCap and LAMP, and is intended for the purpose of testing LEAP's capabilities with REDCap.

REDCap Version: 9.5.33

LAMP by Bitnami: LAMP 7.4.9-2-r02 (Debian 10)

### Step 1: Download REDCap

Download REDCap: https://community.projectredcap.org/page/download.html

Version: 9.5.33

### Step 2: Setup a LAMP instance on Azure

#### Step 2.1: Create a resource

#### Step 2.2: Search for "LAMP by Bitnami" and hit create

#### Step 2.3: Configure settings
The only thing that needs configuration is the basic settings, the rest is set to default settings:

#### Step 2.4: Create the instance, download the SSH Key
At this point, Azure will deploy all the resources in the new resource group.

### Step 3: Setting up the VM

#### Step 3.1: Make the IP address static

Go to your resource group, then to your VM:

Click on the IP address:

Change the IP configuration to be Static, so that we can use it in LEAP. Hit the save button, and it will reboot the VM automatically.

#### Step 3.2: Configure the NSG

Go back to your resource group, and click on the NSG instance

Click on HTTP, change source to IP Addresses, and enter your source IP. I am restricting access to only my LEAP instance running locally on my computer, therefore I am adding my own IP address (https://www.whatismyip.com to get your public IP)

Repeat this step for HTTPS and SSH to restrict access in a similar manner.

At this point, visit the IP address of the VM and ensure that it loads correctly.

#### Step 3.3: Obtain the PHP My Admin password
https://docs.bitnami.com/azure/infrastructure/lamp/get-started/access-phpmyadmin/

Go to your VM instance -> Boot Diagnostics (left sidebar under Support + troubleshooting)


View the Serial log, and scroll down until you find the PHP password:


#### Step 3.4: Access phpMyAdmin
Finally, we can use an SSH tunnel to use phpMyAdmin

In the terminal:

```
chmod 400 REDCap-1_key.pem
```

```
ssh -N -L 8888:127.0.0.1:80 -i REDCap-1_key.pem adityachinchure@13.66.175.181
```

You can now access phpMyAdmin on `http://localhost:8888/phpmyadmin/`

Login as `root`, with the password you got from the serial log

### Step 4: Setup REDCap 
#### Step 4.1: Create a redcap database

```
CREATE DATABASE IF NOT EXISTS `redcap`;
```

Create a database.

#### Step 4.2: Copy redcap files to the server:

- unzip the downloaded redcap files
- in database.php, update the db username and password to the root user (TODO change this), and also add a string to the salt variable
- clone the leap_connector module into the external modules folder, rename it to `leap_connector_v0`

#### Step 4.3: Now, we can copy those files to the Azure VM

```
scp -i REDCap-1_key.pem -r <PATH TO `redcap` FOLDER> adityachinchure@13.66.175.181:/opt/bitnami/apache2/htdocs/redcap
```








