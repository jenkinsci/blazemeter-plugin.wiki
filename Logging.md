Plugin has two log files, which can simplify debugging process in case of any issues with running test.

`bzm-log` - it contains duplicate of the information from jenkins console

`http-log` - contains plugin - BlazeMeter server communication.

These files are kept in workspace. It's location differs depending on which kind of build(Freestyle job or pipeline) 
is run. 

If you run Freestyle job, than you can use the following url:
`http://<jenkins-host>/job/<job-name>/ws/<build-number>/`

In case of pipeline, do the following to find log files.
- go to `http://<jenkins-host>/job/<job-name>/<build-number>/flowGraphTable/`

Than in `Step` table click at `Allocate node:Start`

After that - switch to `Workspace` and get into <build-number> folder.