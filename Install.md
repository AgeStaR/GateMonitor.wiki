## Install using APT repositories on Debian and Ubuntu.
### Prerequisites
* [Advanced Package Tool](https://ru.wikipedia.org/wiki/Advanced_Packaging_Tool) is installed.
* Root or sudo access to the install machine.
* Latest version of Oracle Java SE Runtime Environment (JRE) 8. See Installing Oracle [JRE](https://ru.wikipedia.org/wiki/Java_Runtime_Environment) on Debian or Ubuntu Systems.

### Steps to Install GateMonitor

Check which version of Java is installed by running the following command in a terminal window:
java -version
Add the Our Community repository to the aptitude repository source list file (/etc/apt/sources.list).

`_deb http://debian.project.com/community stable main_`

Add the repository key to your aptitude trusted keys.

`$ _curl -L http://debian.project.com/debian/repo_key | sudo apt-key add -_`

Update deb repository:

`$ _sudo apt-get update_`

Intall GateMonitor:

`$ _sudo apt-get install GateMonitor_`
