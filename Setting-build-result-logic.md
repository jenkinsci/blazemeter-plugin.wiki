Plugin is using `/ci-status` request for setting build result.
Depending on this request, plugin sets one of the available in jenkins build result: 

`SUCCESS`
This status is set in next cases:
- test has no thresholds;
- test has thresholds and they were not violated;

`UNSTABLE`

`FAILURE`
This status is set in next cases:
- test has thresholds and they were violated;
- test has no thresholds,
- jenkins job got error on `/test/start` request;