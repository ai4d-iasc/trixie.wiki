# Welcome to the trixie hpc configuration wiki.

# Getting an account

Accounts can be obtained through the AI4D Program Manager, Kevin Thomson. They will email you a new user account form to collect your information.

# Connecting to the machine
- From within NRC
    - You can connect to Trixie on the Black Network through ssh IP address is XX.XX.XX.XX

- From outside NRC
Not currently possible

# Running jobs
[[Running jobs]]

# Description of the cluster
[[Hardware]]
# Available software
See the full page, or on trixie, use the command 

module avail


Access to Trixie is available both internally and externally, via VPN. At this time, the IP address must be used to access the server. A more user friendly DNS name for Trixie is in the works.

Internal Access

Login is via ssh (putty) to address :  

using your research () domain username and password.

167.37.166.96

RESExternal Access via VPNWhen logging in via VPN, users must first log into a as the cluster is not directly available from the VPN zone. To simplify the  jump server (167.37.161.65)
login proccess multiple ssh sessions can be performed in a single command  when available.using the SSH jump server optionExternal 

Access for non-NRC collaboratorsSolutions are being tested to allow external collaborators to access Trixie but they are not yet available and may be somewhat limited.

Partitions and Queues
Currently Trixie is configured with the following partitions:

* JobTesting : 2 nodes : 30 min limit 
Intended to be used for quickly testing and verifying the proper execution of small jobs prior to the submission of larger jobs

* TrixieMain: 29 nodes: 48 hours (2 day) time limit:

Primary partition to be used to run compute 

* jobsItOpsTest: 4 nodes: no time limit
Restricted partition to test configuration changes and upgrades prior to wider deployment
* ItOpsImage: 1 node: no time limit Restricted partition to test imaging of nodes