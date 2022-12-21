## Working with SonarQube


* Download [Sonar Scanner](https://docs.sonarqube.org/9.6/analyzing-source-code/scanners/sonarscanner/)
* Config file `conf/sonar-scanner.properties`
```
sonar.host.url=http://206.189.84.150
```

* Run
```
// Set proxy
$set SONAR_RUNNER_OPTS="-Dhttp.proxyHost=myproxy -Dhttp.proxyPort=80"

// Run sonar-scanner
$sonar-scanner
```