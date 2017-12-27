Plugin has `bzm-log` file, which can simplify debugging process in case of any issues with running test.  
These file is kept in workspace. It's location differs depending on which kind of build(Freestyle job or pipeline) 
is run. 

If you run Freestyle job, than you can use the following url:
`http://<jenkins-host>/job/<job-name>/ws/<build-number>/`

In case of pipeline, do the following to find log files.
- go to `http://<jenkins-host>/job/<job-name>/<build-number>/flowGraphTable/`
- in `Step` table click at `Allocate node:Start`
- switch to `Workspace` and get into `build-number` folder.