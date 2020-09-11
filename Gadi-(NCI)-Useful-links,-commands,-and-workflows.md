### Useful links
- https://my.nci.org.au/mancini/login (to check accounting, project, remaining budget, etc.)
- https://opus.nci.org.au/display/Help/Preparing+for+Gadi (preliminar user's manual). **NOTE**: do not confuse Gadi with Raijin. The latter one was the old system.  It was decommissioned at the end of 2019.
- https://opus.nci.org.au/display/Help/Gadi+Queue+Limits. We can exploit **at most** 20736 Gadi cores (432 nodes).
I will speak with @sbadiafempar to see how we can augment this threshold.
- NCI help (https://help.nci.org.au/)
- NCI terms and conditions. https://nci.org.au/users/nci-terms-and-conditions-access

### Know-how acquired so far

Use the `nci_account` command to check for the amount of KSUs **used**, granted, etc. 
 
**Disk quota**

In order to check if the amount of files and the total space used by the project members are close to the disk quota. The correct command to analyse the files for the /scratch and /gdata filesystem is:

**nci-files-report**

**lquota**

For the /home filesystem, the following command should work:

**quota -s**

Currently, we have the following limits, in the scratch folder, in our project (bt62):

|         fs   |   Usage  |   Quota  |  Limit  |  iUsage | iQuota | iLimit |
| ------------ | -------- | -------- | ------- | ------- | ------ | ------ |
| bt62 scratch |  44.51GB |  3.0TB   |  6.0TB  |  361138 | 413000 | 826000 |