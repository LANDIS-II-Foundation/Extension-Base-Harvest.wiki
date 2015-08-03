## Release History

### Version 3.0 (alpha 1) -- August 2015
* Resolution for GitHub Issue-2 (Time span of subscribed harvests)
* Enable pre-salvage harvest (new stand requirement tied to Base BDA) and using percentage of stands as harvest target
* Fix bug which was impacting the ability of stands to meet the MinTimeSinceLastHarvest requirement. The initial time since harvest wasn’t being initialized correctly
* Resolution for GitHub Issue-4 (Duplicate entries in harvest Summarylog.csv)
* Resolution for GoogleCode Issue-4 (extra info in prescription file)
* Updated the project to use the new multi-file staging scripts in SDK v6 release 6.
* Resolution for GoogleCode Issue-26 (patch-cutting)
* Use NuGet package manager for libraries
* Updates to User Guide
    * Added documentation for PreSalvage and %Stands options
    * Added documentation for Patch-cutting priority
    * Edits from extension owner (Eric G.) from January 2015

### Versions prior to 3.0 
Prior to version 3.0, the source code was committed to Google Code SVN. This repository was converted to GitHub in July 2015 and may be browsed [here](https://github.com/LANDIS-II-Foundation/Extensions-Disturbance/tree/master/base-harvest).