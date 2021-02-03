## Code base: [PR#6](https://github.com/matthias-epos/dynamic-datamodels/pull/6)
### Test Class: CommonCaseSetup.java

```11:36:43.525 [main] INFO  org.testcontainers.utility.ImageNameSubstitutor - Image name substitution will be performed by: DefaultImageNameSubstitutor (ConfigurationFileImageNameSubstitutor)
11:36:43.560 [main] INFO  org.testcontainers.dockerclient.DockerClientProviderStrategy - Loaded org.testcontainers.dockerclient.UnixSocketClientProviderStrategy from ~/.testcontainers.properties, will try it first
11:36:44.599 [main] INFO  org.testcontainers.dockerclient.DockerClientProviderStrategy - Found Docker environment with local Unix socket (unix:///var/run/docker.sock)
11:36:44.600 [main] INFO  org.testcontainers.DockerClientFactory - Docker host IP address is localhost
11:36:44.646 [main] INFO  org.testcontainers.DockerClientFactory - Connected to docker: 
  Server Version: 20.10.2
  API Version: 1.41
  Operating System: Docker Desktop
  Total Memory: 1988 MB
11:36:45.950 [main] INFO  org.testcontainers.DockerClientFactory - Ryuk started - will monitor and terminate Testcontainers containers on JVM exit
11:36:45.950 [main] INFO  org.testcontainers.DockerClientFactory - Checking the system...
11:36:45.951 [main] INFO  org.testcontainers.DockerClientFactory - ✔︎ Docker server version should be at least 1.6.0
11:36:46.037 [main] INFO  org.testcontainers.DockerClientFactory - ✔︎ Docker environment should have more than 2GB free disk space
11:36:46.060 [main] INFO  🐳 [mstrepos1/dynamic_datamodels:oracle] - Creating container for image: mstrepos1/dynamic_datamodels:oracle
11:36:46.152 [main] INFO  🐳 [mstrepos1/dynamic_datamodels:oracle] - Starting container with ID: 048be2f92c6d8bb2790af4fec4beb22a776ff609bce2f9690a6513e358015a6c
11:36:46.440 [main] INFO  🐳 [mstrepos1/dynamic_datamodels:oracle] - Container mstrepos1/dynamic_datamodels:oracle is starting: 048be2f92c6d8bb2790af4fec4beb22a776ff609bce2f9690a6513e358015a6c
11:47:34.606 [main] INFO  🐳 [mstrepos1/dynamic_datamodels:oracle] - Container mstrepos1/dynamic_datamodels:oracle started in PT10M51.093S
11:47:34.606 [main] INFO  🐳 [mstrepos1/dynamic_datamodels:postgres] - Creating container for image: mstrepos1/dynamic_datamodels:postgres
11:47:34.777 [main] INFO  🐳 [mstrepos1/dynamic_datamodels:postgres] - Starting container with ID: 9b6789c5ab163d45cb63e6898cc0a6e29f43190f9397f6f0a646d80e8b790192
11:47:35.373 [main] INFO  🐳 [mstrepos1/dynamic_datamodels:postgres] - Container mstrepos1/dynamic_datamodels:postgres is starting: 9b6789c5ab163d45cb63e6898cc0a6e29f43190f9397f6f0a646d80e8b790192
11:47:37.063 [main] INFO  🐳 [mstrepos1/dynamic_datamodels:postgres] - Container mstrepos1/dynamic_datamodels:postgres started in PT2.457S
11:47:37.614 [main] INFO  de.eposcat.master.generators.PerformanceTestContainerStartup - Started Containers, generating initial data if no data exists yet
11:59:01.831 [main] INFO  de.eposcat.master.generators.PerformanceTestContainerStartup - Added start data to databases
11:59:01.847 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Started SimplePerformanceTest, Setup: Best Case Scenario
11:59:01.847 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Starting with Attributename lookup, DB: postgresJson
11:59:01.847 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Started Checking for name, 20%
11:59:14.270 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Finished Checking for name, 20%, duration: PT12.423S
11:59:14.270 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Started checking for name, 50%
11:59:41.827 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Finished checking for name, 50%, duration: PT27.557S
11:59:41.827 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Started checking for name, 70%
12:00:14.722 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Finished checking for name, 70%, duration: PT32.895S
12:00:14.723 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Starting Attribute Value Lookup, DB: postgresJson
12:00:14.723 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Started Checking for value, 10%
12:00:23.038 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Finished Checking for value, 10%, duration: PT8.315S
12:00:23.038 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Started checking for value, 25%
12:00:37.410 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Finished checking for value, 25%, duration: PT14.372S
12:00:37.410 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Started checking for value, 35%
12:00:55.236 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Finished checking for value, 35%, duration: PT17.826S
12:00:55.236 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Starting with Attributename lookup, DB: oracleJson
12:00:55.236 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Started Checking for name, 20%
12:01:58.143 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Finished Checking for name, 20%, duration: PT1M2.907S
12:01:58.143 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Started checking for name, 50%
12:04:03.581 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Finished checking for name, 50%, duration: PT2M5.438S
12:04:03.581 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Started checking for name, 70%
12:06:55.462 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Finished checking for name, 70%, duration: PT2M51.881S
12:06:55.462 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Starting Attribute Value Lookup, DB: oracleJson
12:06:55.462 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Started Checking for value, 10%
12:07:36.621 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Finished Checking for value, 10%, duration: PT41.159S
12:07:36.621 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Started checking for value, 25%
12:08:51.838 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Finished checking for value, 25%, duration: PT1M15.216S
12:08:51.838 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Started checking for value, 35%
12:10:24.041 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Finished checking for value, 35%, duration: PT1M32.203S
12:10:24.041 [main] INFO  de.eposcat.master.generators.CommonCaseSetup - Finished SimplePerformanceTest, duration: PT11M22.194S
```


### Test Class: BigAttributesCaseSetup.java
