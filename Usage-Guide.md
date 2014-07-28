# Usage Guide

## Detection Service

The detection service should be running before starting the logstash process. To run the detection service, simply load the `pod-[version].jar` file with java:

    java -cp pod-[version].jar:ext.jar au.nicta.com.ssrg.pod.DetectionService

assuming `ext.jar` contains user-defined assertion classes.

A configuration file named `spring-pod.xml` should be present in Java class path, for instance in the same package of user-defined assertions. This configuration file contains assertion definitions read by the detection service to hook assertions with designated URLs. Once the logstash agent requests a designated URL, corresponding assertions will be triggered and assertion log lines will be generated during execution of these assertions.

## Logstash

The purpose of using logstash to parse the operation log is to filter out log lines that should trigger specific assertions. With this purpose, a directory named `pod-config` containing configuration files is provided in the Git repository as an example to demonstrate how to configure logstash. We can start a logstash agent using the following command:

    bin/logstash -agent -f pod-config/logstash-pod.conf