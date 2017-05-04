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