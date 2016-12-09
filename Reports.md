Plugin supports downloading two kinds of reports: junit & jtl.

All reports are saved to ${WORKSPACE} by default, but this behavior can be overriden by setting paths.
Path can contain jenkins variables, which will be resolved into actual values.

 When using plugin with master/agent jenkins configuration, please keep in mind that permissions jenkins have in master filesystem by default differ from agent ones. E.g. if you want to save jtl/junit artifacts outside of $JENKINS_DATA_FOLDER, you should set permissions to 757 for the folder you want to use at master. On remote agent jenkins agent by default has 777 permissions for folder in /home. E.g. if you're using ssh <username>@<ip> for connecting to agent from master, than jenkins agent will have 777 permissions for /home/<username>.

Note, that junit reports are downloaded if thresholds were define in test on server.
