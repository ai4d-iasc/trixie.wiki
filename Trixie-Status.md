# Current Trixie Operational Status

## Upcoming Planned Downtime

***
### Update 2 - June 28, 2021

Due to unforeseen complications the maintenance period must be extended. An update will be sent out when the cluster becomes available.  

### Update 1 - June 23, 2021

It has become necessary to add a firmware update to this maintenance window for the Mellanox switches.  This will cause the GPFS file system to become unavailable forcing us to shutdown the cluster entirely.  All jobs in the queue at the start of the maintenance period will likely be lost.

Sorry for any inconvenience and let us know if you have any questions or concerns. 

***

We are planning a period of scheduled downtime for the Trixie-AI4D cluster on **Monday June 28th from 8:00am to 4:00pm EDT**.  We do not expect to actually need the full 8 hours though and will send out a message when the cluster is back online. 

This will allow a few maintenance tasks to be performed that would interrupt service. These tasks include modifying the partition structure on the primary head node as well as some security patching.  

Please let us know if you have any questions or concerns about this downtime.  We will do our best to maintain the job queue during the maintenance.  

## Current Issues / Outages

None at this time

## Past Events / Incidents
- [RESOLVED - downtime completed successfully] - A period of downtime for the Trixie (AI4D) cluster is being scheduled for **Monday, May 17th from 8:00 am - 6:00 pm EDT**. Due to a hardware issue on the storage array there will need to be a scheduled maintenance period as per the vendors recommendation. Please note that the nature of the maintenance will require all jobs in the queue to be terminated at the start of the maintenance window.  
- [RESOLVED - nodes back in main queue] - Compute nodes cn110 and cn125 have been taken out of the main queue to troubleshoot GPU issues
- [RESOLVED - downtime completed successfully] - A period of downtime for the Trixie (AI4D) cluster is being scheduled for **Monday, April 19th from 9:00am-3:00pm**. 
Due to the nature of the maintenance all jobs in the queue will be terminated at the start of the maintenance window.
- [RESOLVED] - December 17 - We are currently experiencing issues with Trixie head node performance as detailed in [#35](https://github.com/ai4d-iasc/trixie/issues/46) Investigation pending.

## Notes

