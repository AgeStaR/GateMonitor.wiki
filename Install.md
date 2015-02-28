## Install using APT repositories on Debian and Ubuntu.
### Prerequisites
* Advanced Package Tool is installed.
* Root or sudo access to the install machine.
* Python 2.6+ (needed if installing OpsCenter).
* Latest version of Oracle Java SE Runtime Environment (JRE) 8. See Installing Oracle JRE on Debian or Ubuntu Systems.
### Procedure
Steps to Install GateMonitor

Check which version of Java is installed by running the following command in a terminal window:
java -version
Add the Our Community repository to the aptitude repository source list file (/etc/apt/sources.list).

deb http://debian.datastax.com/community stable main

Add the repository key to your aptitude trusted keys.

$ curl -L http://debian.project.com/debian/repo_key | sudo apt-key add -

$ sudo apt-get update
$ sudo apt-get install GateMonitor
