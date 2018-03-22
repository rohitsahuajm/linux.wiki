Welcome to the linux wiki!


About Spacewalk
Spacewalk is a free, open source Linux management system. It is upstream community project for Red Hat Satellite server. Using Spacewalk, we can deploy, manage and update packages to Red Hat derived distributions like CentOS, Fedora, and Scientific Linux etc. It has a cool web interface that will help us to view the status of software updates in the clients and initiate update actions. Spacewalk provides provisioning capabilities that enables you to kickstart provision systems and manage and deploy configuration files. It also has virtualization capabilities to enable you to provision, control, manage, and monitor virtual KVM and Xen guests.

Spacewalk Proxy, the upstream version of Red Hat Satellite Proxy product, connects to your central Sapcewalk server and caches the contents from the Central server. Then, it distributes the contents to various geographical locations and reduces the load of the Central Spacewalk server. So, eventually, it reduces the downtime and increases the download speed for the client systems.

In this tutorial let us see how to install spacewalk and how to configure it in CentOS 7 64bit server. The same steps will work on Fedora and Scientific Linux distributions.

Features
Using Spacewalk, you can:

Inventory your systems (hardware and software information) ;
Install and update software on your systems ;
Collect and distribute your custom software packages into manageable groups ;
Provision (kickstart) your systems ;
Manage and deploy configuration files to your systems ;
Provision and start/stop/configure virtual guests ;
Distribute content across multiple geographical sites in an efficient manner ;
And many.
Install Spacewalk in CentOS 7
My testing machine details are given below:

Operating System : CentOS 7 minimal installation ;
Hostname : spaceblr.cltp.com ;
IP Address : 172.17.12.155

#echo "172.17.12.155 spaceblr.cltp.com" >> /etc/hosts

Before installing Spacewalk, we need to add some additional repositories that will help us to get some important dependencies which are not available in the Spacewalk official repository.

First, add EPEL repository:
Run the following command from your terminal to add and enable EPEL repository:

#yum install epel-release

Add JPackage repository:
Run the following command from your Terminal to add JPackage repository:

#cat > /etc/yum.repos.d/jpackage-generic.repo << EOF
[jpackage-generic]
name=JPackage generic
#baseurl=http://mirrors.dotsrc.org/pub/jpackage/5.0/generic/free/
mirrorlist=http://www.jpackage.org/mirrorlist.php?dist=generic&type=free&release=5.0
enabled=1
gpgcheck=1
gpgkey=http://www.jpackage.org/jpackage.asc
EOF

Add Spacewalk repository:
Add Spacewalk official repository as shown below depending upon the distribution you use. As of writing this tutorial, the latest Spacewalk version was 2.3.

On RHEL/CentOS 7:

#rpm -Uvh http://yum.spacewalkproject.org/2.3/RHEL/7/x86_64/spacewalk-repo-2.3-4.el7.noarch.rpm

Since, I am using CentOS 7, I added the Spacewalk repository for CentOS 7.

Now, update the repository lists using command:

#yum repolist && yum update

Install database server:
Spacewalk needs a database server to store it’s primary data. By default, Spacewalk uses an embedded PostgreSQL database and Spacewalk.

#yum install spacewalk-setup-postgresql spacewalk-postgresql postgresql-server


Configure Firewall:
After installing Spacewalk, you need to allow few ports via your Firewall and router.

#firewall-cmd --permanent --add-service=http ; firewall-cmd --permanent --add-service=https ; firewall-cmd --reload

Also, add port 5222 if you want to push actions to client machines and 5269 for push actions to a Spacewalk Proxy, 69 udp if you want to use tftp.

Then we need to setup the PostgreSQL initial database:

#postgresql-setup initdb

Edit the file /var/lib/pgsql/data/pg_hba.conf and add the following entries before the first ones:

local spacewalkdb spacewalk md5
host  spacewalkdb spacewalk 127.0.0.1/8 md5
host  spacewalkdb spacewalk ::1/128 md5
local spacewalkdb postgres  ident
And start the service:

#service postgresql start
Next, we need to setup our PostgreSQL database. In order to do that, swith to user "postgres" like that:

#su postgres -

And create the database:

-bash-4.2$ PGPASSWORD=spacewalkpass
-bash-4.2$ createdb spacewalkdb
-bash-4.2$ createlang plpgsql spacewalkdb
createlang: language "plpgsql" is already installed in database "spacewalkdb"
-bash-4.2$ createuser -P -sDR spacewalk
Enter password for new role: spacewalkpass
Enter it again: spacewalkpass
-bash-4.2$ exit

The installation part is over. Let us go and configure Spacewalk server.

Configure Spacewalk server

Your Spacewalk server must have a valid FQDN spaceblr.cltp.com .


Also, during Spacewalk configuration, you’ll be asked to enter a password for the Spacewalk database user. Please don’t use ‘#’ (number sign/pound/hash) and ‘@’ in your database password otherwise installation will fail.

Well, run the following command to configure the Spacewalk server:

#spacewalk-setup --disconnected

Sample output:

* Setting up SELinux..
** Database: Setting up database connection for PostgreSQL backend.
** Database: Installing the database:
** Database: This is a long process that is logged in:
** Database: /var/log/rhn/install_db.log
*** Progress: ###
** Database: Installation complete.
** Database: Populating database.
*** Progress: ############################
* Configuring tomcat.
* Setting up users and groups.
** GPG: Initializing GPG and importing key.
** GPG: Creating /root/.gnupg directory
You must enter an email address.
Admin Email Address? rohit.sahu@cltp.com ## Enter your Email ##
* Performing initial configuration.
* Activating Spacewalk.
** Loading Spacewalk Certificate.
** Verifying certificate locally.
** Activating Spacewalk.
* Configuring apache SSL virtual host.
Should setup configure apache's default ssl server for you (saves original ssl.conf) [Y]? ## Press Enter ##
** /etc/httpd/conf.d/ssl.conf has been backed up to ssl.conf-swsave
* Configuring jabberd.
* Creating SSL certificates.
CA certificate password?  ## Enter certificate password ##
Re-enter CA certificate password? ## Re-enter theassword ##
Organization? cleartrip  ## Enter your Organization ##
Organization Unit [spaceblr.cltp.com]?   ## Verify your hostname and press Enter ##
Email Address [spaceblr.cltp.com]?  ## Enter your Email Id ##
City? Erode  ## Enter city ##
State? Tamilnadu  ## Enter your state ##
Country code (Examples: "US", "JP", "IN", or type "?" to see a list)? IN ## Enter Country code ##
** SSL: Generating CA certificate.
** SSL: Deploying CA certificate.
** SSL: Generating server certificate.
** SSL: Storing SSL certificates.
* Deploying configuration files.
* Update configuration in database.
* Setting up Cobbler..
Cobbler requires tftp and xinetd services be turned on for PXE provisioning functionality. Enable these services [Y]?  ## Press Enter ##
* Restarting services.
Installation complete.

Visit https://spaceblr.cltp.com to create the Spacewalk administrator account.
Spacewalk server has been configured now. Now, let us go ahead and set up the password for the Spacewalk administrator account.

Open up your web browser and navigate to https://spaceblr.cltp.com/ or https://ip-address/.

Enter the administrator account name, password, first name, last name and Email address etc. Then, click Create Login button.

Spacewalk - Create First User - admin

Now, you’ll be pleased with Spacewalk administrator dashboard.

At this stage, you have successfully installed and configured Spacewalk server in CentOS 7. It is time to use Spacewalk server.

You should be able to visit your Spacewalk web UI by visiting https://. If you get wierd 404 errors like this:

404 Error - File Not Found /rhn/Login.do
Then the issue is with the c3p0 package. You need to downgrade it in order to get it installed from jpackage repository:

#yum -y downgrade c3p0
#service tomcat restart
#service httpd restart