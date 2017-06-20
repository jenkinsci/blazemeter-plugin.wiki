Plugin is using `/ci-status` request for setting build result.
Depending on this request, plugin sets one of the available in jenkins build result: 

`SUCCESS`
This status is set in next cases:
- test has no thresholds;
- test has thresholds and they were not violated;
- there were no errors in `ci-status` response;

`UNSTABLE`
- test was completed successfully, but there were errors in `/ci-status` response;

`FAILURE`
This status is set in next cases:
- test has thresholds and they were violated;
- test has no thresholds, but there were specific errors in `/ci-status` response:
  - `"errors":[{"code": 70404,"message": "Session ended without load report data","details": null}]`    
  - `"errors":[{"code":0,"Message":"Not enough resources"}]`
 
- jenkins job got error on `/test/start` request;
- jenkins job got `UNSTABLE` status due to errors, but their were one of possible reasons, which caused `FAILURE`. E.g. `FAILURE` overrides `UNSTABLE` in all cases.