# Welcome to the trixie hpc configuration wiki

# Trixie - not just an GPU Cluster

The name for this AI GPU cluster comes from a very inspirational women [Beatrice "Trixie" Helen Worsley](https://en.wikipedia.org/wiki/Beatrice_Worsley) who helped shape the state of computer science in Canada and abroad. She even worked briefly for the National Research Council of Canada in the late forties.

# Trixie availability

Trixie is designated for collaborative research in support of the NRC AI4D Challenge Program.  It is also available for the NRC Pandemic Response (COVID) Challenge Program and some other internal NRC research initiatives on a prioritized basis.  Access is managed via projects where project participants who need access to Trixie (internal and external to NRC) are specified as part of the Trixie access request.  NRC participants must be employees of NRC or NRC volunteer visitors with current agreements at NRC.  External users must be a principle investigator (PI) named in a grant, contribution and/or collaborative agreement with NRC, or be a student, post doc, or research associate directly supervised by that PI.

Trixie access requests can be completed by the NRC PI in consultation with their external collaborators.  Access will only be granted for approved NRC (internal or collaborative) projects.

The access request form will be made available via this wiki in the near future.  In the meantime, the form can be requested from the AI4D program director, Kevin Thomson.

# Getting an account

Accounts will be generated as required based on approved Trixie access request forms.  If you have an approved access request, but have not received account information, you can contact the AI4D Program Director, Kevin Thomson for assistance.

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
