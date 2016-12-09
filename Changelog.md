#### v2.7

Job DSL support;


    job('bza-from-dsl'){
       steps{
         blazeMeterTest{
           jobApiKey 'value-of-your-key-that-is-present-in-credentials'
           testId 'testId-existing-on-server'
           notes 'x\nc\nu\ni'
            /** this note is equal to
            x
            c
            u
            i
            **/
           sessionProperties ''
           jtlPath ''
           junitPath ''
           getJtl false
           getJunit false

         }
       }
    }

OkHttp migration;

#### v2.6

sort test drop-down alphabetically;
do 3 re-tries if received 500 from server;

#### v2.5

full master/slave support - BZM job will be completely executed at JVM of selected node(master or slave).

#### v2.4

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

#### v1.0

First release.