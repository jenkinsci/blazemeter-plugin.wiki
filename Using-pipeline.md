    node('master') {
        stage ('BlazeMeter test'){
        blazeMeterTest jobApiKey:'12z',
        serverUrl:'https://a.blazemeter.com',
        testId:'53',
        notes:'',
        sessionProperties:'',
        jtlPath:'',
        junitPath:'',
        getJtl:false,
        getJunit:false
        }
    }

`jobApiKey` can be obtained from [BlazeMeter account](https://a.blazemeter.com/app/#/settings/personal)

`serverUrl` is required and should be equal to the value from `Manage Jenkins`->`Configure system`(`https://a.blazemeter.com` by default).

`testId` - testId of desired test.

`notes` - put here any text that you want add as a mark to test report.

`sessionProperties` - it's possible to add jmeter properties to test session. Add them in 
`<key1=value1,key2=value2>` format, Jenkins variables will be resolved into actual values.

`jtlPath` - path for JTL artifacts to be saved to.

`junitPath` - path for junit report to be saved to.

`getJtl` - true/false.

`getJunit` - true/false.
