# Welcome to the trixie hpc configuration wiki.

# Getting an account

Accounts can be obtained through the AI4D Program Manager, Kevin Thomson. They will email you a new user account form to collect your information

# Username and Password
Your username and password are the same as your ORANGE RES account. 

# Connecting to the machine
* From within NRC, NRC Researchers can connect directly
    - From the Black Network via ssh, IP address is 167.37.166.96
    - From the Orange Network via ssh, IP address is 167.37.166.96


* From outside NRC, NRC researchers must first connect to the VPN, then ssh to a jump server, and then on to Trixie
    - Black VPN --> Jump server (167.37.161.65) --> Trixie (167.37.166.96)
    - Orange VPN --> Jump server (167.37.161.65) --> Trixie (167.37.166.96)

Multiple ssh sessions can be performed in a single command when available using the SSH jump server optionExternal 

* From outside NRC for External Collaborators
    - There is currently no access

# Running jobs
Jobs on Trixie must be run via the job scheduler. Do NOT run jobs on the headnode. Users who run on the head node risk account suspension. [[Running jobs]]

# Description of the cluster
[[Hardware]]

# Available software
[[Available software]]