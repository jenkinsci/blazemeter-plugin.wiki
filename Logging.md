Plugin has two log files, which can simplify debugging process in case of any issues with running test.

`bzm-log` - it contains duplicate of the information from jenkins console

`http-log` - contains plugin - BlazeMeter server communication.

These files are kept in workspace. It's location differs depending on which kind of build(simple job or pipeline) 
is run. 