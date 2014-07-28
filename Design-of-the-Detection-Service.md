# Design of the Detection Service

The following diagram depicts the main structures and their relationships:
![Detection Service Architecture](https://raw.githubusercontent.com/NICTA/pod-detection/e3933c41e18b6a11717e067d6738c78f6c91ebd8/doc/Detection%20Service%20Architecture.png)

To customize the detection service with user-defined assertions, the user needs to write their own assertions inheriting from `RepetitiveAssertion` or `Assertion`. The detection service utilizes Spring Framework to load user-defined assertions at runtime and executes them in response to assertion requests sent by the logstash agent. The user-defined assertions as well as their hierarchical relationships with steps and processes are declared in a Spring Framework configuration file named `spring-pod.xml`. There is an example of this configuration file included in the Git repository. The following sections describe the main structures and their configuration details.

## DetectionApplication

The detection service is implemented as a Restlet web service. It receives HTTP requests from the logstash agent, parses the requests using Restlet facilities, conveys parsed attributes like query strings to assertion objects and executes the assertions.

## Process

A process is merely a logical grouping of steps of assertions. Its `name` and `type` attributes are descriptive information only. In the Spring Framework configuration file, processes are configured like this:

    <beans xmlns="http://www.springframework.org/schema/beans">
        <bean name="detectionServiceContext" class="au.com.nicta.ssrg.pod.DetectionServiceContext">
            <property name="port" value="8000" />
            <property name="processes">
                <list>
                    <bean class="au.com.nicta.ssrg.pod.Process">
                        <property name="name" value="AsgardAutoRolloutLowLevelMonitor" />
                        <property name="type" value="Snapshot" />
                        <property name="urlStepMap">
                            <map>
                                <entry key="/rollingupgrade/{asgName}/{amiID}/step5">
                                    <bean class="au.com.nicta.ssrg.pod.Step">
                                        <property name="name" value="step5" />
                                        <property name="assertionKeys">
                                            <list>
                                                <value>
                                                    oldElbInstanceRemovedAndDeregisteredAssertion
                                                </value>
                                            </list>
                                        </property>
                                    </bean>
                                </entry>
                                <entry key="/rollingupgrade/{asgName}/{amiID}/step6">
                                    <bean class="au.com.nicta.ssrg.pod.Step">
                                        <property name="name" value="step6" />
                                        <property name="assertionKeys">
                                            <list>
                                                <value>oldInstanceTerminatedAssertion</value>
                                            </list>
                                        </property>
                                    </bean>
                                </entry>
                                <!-- ... -->
                            </map>
                        </property>
                    </bean>
                    <!-- ... -->
                </list>
            </property>
        </bean>
    </beans>

## Step

A step is a list of assertions executed when triggered via a corresponding URL. Its `name` is a piece of descriptive information only. Its `start(Map<String, Object>)` method receives parsed attributes from requesting URL and run the assertions one by one with these attributes. When configured, each step is provided with an `assertionkeys` list. These assertion keys are actually bean names in the Spring Framework configuration file and are used to create assertion objects during the execution of the `start(Map<String, Object>)` method of the step.

    <beans xmlns="http://www.springframework.org/schema/beans">
        <bean name="detectionServiceContext" class="au.com.nicta.ssrg.pod.DetectionServiceContext">
            <!-- ... -->
            <property name="processes">
                <list>
                    <bean class="au.com.nicta.ssrg.pod.Process">
                        <!-- ... -->
                        <property name="urlStepMap">
                            <map>
                                <entry key="/rollingupgrade/{asgName}/{amiID}/step5">
                                    <bean class="au.com.nicta.ssrg.pod.Step">
                                        <property name="name" value="step5" />
                                        <property name="assertionKeys">
                                            <list>
                                                <value>
                                                    oldElbInstanceRemovedAndDeregisteredAssertion
                                                </value>
                                            </list>
                                        </property>
                                    </bean>
                                </entry>                       
                                <!-- ... -->
                            </map>
                        </property>
                    </bean>
                    <!-- ... -->
                </list>
            </property>
        </bean>
        <bean
            name="oldElbInstanceRemovedAndDeregisteredAssertion"
            class="au.com.nicta.ssrg.pod.assertion.ElbInstanceExistenceAssertion"
            scope="prototype">
            <property name="timeout" value="30000" />
            <property name="maxRepetition" value="5" />
            <property name="delay" value="10000" />
            <property name="shouldInstanceExist" value="false" />
            <property name="elbName" value="" />
        </bean>
        <!-- ... -->
    </beans>

## Assertion

`Assertion` objects undertake the real asserting actions and record the results through `AssertionLogger` into the assertion log. The `Assertion` class is abstract and intended to be inherited by user-defined assertions. Its `name` attribute can be configured via a dedicated property, with a default value the same as its bean name present in the configuration file. Its `init(Map<String, Object>)` method accepts attributes parsed from requesting URL and is called before `start()` method. The three assert methods – `assertPass(String, Object …)`, `assertFail(String, Object …)` and `assertError(String, Object …)` – change the status of the assertion to `PASS`/`FAIL`/`ERROR` respectively and record a line in the assertion log with the formatted message provided by the user. Their first parameter is the message format and all the parameters will be delegated to log4j loggers.

    <bean name="asgInstanceNumAssertion"
        class="au.com.nicta.ssrg.pod.assertion.AsgInstanceNumAssertion"
        scope="prototype">
        <property name="name" value="myAssertion" />
        <!-- ... -->
    </bean>

## RepetitiveAssertion

Once triggered, a `RepetitiveAssertion` object executes its `work()` methods `maxRepetition` times, with a `initialDelay` milliseconds wait before the first execution and `delay` milliseconds waits between consecutive executions. Its `work()` method is intended to be overridden instead of the `start()` method, which is declared final in `RepetitiveAssertion`.

    <bean
        name="asgInstanceNumWithLaunchConfigAssertion" 
        class="au.com.nicta.ssrg.pod.assertion.AsgInstanceNumAssertionWithLaunchConfig"
        scope="prototype">
        <property name="maxRepetition" value="5" />
        <property name="delay" value="5000" />
        <!-- ... -->
    </bean>