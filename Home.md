## Working with SonarQube


[Sonar Scanner](https://docs.sonarqube.org/9.6/analyzing-source-code/scanners/sonarscanner/)
```
// Set proxy
$set SONAR_RUNNER_OPTS="-Dhttp.proxyHost=myproxy -Dhttp.proxyPort=80"

// Run sonar-scanner
$sonar-scanner
```