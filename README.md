1\. Create a system user (no login shell, no home directory)

named webapp\_user. This user will own the application files.



sudo useradd -r -s /usr/sbin/nologin -M webapp\_user



2\. Create a system group named webapp\_support.



sudo groupadd -r webapp\_support



3\. Create a regular user named support1. Ensure this user is added to

the webapp\_support group as a secondary group.





sudo useradd support1

sudo usermod -aG webapp\_support support1



4\. Create the following directory tree under /opt/webapp/:



sudo mkdir -p /opt/webapp/bin /opt/webapp/config /opt/webapp/logs



5\. Change the ownership of the entire /opt/webapp/ directory and all its

contents to be owned by the user webapp\_user and the

group webapp\_support



sudo chown -R webapp\_user:webapp\_support /opt/webapp



6\. Set directory permissions so that:

o webapp\_user has full read, write, and execute access to everything.

o Members of the webapp\_support group can:

▪ Read and list contents of the config/ and logs/ directories.

▪ Read files inside config/ and logs/.

▪ Have no access (cannot list, read, or write) to

the bin/ directory.

o All other users on the system (others) must have no access to any

part of /opt/webapp/.



sudo chmod 750 /opt/webapp

sudo chmod 700 /opt/webapp/bin
