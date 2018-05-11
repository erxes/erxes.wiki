# Recommended OS
Since Erxes is a web application, there should be no issue on any system you use. Unless one of the required sofware is not supported on your system (MongoDB, NodeJS, Redis). Redis server is not officially supported on Windows system, but there are numbers of windows port. Suggested version: https://github.com/MicrosoftArchive/redis

# Server hardware requirements
Erxes app servers will run on minimum of 1GB of RAM. React compile will most likely fail on less available ram.
CPU and HDD/SSD IO usage is pretty dependent on server's activity.
Currently 4gb of standard Digital Ocean's VPS is handling hundreds of concurrent connections.