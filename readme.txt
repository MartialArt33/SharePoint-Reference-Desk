SHAREPOINT REFERENCE DESK (SRD)
===============================
The SRD is the published reference site for SharePoint procedures and process documentation. The index.html file immediately opens SharePoint_Reference_Desk.html, the site's starting page. Make changes only in the local OneDrive-synced working copy, then publish the complete folder with the sync script. Do not edit the production folder directly.

===============================================================================
FOLDERS AND PUBLISHING FLOW
===============================================================================

[Authorized master source in SharePoint]
                  ^
                  | OneDrive sync
                  v
[Local working copy - MAKE UPDATES HERE]
                  |
                  | Run latest PublishedPages_Sync-eniac-svr script
                  | One-way mirror: add, update, and delete
                  v
[Published folder on eniac-svr]
                  |
                  v
[SRD website]
                  |
                  v
[SharePoint Reference Desk starting page]

ADDRESSES - IN FLOW ORDER
1. Authorized master source:
   https://siliconfallsorg.sharepoint.com/sites/CityHallITDept/SharePoint/SharePoint%20Procedures/Process-Root

2. Local working copy:	>>>>>>>>>>>>>>>>>>>>>>>  [MAKE UPDATES HERE]  <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<
   %OneDriveCommercial%\IT - SharePoint Stuff\SharePoint Procedures\Process-Root

3. Publishing script (use the latest version-numbered copy if one exists):
   %OneDriveCommercial%\IT - SharePoint Stuff\SharePoint Procedures\Process-Root\Supporting Files\Scripts\PublishedPages_Sync-eniac-svr.ps1

4. Published folder:
   \\eniac-svr\itreference$\SRD

5. SRD website:
   https://eniac-svr/itreference/SRD

6. Starting page:
   https://eniac-svr/itreference/SRD/SharePoint_Reference_Desk.html
