# Prerequisites 

## 1.    Base Software Installation Guide 

** Virtual Machine. 

Install VirtualBox from https://www.virtualbox.org/wiki/Downloads 

Create a Virtual Machine (4GB RAM, 16GB HDD) and bridged network or NAT with port forwarding. 

Install Ubuntu 16.01 with a user “vital” with root privileges 


** Prepare the environment (as root). 

Set hostname in /etc/hosts 

> sudo vi /etc/hosts 

127.0.0.1       local.vital-iot.eu   localhost 

127.0.1.1       local.vital-iot.eu   vitalos 


Update package indexes. 

> sudo apt-get update 


Set locales. Set LANG, LC_ALL values 

> sudo nano /etc/default/locale 

LANG="en_US.UTF-8" 

LC_ALL="en_US.UTF-8" 

> sudo update-locale 


Reboot the machine 


Confirm: 

> locale 

LANG=en_US.UTF-8 

… 

LC_ALL=en_US.UTF-8 

( the above set values should appear now.) 


** Install Java 8 (OpenJDK). 

> sudo apt-get install default-jdk 


Confirm: 

> java -version 

openjdk version "1.8.0_91" 


** Install Git. (optional for Ubuntu). 

> sudo apt-get install git 


Confirm: 

> git --version 

git version 2.7.4 


** Install Apache Maven. 

> sudo apt-get install maven 


Confirm: 

> mvn -v 

Apache Maven 3.3.9 


** Install node.js. 

> sudo apt-get install nodejs 


Confirm: 

> nodejs -v 

> v4.2.6 


** Install npm. 

> sudo apt-get install npm 


Confirm: 

npm -v 

3.5.2 


> sudo apt-get install nodejs-legacy 


Confirm: node -v 

v4.2.6 


** Install Bower. 

> sudo npm install -g bower 


Confirm: 

> bower -v 

1.7.9 


** Install Grunt. 

> sudo npm install -g grunt-cli 


Confirm: 

> grunt -v 

grunt-cli: The grunt command line interface (v1.2.0) 


** Install forever. 

> sudo npm install -g forever 


Confirm: 

> forever --version 

v0.15.2 


** Install MongoDB. 

(https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/) 


> sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927 

> echo "deb http://repo.mongodb.org/apt/ubuntu "$(lsb_release -sc)"/mongodb-org/3.2 > multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list 

> sudo apt-get update 

> sudo apt-get install -y mongodb-org 


Confirm: 

> mongod -version 

db version v3.0.12 


Start Mongo 

> sudo service mongod start 


** Install Mosquitto. 

> sudo apt-get install mosquito 


** Install Wildfly (as vital). 

> mkdir /home/vital/opt 

> cd /home/vital/opt 

> wget http://download.jboss.org/wildfly/10.1.0.Final/wildfly-10.1.0.Final.tar.gz 

> tar xvfz wildfly-10.1.0.Final.tar.gz 

> ln -s wildfly-10.1.0.Final wildfly 


** Generate and export self-signed certificate (as vital). 

*** Create the server-side private key and certificate: 

> cd /home/vital/opt/wildfly/standalone/configuration 

> keytool -keystore vital.jks -storepass vitalpass -keypass vitalpass -alias local.vital-iot.eu -genkeypair -keysize 2048 -keyalg RSA -dname "CN=local.vital-iot.eu, OU=VITAL, O=VITAL" 


*** Export the certificate and add it to list of trusted certificates 

> keytool -export -alias local.vital-iot.eu -file vital.crt -keystore vital.jks (Password: vitalpass) 


*** Trust self-signed certificate (as root) in our JAVA installation 

> cd /home/vital/opt/wildfly/standalone/configuration 

> sudo keytool -import -alias local.vital-iot.eu -file vital.crt -keystore /usr/lib/jvm/java-8-openjdk-amd64/jre/lib/security/cacerts 

(First provide the login password of the machine “vitalos” (sudo) then the keystore password (changeit), and ‘yes’ to trust the certificate 


## 2.    Wildfly Configuration Guide 

** Create standalone-vital.xml (as vital). 

> vi /home/vital/wildfly-10.1.0.Final/standalone 

/configuration/standalone-vital.xml 


Put the following lines in it. In bold there is the customized configuration for VITAL. 

```xml
<?xml version='1.0' encoding='UTF-8'?>

 
<server xmlns="urn:jboss:domain:4.2">

    <extensions>

        <extension module="org.jboss.as.clustering.infinispan"/>

        <extension module="org.jboss.as.connector"/>

        <extension module="org.jboss.as.deployment-scanner"/>

        <extension module="org.jboss.as.ee"/>

        <extension module="org.jboss.as.ejb3"/>

        <extension module="org.jboss.as.jaxrs"/>

        <extension module="org.jboss.as.jdr"/>

        <extension module="org.jboss.as.jmx"/>

        <extension module="org.jboss.as.jpa"/>

        <extension module="org.jboss.as.jsf"/>

        <extension module="org.jboss.as.logging"/>

        <extension module="org.jboss.as.mail"/>

        <extension module="org.jboss.as.naming"/>

        <extension module="org.jboss.as.pojo"/>

        <extension module="org.jboss.as.remoting"/>

        <extension module="org.jboss.as.sar"/>

        <extension module="org.jboss.as.security"/>

        <extension module="org.jboss.as.transactions"/>

        <extension module="org.jboss.as.webservices"/>

        <extension module="org.jboss.as.weld"/>

        <extension module="org.wildfly.extension.batch.jberet"/>

        <extension module="org.wildfly.extension.bean-validation"/>

        <extension module="org.wildfly.extension.io"/>

        <extension module="org.wildfly.extension.request-controller"/>

        <extension module="org.wildfly.extension.security.manager"/>

        <extension module="org.wildfly.extension.undertow"/>

    </extensions>

 

    <system-properties>

        <property name="vital.properties.file" value="${jboss.server.config.dir}/vital-properties.xml"/>

    </system-properties>

 

    <management>

        <security-realms>

            <security-realm name="ManagementRealm">

                <authentication>

                    <local default-user="$local" skip-group-loading="true"/>

                    <properties path="mgmt-users.properties" relative-to="jboss.server.config.dir"/>

                </authentication>

                <authorization map-groups-to-roles="false">

                    <properties path="mgmt-groups.properties" relative-to="jboss.server.config.dir"/>

                </authorization>

            </security-realm>

            <security-realm name="ApplicationRealm">

                <authentication>

                    <local default-user="$local" allowed-users="*" skip-group-loading="true"/>

                    <properties path="application-users.properties" relative-to="jboss.server.config.dir"/>

                </authentication>

                <authorization>

                    <properties path="application-roles.properties" relative-to="jboss.server.config.dir"/>

                </authorization>

            </security-realm>

            <security-realm name="UndertowRealm">

                <server-identities>

                    <ssl>

                        <keystore path="vital.jks" relative-to="jboss.server.config.dir" keystore-password="vitalpass" alias="local.vital-iot.eu" key-password="vitalpass"/>

                    </ssl>

                </server-identities>

            </security-realm>

        </security-realms>

        <audit-log>

            <formatters>

                <json-formatter name="json-formatter"/>

            </formatters>

            <handlers>

                <file-handler name="file" formatter="json-formatter" path="audit-log.log" relative-to="jboss.server.data.dir"/>

            </handlers>

            <logger log-boot="true" log-read-only="false" enabled="false">

                <handlers>

                    <handler name="file"/>

                </handlers>

            </logger>

        </audit-log>

        <management-interfaces>

            <http-interface security-realm="ManagementRealm" http-upgrade-enabled="true">

                <socket-binding http="management-http"/>

            </http-interface>

        </management-interfaces>

        <access-control provider="simple">

            <role-mapping>

                <role name="SuperUser">

                    <include>

                        <user name="$local"/>

                    </include>

                </role>

            </role-mapping>

        </access-control>

    </management>

 

    <profile>

        <subsystem xmlns="urn:jboss:domain:logging:3.0">

            <console-handler name="CONSOLE">

                <level name="INFO"/>

                <formatter>

                    <named-formatter name="COLOR-PATTERN"/>

                </formatter>

            </console-handler>

            <periodic-rotating-file-handler name="FILE" autoflush="true">

                <formatter>

                    <named-formatter name="PATTERN"/>

                </formatter>

                <file relative-to="jboss.server.log.dir" path="server.log"/>

                <suffix value=".yyyy-MM-dd"/>

                <append value="true"/>

            </periodic-rotating-file-handler>

            <logger category="com.arjuna">

                <level name="WARN"/>

            </logger>

            <logger category="org.jboss.as.config">

                <level name="DEBUG"/>

            </logger>

            <logger category="sun.rmi">

                <level name="WARN"/>

            </logger>

            <root-logger>

                <level name="INFO"/>

                <handlers>

                    <handler name="CONSOLE"/>

                    <handler name="FILE"/>

                </handlers>

            </root-logger>

            <formatter name="PATTERN">

                <pattern-formatter pattern="%d{yyyy-MM-dd HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n"/>

            </formatter>

            <formatter name="COLOR-PATTERN">

                <pattern-formatter pattern="%K{level}%d{HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n"/>

            </formatter>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:batch-jberet:1.0">

            <default-job-repository name="in-memory"/>

            <default-thread-pool name="batch"/>

            <job-repository name="in-memory">

                <in-memory/>

            </job-repository>

            <thread-pool name="batch">

                <max-threads count="10"/>

                <keepalive-time time="30" unit="seconds"/>

            </thread-pool>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:bean-validation:1.0"/>

        <subsystem xmlns="urn:jboss:domain:datasources:4.0">

            <datasources>

                <datasource jndi-name="java:jboss/datasources/ExampleDS" pool-name="ExampleDS" enabled="true" use-java-context="true">

                    <connection-url>jdbc:h2:mem:test;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE</connection-url>

                    <driver>h2</driver>

                    <security>

                        <user-name>sa</user-name>

                        <password>sa</password>

                    </security>

                </datasource>

                <drivers>

                    <driver name="h2" module="com.h2database.h2">

                        <xa-datasource-class>org.h2.jdbcx.JdbcDataSource</xa-datasource-class>

                    </driver>

                </drivers>

            </datasources>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:deployment-scanner:2.0">

            <deployment-scanner path="deployments" relative-to="jboss.server.base.dir" scan-interval="5000" runtime-failure-causes-rollback="${jboss.deployment.scanner.rollback.on.failure:false}"/>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:ee:4.0">

            <spec-descriptor-property-replacement>false</spec-descriptor-property-replacement>

            <concurrent>

                <context-services>

                    <context-service name="default" jndi-name="java:jboss/ee/concurrency/context/default" use-transaction-setup-provider="true"/>

                </context-services>

                <managed-thread-factories>

                    <managed-thread-factory name="default" jndi-name="java:jboss/ee/concurrency/factory/default" context-service="default"/>

                </managed-thread-factories>

                <managed-executor-services>

                    <managed-executor-service name="default" jndi-name="java:jboss/ee/concurrency/executor/default" context-service="default" hung-task-threshold="60000" keepalive-time="5000"/>

                </managed-executor-services>

                <managed-scheduled-executor-services>

                    <managed-scheduled-executor-service name="default" jndi-name="java:jboss/ee/concurrency/scheduler/default" context-service="default" hung-task-threshold="60000" keepalive-time="3000"/>

                </managed-scheduled-executor-services>

            </concurrent>

            <default-bindings context-service="java:jboss/ee/concurrency/context/default" datasource="java:jboss/datasources/ExampleDS" managed-executor-service="java:jboss/ee/concurrency/executor/default" managed-scheduled-executor-service="java:jboss/ee/concurrency/scheduler/default" managed-thread-factory="java:jboss/ee/concurrency/factory/default"/>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:ejb3:4.0">

            <session-bean>

                <stateless>

                    <bean-instance-pool-ref pool-name="slsb-strict-max-pool"/>

                </stateless>

                <stateful default-access-timeout="5000" cache-ref="simple" passivation-disabled-cache-ref="simple"/>

                <singleton default-access-timeout="5000"/>

            </session-bean>

            <pools>

                <bean-instance-pools>

                    <strict-max-pool name="slsb-strict-max-pool" derive-size="from-worker-pools" instance-acquisition-timeout="5" instance-acquisition-timeout-unit="MINUTES"/>

                    <strict-max-pool name="mdb-strict-max-pool" derive-size="from-cpu-count" instance-acquisition-timeout="5" instance-acquisition-timeout-unit="MINUTES"/>

                </bean-instance-pools>

            </pools>

            <caches>

                <cache name="simple"/>

                <cache name="distributable" passivation-store-ref="infinispan" aliases="passivating clustered"/>

            </caches>

            <passivation-stores>

                <passivation-store name="infinispan" cache-container="ejb" max-size="10000"/>

            </passivation-stores>

            <async thread-pool-name="default"/>

            <timer-service thread-pool-name="default" default-data-store="default-file-store">

                <data-stores>

                    <file-data-store name="default-file-store" path="timer-service-data" relative-to="jboss.server.data.dir"/>

                </data-stores>

            </timer-service>

            <remote connector-ref="http-remoting-connector" thread-pool-name="default"/>

            <thread-pools>

                <thread-pool name="default">

                    <max-threads count="10"/>

                    <keepalive-time time="100" unit="milliseconds"/>

                </thread-pool>

            </thread-pools>

            <default-security-domain value="other"/>

            <default-missing-method-permissions-deny-access value="true"/>

            <log-system-exceptions value="true"/>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:io:1.1">

            <worker name="default"/>

            <buffer-pool name="default"/>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:infinispan:4.0">

            <cache-container name="server" default-cache="default" module="org.wildfly.clustering.server">

                <local-cache name="default">

                    <transaction mode="BATCH"/>

                </local-cache>

            </cache-container>

            <cache-container name="web" default-cache="passivation" module="org.wildfly.clustering.web.infinispan">

                <local-cache name="passivation">

                    <locking isolation="REPEATABLE_READ"/>

                    <transaction mode="BATCH"/>

                    <file-store passivation="true" purge="false"/>

                </local-cache>

                <local-cache name="persistent">

                    <locking isolation="REPEATABLE_READ"/>

                    <transaction mode="BATCH"/>

                    <file-store passivation="false" purge="false"/>

                </local-cache>

            </cache-container>

            <cache-container name="ejb" aliases="sfsb" default-cache="passivation" module="org.wildfly.clustering.ejb.infinispan">

                <local-cache name="passivation">

                    <locking isolation="REPEATABLE_READ"/>

                    <transaction mode="BATCH"/>

                    <file-store passivation="true" purge="false"/>

                </local-cache>

                <local-cache name="persistent">

                    <locking isolation="REPEATABLE_READ"/>

                    <transaction mode="BATCH"/>

                    <file-store passivation="false" purge="false"/>

                </local-cache>

            </cache-container>

            <cache-container name="hibernate" default-cache="local-query" module="org.hibernate.infinispan">

                <local-cache name="entity">

                    <transaction mode="NON_XA"/>

                    <eviction strategy="LRU" max-entries="10000"/>

                    <expiration max-idle="100000"/>

                </local-cache>

                <local-cache name="local-query">

                    <eviction strategy="LRU" max-entries="10000"/>

                    <expiration max-idle="100000"/>

                </local-cache>

                <local-cache name="timestamps"/>

            </cache-container>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:jaxrs:1.0"/>

        <subsystem xmlns="urn:jboss:domain:jca:4.0">

            <archive-validation enabled="true" fail-on-error="true" fail-on-warn="false"/>

            <bean-validation enabled="true"/>

            <default-workmanager>

                <short-running-threads>

                    <core-threads count="50"/>

                    <queue-length count="50"/>

                    <max-threads count="50"/>

                    <keepalive-time time="10" unit="seconds"/>

                </short-running-threads>

                <long-running-threads>

                    <core-threads count="50"/>

                    <queue-length count="50"/>

                    <max-threads count="50"/>

                    <keepalive-time time="10" unit="seconds"/>

                </long-running-threads>

            </default-workmanager>

            <cached-connection-manager/>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:jdr:1.0"/>

        <subsystem xmlns="urn:jboss:domain:jmx:1.3">

            <expose-resolved-model/>

            <expose-expression-model/>

            <remoting-connector/>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:jpa:1.1">

            <jpa default-datasource="" default-extended-persistence-inheritance="DEEP"/>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:jsf:1.0"/>

        <subsystem xmlns="urn:jboss:domain:mail:2.0">

            <mail-session name="default" jndi-name="java:jboss/mail/Default">

                <smtp-server outbound-socket-binding-ref="mail-smtp"/>

            </mail-session>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:naming:2.0">

            <remote-naming/>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:pojo:1.0"/>

        <subsystem xmlns="urn:jboss:domain:remoting:3.0">

            <endpoint/>

            <http-connector name="http-remoting-connector" connector-ref="default" security-realm="ApplicationRealm"/>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:resource-adapters:4.0"/>

        <subsystem xmlns="urn:jboss:domain:request-controller:1.0"/>

        <subsystem xmlns="urn:jboss:domain:sar:1.0"/>

        <subsystem xmlns="urn:jboss:domain:security-manager:1.0">

            <deployment-permissions>

                <maximum-set>

                    <permission class="java.security.AllPermission"/>

                </maximum-set>

            </deployment-permissions>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:security:1.2">

            <security-domains>

                <security-domain name="other" cache-type="default">

                    <authentication>

                        <login-module code="Remoting" flag="optional">

                            <module-option name="password-stacking" value="useFirstPass"/>

                        </login-module>

                        <login-module code="RealmDirect" flag="required">

                            <module-option name="password-stacking" value="useFirstPass"/>

                        </login-module>

                    </authentication>

                </security-domain>

                <security-domain name="jboss-web-policy" cache-type="default">

                    <authorization>

                        <policy-module code="Delegating" flag="required"/>

                    </authorization>

                </security-domain>

                <security-domain name="jboss-ejb-policy" cache-type="default">

                    <authorization>

                        <policy-module code="Delegating" flag="required"/>

                    </authorization>

                </security-domain>

                <security-domain name="jaspitest" cache-type="default">

                    <authentication-jaspi>

                        <login-module-stack name="dummy">

                            <login-module code="Dummy" flag="optional"/>

                        </login-module-stack>

                        <auth-module code="Dummy"/>

                    </authentication-jaspi>

                </security-domain>

            </security-domains>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:transactions:3.0">

            <core-environment>

                <process-id>

                    <uuid/>

                </process-id>

            </core-environment>

            <recovery-environment socket-binding="txn-recovery-environment" status-socket-binding="txn-status-manager"/>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:undertow:3.1">

            <buffer-cache name="default"/>

            <server name="default-server">

                <http-listener name="default" socket-binding="http" redirect-socket="https"/>

                <https-listener name="https" socket-binding="https" security-realm="UndertowRealm"/>

                <host name="default-host" alias="localhost">

                    <location name="/" handler="welcome-content"/>

                    <filter-ref name="server-header"/>

                    <filter-ref name="x-powered-by-header"/>

                </host>

            </server>

            <servlet-container name="default">

                <jsp-config/>

                <websockets/>

            </servlet-container>

            <handlers>

                <file name="welcome-content" path="${jboss.home.dir}/welcome-content"/>

            </handlers>

            <filters>

                <response-header name="server-header" header-name="Server" header-value="WildFly/10"/>

                <response-header name="x-powered-by-header" header-name="X-Powered-By" header-value="Undertow/1"/>

            </filters>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:webservices:2.0">

            <wsdl-host>${jboss.bind.address:127.0.0.1}</wsdl-host>

            <endpoint-config name="Standard-Endpoint-Config"/>

            <endpoint-config name="Recording-Endpoint-Config">

                <pre-handler-chain name="recording-handlers" protocol-bindings="##SOAP11_HTTP ##SOAP11_HTTP_MTOM ##SOAP12_HTTP ##SOAP12_HTTP_MTOM">

                    <handler name="RecordingHandler" class="org.jboss.ws.common.invocation.RecordingServerHandler"/>

                </pre-handler-chain>

            </endpoint-config>

            <client-config name="Standard-Client-Config"/>

        </subsystem>

        <subsystem xmlns="urn:jboss:domain:weld:3.0"/>

    </profile>

 

    <interfaces>

        <interface name="management">

            <any-address/>

        </interface>

        <interface name="public">

            <any-address/>

        </interface>

    </interfaces>

 

    <socket-binding-group name="standard-sockets" default-interface="public" port-offset="${jboss.socket.binding.port-offset:0}">

        <socket-binding name="management-http" interface="management" port="${jboss.management.http.port:9990}"/>

        <socket-binding name="management-https" interface="management" port="${jboss.management.https.port:9993}"/>

        <socket-binding name="ajp" port="${jboss.ajp.port:8009}"/>

        <socket-binding name="http" port="${jboss.http.port:8080}"/>

        <socket-binding name="https" port="${jboss.https.port:8443}"/>

        <socket-binding name="txn-recovery-environment" port="4712"/>

        <socket-binding name="txn-status-manager" port="4713"/>

        <outbound-socket-binding name="mail-smtp">

            <remote-destination host="localhost" port="25"/>

        </outbound-socket-binding>

    </socket-binding-group>

</server>
```

** Create vital-properties.xml (as vital). 

vi /home/vital/wildfly-10.1.0.Final/standalone/configuration/vital-properties.xml 


Put the following lines in it. 

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>

<!DOCTYPE properties SYSTEM "http://java.sun.com/dtd/properties.dtd">

<properties>

    <!-- Core Services -->

    <!-- vital-core-dms -->

    <entry key="vital-dms.mongo">mongodb://localhost:27017</entry>

    <entry key="vital-dms.security">https://local.vital-iot.eu:8443/securitywrapper/rest</entry>

    <entry key="vital-dms.system.user">dmsuser</entry>

    <entry key="vital-dms.system.password">password</entry>

    <!-- /.vital-core-dms -->

 

    <!--vital-core-iot-data-adapter

    <entry key="vital-core-iot-data-adapter.base-url">https://local.vital-iot.eu:8443/iot-data-adapter</entry>

    <entry key="vital-core-iot-data-adapter.vital-core-dms.base-url">https://local.vital-iot.eu:8443/vital-core-dms</entry>

    <entry key="vital-core-iot-data-adapter.mongo.uri">mongodb://localhost:27017</entry>

    <entry key="vital-core-iot-data-adapter.mongo.db">vital-iot-data-adapter</entry>

    <entry key="vital-core-iot-data-adapter.keeper.workers">100</entry>

    <entry key="vital-core-iot-data-adapter.security">https://local.vital-iot.eu:8443/securitywrapper/rest</entry>

    <entry key="vital-core-iot-data-adapter.sso-token">vitalAccessToken</entry>

    <entry key="vital-core-iot-data-adapter.alt-token">vitalTestToken</entry>

    <entry key="vital-core-iot-data-adapter.system.user">iot-data-adapter</entry>

    <entry key="vital-core-iot-data-adapter.system.password">12345678</entry>

    <!--/.vital-core-iot-data-adapter-->

    <!--vital-core-iot-data-adapter-ppi

    <!-- How to access the IoT data adapter PPI. -->

    <entry key="vital-core-iot-data-adapter-ppi.base-url">https://local.vital-iot.eu:8443/iot-data-adapter-ppi</entry>

    <!--/.vital-core-iot-data-adapter-ppi-->

    <!--vital-core-security-adapter-->

    <entry key="vital-core-security-adapter.idp-host">vitalgateway.cloud.reply.eu</entry>

    <entry key="vital-core-security-adapter.idp-path">/idp</entry>

    <entry key="vital-core-security-adapter.idp-port">443</entry>

    <entry key="vital-core-security-adapter.proxy-host">vitalsp.cloud.reply.eu</entry>

    <entry key="vital-core-security-adapter.proxy-port">443</entry>

    <entry key="vital-core-security-adapter.sso-token">vitalAccessToken</entry>

    <entry key="vital-core-security-adapter.alt-token">vitalTestToken</entry>

    <!--vital-core-security-snmp-exposer-->

    <entry key="vital-core-security-snmp-exposer.snmp-host">local.vital-iot.eu</entry>

    <entry key="vital-core-security-snmp-exposer.snmp-port">8443</entry>

    <!--/.vital-core-security-snmp-exposer-->

    <!--vital-core-security-gateway-->

    <entry key="vital-core-security-gateway.proxy-host">vitalsp.cloud.reply.eu</entry>

    <entry key="vital-core-security-gateway.proxy-port">443</entry>

    <entry key="vital-core-security-gateway.proxy-ppi-path">/vital</entry>

    <entry key="vital-core-security-gateway.security-host">local.vital-iot.eu</entry>

    <entry key="vital-core-security-gateway.security-port">8443</entry>

    <entry key="vital-core-security-gateway.username">ppigateway</entry>

    <entry key="vital-core-security-gateway.password">password</entry>

    <!--/.vital-core-security-gateway-->

    <!--vital-core-discovery-->

    <entry key="vital-core-discovery.dms">https://local.vital-iot.eu:8443/vital-core-dms</entry>

    <entry key="vital-core-discovery.endpoint-address">https://local.vital-iot.eu:8443/vital-core-discovery</entry>

    <entry key="vital-core-discovery.endpoint-port">8443</entry>

    <!--/.vital-core-discovery-->

    <!--vital-core-filtering-->

    <!--/.vital-core-filtering-->

    <!--vital-core-cep-->

    <entry key="vital-core-cep.mongo.uri">mongodb://localhost:27017</entry>

    <entry key="vital-core-cep.mongo.db">vital-cep</entry>

    <entry key="vital-core-cep-ppi.base-url">https://local.vital-iot.eu:8443/cep</entry>

    <entry key="vital-core-cep.mosquitto.uri">tcp://local.vital-iot.eu:1883</entry>

    <entry key="vital-core-cep.ucep.path">/home/ucep</entry>

    <entry key="vital-core-cep.security">https://local.vital-iot.eu:8443/securitywrapper/rest</entry>

    <entry key="vital-core-cep.dms">https://local.vital-iot.eu:8443/vital-core-dms</entry>

    <entry key="vital-core-cep.configuraiong.file">confFile.ini</entry>

    <!--/.vital-core-cep-->

    <!--vital-core-orchestrator-->

    <entry key="vital-core-orchestrator.mongo">mongodb://localhost:27017</entry>

    <entry key="vital-core-orchestrator.dms">https://local.vital-iot.eu:8443/vital-core-dms</entry>

    <entry key="vital-core-orchestrator.security">https://local.vital-iot.eu:8443/securitywrapper/rest</entry>

    <entry key="vital-core-orchestrator.sso-token">vitalAccessToken</entry>

    <entry key="vital-core-orchestrator.alt-token">vitalTestToken</entry>

    <entry key="vital-core-orchestrator.system.user">manplatform</entry>

    <entry key="vital-core-orchestrator.system.password">password</entry>

    <!--/.vital-core-orchestrator-->

    <!-- /. Core Services -->

    <!-- Governance and Management -->

    <!--vital-management-->

    <entry key="vital-management.mongo">mongodb://localhost:27017</entry>

    <entry key="vital-management.dms">https://local.vital-iot.eu:8443/vital-core-dms</entry>

    <entry key="vital-management.iot-data-adapter">https://local.vital-iot.eu:8443/vital-core-iot-data-adapter/rest</entry>

    <entry key="vital-management.security">https://local.vital-iot.eu:8443/securitywrapper/rest</entry>

    <entry key="vital-management.security.sso-token">vitalAccessToken</entry>

    <entry key="vital-management.security.alt-token">vitalTestToken</entry>

    <entry key="vital-management.system.user">manplatform</entry>

    <entry key="vital-management.system.password">password</entry>

    <!--/.vital-management-->

    <!-- /.Governance and Management -->

</properties>
```

** Start Wildfly 

Login in the system as vital user 

> cd /home/vital/opt/wildfly/bin 

> ./standalone.sh -c standalone-vital.xml 

> nohup standalone.sh -c standalone-vital.xml & 


## 3.    Access Control Components Installation Guide 

The following procedure allows installing the access control components on the target virtual machine. 

### 3.1   OpenDJ 

Next steps are needed to configure Opendj, given the /etc/host configuration done before. 

#### 3.1.1              Installation 

Download OpenDJ v3.0.0. 

Install the client. 

> cd /home/vital/op/ 

> unzip OpenDJ-3.0.0.zip 

> cd opendj 

> ./setup --cli 

Use the following steps to complete the setup 

Leave default root user and enter a password (opendjpass) 
When asked for FQDN use the one used in “/etc/hosts”, namely local.vital-iot.eu 
Leave default port 
Answer “yes” to “Leave default root user and enter a password (opendjpass)” 
Base DN in this example is dc=vital-iot,dc=eu 
When asked about options for populating the database choose “Only create the base entry” 
When asked whether to enable SSL or to enable Start TLS, accept default answer (‘no’). 
Setup Summary 

============= 

LDAP Listener Port: 1389 

Administration Connector Port: 4444 

JMX Listener Port:             

LDAP Secure Access: disabled 

Root User DN: cn=Directory Manager 

Directory Data: Backend Type: JE Backend 

Create New Base DN dc=vital-iot,dc=eu 

Base DN Data: Only Create Base Entry (dc=vital-iot,dc=eu) 


Start Server when the configuration is completed 


What would you like to do? 

1)  Set up the server with the parameters above 

2)  Provide the setup parameters again 

3)  Print equivalent non-interactive command-line 

4)  Cancel and exit 

Enter choice [1]: 1 

You can verify that OpenDJ is listening as http GET on https://local.vital-iot.eu:4444/ 

## 3.2   OpenAM 

### 3.2.1  Build 

Clone OpenAM repository and build it (resulting “.war” is found in “openam-server/target”) 

> git clone http://gitlab.atosresearch.eu/vital-iot/vital-core-security-openam.git 

> mvn package 

### 3.2.2  Preparation for deployment on Wildfly 

To prepare Wildfly for Openam, as explained in its Installation Guide, it is needed to: 

·      modify JVM settings to allocate sufficient memory to OpenAM. 
·      Stop WildFly if it is running. Open the standalone.conf file. 
·      Check the JVM settings associated with JAVA_OPTS. 
·      Change the JVM heap size to -Xmx1024m (as the default size does not exceed this amount) 
·      Set the following JVM JAVA_OPTS setting in the same file: 

-Dorg.apache.tomcat.util.http.ServerCookie.ALWAYS_ADD_EXPIRES=true 

·      Verify that the headers include the Expires attribute rather than only Max-Age, as some versions of Internet Explorer do not support Max-Age 

Wildfly deploys applications from different temporary directories every time you restart the container, which would require reconfiguring OpenAM. To avoid problems, some changes in the OpenAM war file are needed. Expand it: 

> cd /tmp 

> mkdir /tmp/openam 

> cd /tmp/openam 

> jar xvf ~/Downloads/OpenAM-13.0.0.war 

·      Locate the bootstrap.properties file in the WEB-INF/classes directory of the expanded war archive. 
·      Update the # configuration.dir= line in this file to specify a path with read and write permissions, and then save the change.(This property should also be used when the system user that is running the web/application server process does not have a home directory. i.e. System.getProperty(“user.home"”) returns null.) configuration.dir=/my/readwrite/config/dir 
·      Rebuild the openam.war file. 

> jar cvf ../openam.war * 

·      (If you plan to deploy multiple cookie domains with WildFly, you must set the advanced server property,com.sun.identity.authentication.setCookieToAllDomains, to false. Set this property in the OpenAM console under Configuration>Servers and Sites>Servers>Default ServerSettings > Advanced) 
·      Rename the OpenAm".war" as vital-openam.war. 

### 3.2.3  OpenAM configurations 

Deploy vital-openam.war the file into the deployment directory 
> cp vital-openam.war./opt/wildfly/standalone/ 

deployments/vital-openam.war 

Configure OpenAM from the web interface 
Go to https://local.vital-iot.eu:8443/vital-openam 
Choose "Create New Configuration” 
Insert amAdmin password “vitalpass” and confirm server settings 
Choose to use OpenDJ from both configuration and user data: enter OpenDJ configuration info, set opendjpass where requested 
Port 1389 
Root suffix: dc=vital-iot,dc=eu 
No SSL/TLS unless it was set up during OpenDJ configuration 
No load balancing 
Input the password for the Default Policy Agent User; agent password must be different: “agentpassword” for example 
Configurator Summary Details: Configuration Store Details SSL/TLS Enabled No Host Name local.vital-iot.eu Listening Port 1389 Root Suffix dc=vital-iot,dc=eu User Name cn=Directory Manager Directory Name /home/vital/opt/wildfly/standalone/configuration/openam User Store Details SSL/TLS Enabled No Host Name local.vital-iot.eu Listening Port 1389 Root Suffix dc=vital-iot,dc=eu User Name cn=Directory Manager User Data Store Type OpenDJ Site Configuration Details This instance is not setup behind a load balancer 

After the initial configuration enter the OpenAM console: 
SNMP: top realm -> configuration -> system -> monitoring -> enable ‘Monitoring Status’ and ‘Monitoring SNMP interface status’ 
1.1.1.1.4  Policy agent 

Before installing the Apache Web Policy Agent, Install the Apache Web Server, which is a prerequisite. Install also the apache-dev in order to have the libraries needed to re-build the policy agent: 
> sudo apt-get install apache2 

> sudo apt-get install apache2-dev 

Enable SSL and proxy modules: 
> sudo a2enmod proxy_http 
> sudo a2enmod proxy 
> sudo a2enmod ssl 
> service apache2 restart 
Use the provided configuration file for a default proxy configuration (you may want to copy it to “sites-enabled/000- default.conf” in Apache system folder) 
ServerName https://local.vital-iot.eu:443 

SSLCertificateFile /etc/apache2/vital.crt[1] 
SSLCertificateKeyFile /etc/apache2/vital.key 

#START PROXY SETTINGS 
ProxyPreserveHost On 
ProxyPass /vital https://local.vital-iot.eu:8443 
ProxyPassReverse /vital https://local.vital-iot.eu:8443 
#END PROXY 
To obtain the Policy Agent we recommend rebuilding it. Alternatively the Policy Agent for Apache 2.4 Linux (64-bit) can be downloaded from https://backstage.forgerock.com/#!/downloads/OpenAM/Web Policy Agents/3.3.0/Apache 2.4 Linux (64-bit)/?platformName=Apache&platformVersion=2.4&platformOs=Linux&platformArchitecture=64-bit#list 
install apache2-dev (provides needed libraries) and then clone the repository and build it (resulting “.zip” in “build”) 
> apt-get install apache2-dev 
> git clone http://gitlab.atosresearch.eu/vital-iot/vital-core-security-web-agents.git 
> make 
Unzip the build downloaded package to /home/vital/opt 
Create a web agent profile from OpenAM console the configuration: 
OpenAM URL: https://local.vital-iot.eu:8443/vital-openam; 
Agent URL: https://local.vital-iot.eu:443; 
Create a web agent profile from OpenAM console the configuration: 
You must stop the Apache HTTP server during the following Policy agent installation 

Go into "/home/vital/opt/web_agents/apache24_agent/bin" and install the agent: 
> echo password > /tmp/pwd.txt 
> chmod 400 /tmp/pwd.txt    
> sudo ./agentadmin -- i 
Accept licence 
Input the apache configuration file. The installer, due to a bug, expects a httpd.conf in /etc/apache2: if you haven’t the httpd.conf file create it and append a row in apache2.conf to import its configurations and then append to apache2.conf file the line ‘Include /etc/apache2/httpd.conf’: 
> cd /etc/apache2/ 
> touch httpd.conf 
Ignore existing properties file 
Insert URLs and name used while creating the profile 
Provide the installer with the "/tmp/pwd.txt" password file. A snapshot of on installation is shown below. 
-- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- - 
SUMMARY OF YOUR RESPONSES 
-- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- - 
Apache Server Config Directory : /etc/apache2 
OpenAM server URL : https://local.vital-iot.eu:8443/vital-openam 
Agent URL : https://local.vital-iot.eu:443 
Agent Profile name : WebAgentProfile 
Agent Profile Password file name : /tmp/pwd.txt 

Verify your settings above and decide from the choices below. 
1. Continue with Installation 
2. Back to the last interaction 
3. Start Over 
4. Exit 
Please make your selection [1]: 1 

Creating directory layout and configuring Agent file for Agent_001 
instance ...DONE. 

Reading data from file /tmp/pwd.txt and encrypting it ...DONE. 

Generating audit log file name ...DONE. 

Creating tag swapped OpenSSOAgentBootstrap.properties file for instance 
Agent_001 ...DONE. 

Creating a backup for file /etc/apache2/httpd.conf ...DONE. 

Adding Agent parameters to 
/home/vital/opt/web_agents/apache24_agent/Agent_001/config/dsame.conf 
file ...DONE. 

Adding Agent parameters to /etc/apache2/httpd.conf file ...DONE. 

SUMMARY OF AGENT INSTALLATION 
-- -- -- -- -- -- -- -- -- -- -- -- -- -- - 
Agent instance name: Agent_001 
Agent Bootstrap file location: 
/home/vital/opt/web_agents/apache24_agent/Agent_001/config/OpenSSOAgentBootstrap.properties 
Agent Configuration Tag file location 
/home/vital/opt/web_agents/apache24_agent/Agent_001/config/OpenSSOAgentConfiguration.properties 
Agent Audit directory location: 
/home/vital/opt/web_agents/apache24_agent/Agent_001/logs/audit 
Agent Debug directory location: 
/home/vital/opt/web_agents/apache24_agent/Agent_001/logs/debug 

Install log file location: 
/home/vital/opt/web_agents/apache24_agent/installer-logs/audit/install.log 

·      Restart Apache2 
·      In OpenAM, from https://local.vital-iot.eu:8443/vital-openam/agentconfig/GenericAgentProfile, select the WebAgentProfile previously created and in the SSO section select Enable cookie security for the agent 
·      Change cookie name value to "vitalAccessToken" for the agent in OpenAm Web Agent SSO section 
·      From the Subjects tab, create a group "administrators", create a user (e.g.ad_user), make it part of “administrators” group. 
·      From the Privileges tab in the OpenAM console give "Read and write access to all realm and policy properties" privilege to the group 
·      Create a policy to allow GET on "https://local.vital-iot.eu/vital " for group"administrators" 
·      Create “internal” and “developers” groups (which should be created) and give them “Read and write access for policy administration (includes related REST endpoints)” and ‘REST calls for policy evaluation’ privileges 
·      Create the internal users used by Vital services with user and password specified in the vital-properties.xml file (manplatform, ppigateway, iot-data-adapter, dms-user) and add them to the ‘internal’ users group 
·      From the OpenAM console, in the Agent section, select the WebAgentProfile, go into “OpenAM services” section and set the OpenAM Login URL to "https://local.vital-iot.eu:8443/securitywrapper/rest/unauthorized " 
·      Perform any other needed configuration either from the OpenAM console or using the VITAL management application 
·      It's very important to add a policy for every module that Vital provides, otherwise the content won't be available and will give a 403 error. 

https://localhost:8443/vital-management-web/* 

1.1.1.1.5  VITAL security System configurations 

Edit or make sure you have in vital-properties.xml the appropriate vital-core- security-adapter configurations: 

> vi /home/vital/wildfly-10.1.0.Final/standalone/configuration/vital- properties.xml 

```xml
    <!-- vital-core- security-adapter--><entry key="vital-core-security-adapter.idp-host">local.vital-iot.eu</entry><entry key="vital-core-security-adapter.idp-path">/vital-openam</entry><entry key="vital-core-security-adapter.idp-port">8443</entry><entry key="vital-core-security-adapter.proxy-host">local.vital-iot.eu</entry><entry key="vital-core-security-adapter.proxy-port">443</entry><entry key="vital-core-security-adapter.sso-token"">vitalAccessToken</entry><entry key="vital-core-security-adapter.alt-token"">vitalTestToken</entry><!--/.vital-core-security-adapter--> 
```

If changes are needed, save them and restart Wildfly. 

1.2     Installation 

4.    Databases Initialization 

The Management and the Orchestration component need a database initialization in order to work. 

·      Create json files to import as initial databases. 

> mkdir /home/vital/configuration 
> cd /home/vital/configuration 
> vi management.json 

```json
{"dms_url": { 
"host": "local.vital-iot.eu", 
"port": "8443" 
}, 
"discovery_url": "https://local.vital-iot.eu:8443/discoverer/ppi", 
"system_urls": [] 
} 
```

> vi orchestrator.json 

```json
{ 
"bootstrap": { 
"system_urls": [ 
] 
}, 
"orchestrator": { 
"url": "https://local.vital-iot.eu:8443/vital-core-orchestrator-web/rest", 
"status": { 
"@context": "http://vital-iot.eu/contexts/measurement.jsonld", 
"id": "<orchestrator.url>/sensor/monitoring/observation/status/1434443438930", 
"type": "ssn:Observation", 
"ssn:observedBy": "<orchestrator.url>/sensor/monitoring", 
"ssn:observationProperty": { 
"type": "vital:OperationalState" 
}, 
"ssn:observationResultTime": { 
"time:inXSDDateTime": "2015-06-16T08:30:38Z" 
}, 
"ssn:observationResult": { 
"type": "ssn:SensorOutput", 
"ssn:hasValue": { 
"type": "ssn:ObservationValue", 
"value": "vital:Running" 
} 
} 
}, 
"system": { 
"@context": "http://vital-iot.eu/contexts/system.jsonld", 
"id": "<orchestrator.url>/orchestrator", 
"type": "vital:IotSystem", 
"name": "Vital Orchestrator", 
"description": "This is a VITAL-compliant IoT system that provides live traffic data for Istanbul.", 
"operator": "orchestrator@dev.null", 
"status": "vital:Running", 
"services": [ 
"<orchestrator.url>/service/configuration", 
"<orchestrator.url>/service/monitoring", 
"<orchestrator.url>/service/workflow", 
"<orchestrator.url>/service/meta" 
], 
"sensors": [ 
"<orchestrator.url>/sensor/monitoring" 
] 
}, 
"sensor": [ 
{ 
"@context": "http://vital-iot.eu/contexts/sensor.jsonld", 
"id": "<orchestrator.url>/sensor/monitoring", 
"type": "vital:MonitoringSensor", 
"name": "Orchestrator monitoring sensor.", 
"description": "A virtual sensor that monitors the operational state of the system, as well as its services and sensors.", 
"status": "vital:Running", 
"ssn:observes": [ 
{ 
"type": "vital:SysLoad", 
"id": "<orchestrator.url>/sensor/monitoring/sysLoad" 
}, 
{ 
"type": "vital:SysUptime", 
"id": "<orchestrator.url>/sensor/monitoring/sysUptime" 
}, 
{ 
"type": "vital:MaxRequests", 
"id": "<orchestrator.url>/sensor/monitoring/maxRequests" 
}, 
{ 
"type": "vital:Errors", 
"id": "<orchestrator.url>/sensor/monitoring/errors" 
}, 
{ 
"type": "vital:ServedRequests", 
"id": "<orchestrator.url>/sensor/monitoring/servedRequests" 
}, 
{ 
"type": "vital:AvailableMem", 
"id": "<orchestrator.url>/sensor/monitoring/availableMem" 
}, 
{ 
"type": "vital:UsedMem", 
"id": "<orchestrator.url>/sensor/monitoring/usedMem" 
}, 
{ 
"type": "vital:PendingRequests", 
"id": "<orchestrator.url>/sensor/monitoring/pendingRequests" 
}, 
{ 
"type": "vital:OperationalState", 
"id": "<orchestrator.url>/sensor/monitoring/operationalState" 
} 
] 
} 
], 
"service": [ 
{ 
"@context": "http://vital-iot.eu/contexts/service.jsonld", 
"id": "<orchestrator.url>/service/configuration", 
"type": "vital:ConfigurationService", 
"operations": [ 
{ 
"type": "vital:GetConfiguration", 
"hrest:hasAddress": "<orchestrator.url>/ppi/service/configuration", 
"hrest:hasMethod": "hrest:GET" 
}, 
{ 
"type": "vital:SetConfiguration", 
"hrest:hasAddress": "<orchestrator.url>/ppi/service/configuration", 
"hrest:hasMethod": "hrest:POST" 
} 
] 
}, 
{ 
"@context": "http://vital-iot.eu/contexts/service.jsonld", 
"id": "<orchestrator.url>/service/observation", 
"type": "vital:ObservationService", 
"operations": [ 
{ 
"type": "vital:GetObservations", 
"hrest:hasAddress": "<orchestrator.url>/ppi/observation", 
"hrest:hasMethod": "hrest:POST" 
} 
] 
}, 
{ 
"@context": "http://vital-iot.eu/contexts/service.jsonld", 
"id": "<orchestrator.url>/service/monitoring", 
"type": "vital:MonitoringService", 
"operations": [ 
{ 
"type": "vital:GetSystemStatus", 
"hrest:hasAddress": "<orchestrator.url>/ppi/status", 
"hrest:hasMethod": "hrest:POST" 
}, 
{ 
"type": "vital:GetSensorStatus", 
"hrest:hasAddress": "<orchestrator.url>/ppi/sensor/status", 
"hrest:hasMethod": "hrest:POST" 
}, 
{ 
"type": "vital:GetSupportedPerformanceMetrics", 
"hrest:hasAddress": "<orchestrator.url>/ppi/performance", 
"hrest:hasMethod": "hrest:GET" 
}, 
{ 
"type": "vital:GetPerformanceMetrics", 
"hrest:hasAddress": "<orchestrator.url>/ppi/performance", 
"hrest:hasMethod": "hrest:POST" 
} 
] 
}, 
{ 
"@context": "http://vital-iot.eu/contexts/service.jsonld", 
"id": "<orchestrator.url>/service/operation", 
"type": "vital:OrchestratorService", 
"operations": [ 
{ 
"type": "vital:GetOperationList", 
"hrest:hasAddress": "<orchestrator.url>/operation", 
"hrest:hasMethod": "hrest:GET" 
}, 
{ 
"type": "vital:GetOperation", 
"hrest:hasAddress": "<orchestrator.url>/operation/{id}", 
"hrest:hasMethod": "hrest:GET" 
}, 
{ 
"type": "vital:CreateOperation", 
"hrest:hasAddress": "<orchestrator.url>/operation", 
"hrest:hasMethod": "hrest:POST" 
}, 
{ 
"type": "vital:UpdateOperation", 
"hrest:hasAddress": "<orchestrator.url>/operation/{id}", 
"hrest:hasMethod": "hrest:PUT" 
}, 
{ 
"type": "vital:DeleteOperation", 
"hrest:hasAddress": "<orchestrator.url>/operation/{id}", 
"hrest:hasMethod": "hrest:DELETE" 
}, 
{ 
"type": "vital:ExecuteOperation", 
"hrest:hasAddress": "<orchestrator.url>/execute/operation/", 
"hrest:hasMethod": "hrest:POST" 
}, 
{ 
"type": "vital:GetWorkflowList", 
"hrest:hasAddress": "<orchestrator.url>/workflow", 
"hrest:hasMethod": "hrest:GET" 
}, 
{ 
"type": "vital:GetWorkflow", 
"hrest:hasAddress": "<orchestrator.url>/workflow/{id}", 
"hrest:hasMethod": "hrest:GET" 
}, 
{ 
"type": "vital:CreateWorkflow", 
"hrest:hasAddress": "<orchestrator.url>/workflow", 
"hrest:hasMethod": "hrest:POST" 
}, 
{ 
"type": "vital:UpdateWorkflow", 
"hrest:hasAddress": "<orchestrator.url>/workflow/{id}", 
"hrest:hasMethod": "hrest:PUT" 
}, 
{ 
"type": "vital:DeleteWorkflow", 
"hrest:hasAddress": "<orchestrator.url>/workflow/{id}", 
"hrest:hasMethod": "hrest:DELETE" 
}, 
{ 
"type": "vital:ExecuteWorkflow", 
"hrest:hasAddress": "<orchestrator.url>/execute/workflow", 
"hrest:hasMethod": "hrest:POST" 
}, 
{ 
"type": "vital:GetMetaServiceList", 
"hrest:hasAddress": "<orchestrator.url>/metaservice", 
"hrest:hasMethod": "hrest:GET" 
}, 
{ 
"type": "vital:GetMetaService", 
"hrest:hasAddress": "<orchestrator.url>/metaservice/{id}", 
"hrest:hasMethod": "hrest:GET" 
}, 
{ 
"type": "vital:DeployMetaService", 
"hrest:hasAddress": "<orchestrator.url>/metaservice", 
"hrest:hasMethod": "hrest:POST" 
}, 
{ 
"type": "vital:UndeployMetaService", 
"hrest:hasAddress": "<orchestrator.url>/metaservice/{id}", 
"hrest:hasMethod": "hrest:DELETE" 
} 
] 
} 
], 
"performance": { 
"metrics": [ 
{ 
"type": "http://vital-iot.eu/ontology/ns/SysUptime", 
"id": "<orchestrator.url>sensor/monitoring/sysUptime" 
}, 
{ 
"type": "http://vital-iot.eu/ontology/ns/UsedMem", 
"id": "<orchestrator.url>sensor/monitoring/usedMem" 
}, 
{ 
"type": "http://vital-iot.eu/ontology/ns/AvailableMem", 
"id": "<orchestrator.url>sensor/monitoring/availableMem" 
}, 
{ 
"type": "http://vital-iot.eu/ontology/ns/ServedRequests", 
"id": "<orchestrator.url>sensor/monitoring/servedRequests" 
}, 
{ 
"type": "http://vital-iot.eu/ontology/ns/Errors", 
"id": "<orchestrator.url>sensor/monitoring/errors" 
}, 
{ 
"type": "http://vital-iot.eu/ontology/ns/SysLoad", 
"id": "<orchestrator.url>sensor/monitoring/sysLoad" 
}, 
{ 
"type": "http://vital-iot.eu/ontology/ns/PendingRequests", 
"id": "<orchestrator.url>sensor/monitoring/pendingRequests" 
}, 
{ 
"type": "http://vital-iot.eu/ontology/ns/MaxRequests", 
"id": "<orchestrator.url>sensor/monitoring/maxRequests" 
} 
] 
}, 
"observation": { 
"@context": "http://vital-iot.eu/contexts/measurement.jsonld", 
"id": "<orchestrator.url>/sensor/monitoring/observation/servedRequests/<observation.id>", 
"type": "ssn:Observation", 
"ssn:observationProperty": { 
"type": "vital:servedRequests" 
}, 
"ssn:observationResultTime": { 
"time:inXSDDateTime": "2015-06-14T19:37:22Z" 
}, 
"ssn:observationResult": { 
"type": "ssn:SensorOutput", 
"ssn:hasValue": { 
"type": "ssn:ObservationValue", 
"value": 5.0, 
"qudt:unit": "qudt:Number" 
} 
} 
} 
} 
} 
````

Reset databases and import the initial databases. 

> mongo vital-orchestrator --eval "db.CONFIGURATION.remove({})" 

> mongoimport --db vital-orchestrator --collection CONFIGURATION --file orchestrator.json 


> mongo vital-management --eval "db.CONFIGURATION.remove({})" 

> mongoimport --db vital-management --collection CONFIGURATION --file management.json 


5.    Vital Framework Components Installation 

* Clone the code (as vital user) 

> cd /home/vital 

> git clone https://github.com/VITALIoTOrg/vitaliot.git 

> cd vitaliot 

Test that it compiles correctly: (it will download a lot of dependency jar files) 


* Install Components 

> mvn clean install 


Note: Do not run the above steps with ‘sudo’, in such a case 

cd /home/vital 

sudo chown -R vital:vital * 

And re-run the mvn clean install step 


* Install Development Tools 

> cd /home/vital/vitaliot/vital-development-tools/ 

> npm install 

> grunt build 

> cd /home/vital/vitaliot/vital-development-tools-router 

> npm install 

> forever start app.js 


Go to http://local.vital-iot.eu:3999/. 





[1] You should have the self-signed certificate and key, to copy them in the /etc/apache2 folder. If not available from the initial Wildfly configuration, generate them specifying CN=local.vital-iot.eu and using vitalpass as password. You should have the self-signed certificate and key, to copy them in the /etc/apache2 folder. If not available from the initial Wildfly configuration, generate them specifying CN=local.vital-iot.eu and using vitalpass as password: 

sudo openssl req -x509 -nodes -days 3650 -newkey rsa:2048 -keyout vital.key -out vital.crt 
sudo openssl pkcs12 -export -name vital -in vital.crt -inkey vital.key -out keystore.p12 
sudo keytool -importkeystore -destkeystore vital.jks -srckeystore keystore.p12 -srcstoretype pkcs12 -alias vital 

The certificate shall be imported also in the java keystore: 
sudo keytool -import -trustcacerts -alias Vitaltrusted -file /home/vital/configuration/vital.crt -keystore cacerts -storepass changeit