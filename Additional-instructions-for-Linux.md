Here you'll find specific instructions to help you install and run Achilles on Linux. At the end of this page you'll find some details specifically for CentOS 6.

# Installing on Linux

1. Make sure your distribution has libcurl-devel and libxml2-devel installed. If not, install as root (or sudo) using your distributions's software installation tool (e.g. yum, apt-get)
 * RCurl: "Cannot find curl-config": Install libcurl4-gnutls-dev or libcurl4-nss-dev, or libcurl4-openssl-dev

2. The R packages available on your distribution's standard repositories often are not the most recent. Follow the instructions at http://www.jason-french.com/blog/2013/03/11/installing-r-in-linux/ to install the latest R packages.

3.	Ensure you have installed sun java Version 6 (the current Version 8 doesn't work). The open-source versions of Java do not seem to work.
Each Linux distro has different instructions for how to do this. 
 * For Centos: installing Java 6u45:
http://www.if-not-true-then-false.com/2010/install-sun-oracle-java-jdk-jre-6-on-fedora-centos-red-hat-rhel/
 * For Ubuntu 14.04 & 18.04:  
   * Download  *jdk-6u45-linux-<system_architecture>.bin* from Oracle webpage https://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase6-419409.html  
   * Follow these instructions: http://ubuntuhandbook.org/index.php/2014/02/install-oracle-java-6-7-or-8-ubuntu-14-04/
 * {Other Linux users -- please add URL for installing Oracle/Sun java for your distro here}
 * After installation, run (from a shell):
1.	sudo R CMD javareconf
2.	Restart R

4.	Getting around installation issues with rJava. 
Before loading from any of the github packages, execute the following command in R:
 * install.packages('rJava',' .libPath()[1], 'http://www.rforge.net/')
There is a period in front of libPath()
 * From: http://stackoverflow.com/questions/13375636/install-rjava-on-centos (last posting by purnendumaity on December 30, 2012)
 * See also (for Ubuntu): http://stackoverflow.com/questions/3311940/r-rjava-package-install-failing

5.	CentOS uses SELinux permission, which causes issues with "Permission Denied" to AchillesWeb files. See https://wiki.apache.org/httpd/13PermissionDenied

For how to fix: see http://wiki.centos.org/HowTos/SELinux
* chmod -R +x /var/www/localhost
* chcon -Rv --type=httpd_sys_content_t /var/www/localhost



# Running Achilles on Linux

1.	Full syntax for createConnectionDetails (for postgresql -- where database is omop, schema is omop, and user is achilles and password is achilles) is:
connectionDetails <- createConnectionDetails(dbms="postgresql",server="localhost/omop",port="5432",
                                         schema="omop",user="achilles",password="achilles") 

Type in R: ?createConnectionDetails for full syntax




 
# Key additional URLs specifically for installing Achilles on Centos 6

1.	Installing CentOS as a guest OS in VirtualBox:
 * http://wiki.centos.org/HowTos/Virtualization/VirtualBox/CentOSguest
 * http://stackoverflow.com/questions/22410780/can-not-install-guest-additions-in-virtualbox-for-centos-6-guest

2.	Installing RPMForge repository in RHEL/CentOS 6,5,4
 * http://www.tecmint.com/install-and-enable-rpmforge-repository-in-rhel-centos-6-5-4/

3.	Installing a GUI on Centos server:
 * http://www.comfortvps.com/VPS/How-Install-Setup-Desktop-KDE-GNOME-VNC-CentOS-6-Linux.html

4.	Installing R
 * http://blogs.helsinki.fi/bioinformatics-viikki/documentation/getting-started-with-r-programming/installingrlatest/
 * http://www.jason-french.com/blog/2013/03/11/installing-r-in-linux/

5.	Installing Postgres with PG 9.3:
 * https://wiki.postgresql.org/wiki/YUM_Installation

6.	Installing PGAdmin3 Version 1.18 (needed for PG 9.3):
 * http://yum.postgresql.org/9.3/redhat/rhel-6-x86_64/repoview/pgadmin3_93.html

7.	Tutorials for installing web server on basic Centos image
(skip MySQL, we use Postgresql)
 * http://www.servermom.org/complete-newbie-guide-to-build-centos-server-to-host-websites/
 * yum install php-pgsql for php postgres support
