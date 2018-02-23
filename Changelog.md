#### v4.0 - 23.02.2018

* Migration to [blazemeter-api-client](https://github.com/Blazemeter/blazemeter-api-client) 
  * **complete old keys deprecation;**  
* Combining `bzm-log` file with `http-log` file; Resulting file will have name `bzm-log`.  
  See [Logging](https://github.com/jenkinsci/blazemeter-plugin/wiki/Logging)  for the file location.  
* `Fixed`: Snippet generator for Jenkins pipeline.  
* JDK 7 back-compatibility.  
Verification environment: Jenkins 2.89.3  

#### v3.1 - 27.11.2017

- `Added`: `workspace` selector to job configuration: users can select BlazeMeter workspace to fetch tests from.
- `Added`: `average throughput` and `90% response time` metrics to aggregate report;
- Aggregate report values are rounded to 2 decimal places;
 
Verification environment: Jenkins 2.73.2 LTS  

#### v3.0 - 30.08.2017

[new BlazeMeter api-keys support](https://guide.blazemeter.com/hc/en-us/articles/115002213289-BlazeMeter-API-keys)  
Verification environment: Jenkins 2.60.2 LTS  
NOTE: While plugin still can work with old keys, we strictly recommend to migrate to new api-keys.

#### v2.8 - 20.04.2017

[Pipeline](https://jenkins.io/doc/book/pipeline/) support;

#### v2.7 - 24.11.2016

Job DSL support;
[OkHttp](https://square.github.io/okhttp/) migration;

#### v2.6 - 25.09.2016

sort test drop-down alphabetically;
do 3 re-tries if received 500 from server;

#### v2.5 - 04.07.2016

full master/slave support - BZM job will be completely executed at JVM of selected node(master or slave).

#### v2.4 - 02.06.2016

using native jenkins interface for proxy configuration. 
      Go to "Manage Jenkins" -> "Manage Plugins" ->"Advanced".  
      These proxy settings are used both by jenkins & plugin.

support master/slave configuration
doing 3 retries while downloading jtl report: connection timeout - 10,30,90 s.
ability to send jmeter-properties to session;
ability to send report notes to master session;
ability to set path to jtl report(jenkins variables are respected)
ability to set path to junit report(jenkins variables are respected)
       Last four settings are available under "Advanced" button.

#### v2.3

proxy server support. Proxy setting are available in "Manage Jenkins" -> "Configure System".

#### v2.2.1

FIXES:
set default value for 'serverUrl';
default value will be used if  'serverUrl' was left empty;

#### v2.2

FIXES:
download reports if test finished with failures;
empty userKey validation;
build will be failed if test was terminated on booting stage; 

#### v2.1

FIXES: minor;

#### v2.0

FEATURE: Plugin now supports Blazemeter 3.0 tests
FEATURE: Plugin now supports JSON tests

#### v1.08

FIXES: Aggregate results more accurate, and handle errors better.

#### v1.07

FIXES: API calls handle errors better.

#### v1.06

Minor release.

#### v1.05

FEATURE: Plugin now supports proxy settings defined in: Jenkins/plugins/advanced.

#### v1.04

FEATURE: Multiple UserKeys can be inserted via the "Credentials Plugin".

#### v1.02

FIXES: Main JMX file uploads correctly.

#### v1.01

FEATURE: Binary files now available for upload in data directory.
FIXES: Main JMX file now set correctly.
FIXES: Some graphical tweaks to the report page.
CHANGES: Test duration override has 3 hours set by default, not 20 minutes.
CHANGES: Test list populated by last updated.
CHANGES: Report page has no need for the user to be logged in to BlazeMeter.

#### v1.0(02.06.2016)

First release.