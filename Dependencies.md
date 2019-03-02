# Dependencies

## List
This is the list of libraries that are directly referenced in the pom.xml files (main, core, web) as dependencies. Transitive dependencies required by this libraries are not listed.

groupId | artifactId | currently<br/>used<br/>version | latest<br/>version<br/>available | scope
------- | ---------- | ---------------------- | ------------------------ | -----
org.akaza.openclinica | OpenClinica-core | 3.14 | - | compile
antlr | antlr | 2.7.6<br/>(Jan-2006) | **replaced by**<br/>org.antlr:antlr4<br/>4.7.1<br/>(Dec-2018)| compile
cglib | cglib-nodep | 2.1_3<br/>(Nov-2005) | 3.2.10<br/>(Dec-2018)| compile
ch.qos.logback | logback-access | 1.1.2<br/>(Apr-2014) | 1.2.3<br/>(Mar-2017)| compile
ch.qos.logback | logback-classic | 1.1.2<br/>(Apr-2014) | 1.2.3<br/>(Mar-2017)| compile
ch.qos.logback | logback-core | 1.1.2<br/>(Apr-2014) | 1.2.3<br/>(Mar-2017)| compile
com.ecyrd.speed4j | speed4j | 0.12<br/>(Oct-2011) | 0.18<br/>(Oct-2013) | compile
com.googlecode.<br/>ehcache-spring-annotations | ehcache-spring-annotations | 1.1.3<br/>(Mar-2011) | 1.2.0<br/>(Sep-2011)| compile
com.lowagie | itext | 2.1.2<br/>(May-2008) | **replaced by**<br/>com.itextpdf:itextpdf<br/>5.5.13<br/>(Jan-2018) | compile
com.mockrunner.jdk15.jee5 | mockrunner | 0.4.2 | **available from the OC repo only**<br/>the successor might be<br/>com.mockrunner:mockrunner<br/>2.0.1<br/>(May-2018) | test
com.mockrunner.jdk15.jee5 | mockrunner-servlet | 0.4.2 | **available from the OC repo only**<br/>the successor might be<br/>com.mockrunner:mockrunner<br/>2.0.1<br/>(May-2018) | test
commons-beanutils | commons-beanutils | 1.8.0<br/>(Aug-2008) | 1.9.3<br/>(Sep-2016) | runtime
commons-beanutils | commons-beanutils-core | 1.8.3<br/>(Mar-2010) | **obsolete** _This artifact was moved to: commons-beanutils:commons-beanutils_ | compile
commons-collections | commons-collections | 3.2.1<br/>(Apr-2008) | **replaced by**<br/>org.apache.commons:commons-collections4<br/>4.3<br/>(Feb-2019)| compile
commons-dbcp | commons-dbcp | 1.4<br/>(Feb-2010) | **replaced by**<br/>org.apache.commons:commons-dbcp2<br/>2.6.0<br/>(Feb-2019) | compile
commons-digester | commons-digester | 1.7<br/>(Nov-2005) | **replaced by**<br/>org.apache.commons:commons-digester3<br/>3.2<br/>(Dec-2011) | compile
commons-fileupload | commons-fileupload | 1.2.1<br/>(Feb-2018) | 1.4<br/>(Dec-2018)| compile
commons-httpclient | commons-httpclient | 3.1<br/>(Aug-2009) | **replaced by**<br/>org.apache.httpcomponents:httpclient<br/>4.5.7<br/>(Jan-2019) | test
commons-io | commons-io | 1.4<br/>(Jan-2008) | 2.6<br/>(Oct-2017)| compile
commons-lang | commons-lang | 2.3<br/>(Feb-2007) | **replaced by**<br/>org.apache.commons:commons-lang3<br/>3.8.1<br/>(Sep-2018) | compile
commons-math | commons-math | 1.1<br/>(Dec-2005) | **replaced by**<br/>org.apache.commons:commons-math3<br/>3.6.1<br/>(Mar-2016) | compile
commons-validator | commons-validator | 1.3.1<br/>(Dec-2006) | 1.6<br/>(Feb-2017)| compile
com.sun.jersey.contribs | jersey-spring | 1.13<br/>(Jun-2012) | 1.19.4<br/>(May-2017) | compile
com.sun.jersey | jersey-client | 1.17.1<br/>(Feb-2013) | **replaced by**<br/>org.glassfish.jersey.core:jersey-client<br/>2.28<br/>Jan-2019 | compile
com.sun.jersey | jersey-server | 1.17.1<br/>(Feb-2013) | **replaced by**<br/>org.glassfish.jersey.core:jersey-server<br/>2.28<br/>Jan-2019 | compile
httpunit | httpunit | 1.6.1<br/>(Jan-2006) | **replaced by**<br/>org.httpunit:httpunit<br/>1.7.3<br/>(Sep-2018) | test
io.dropwizard.metrics | metrics-core | 3.1.2<br/>(Apr-2015) | 4.0.5<br/>(Dec-2018) | compile
io.dropwizard.metrics | metrics-healthchecks | 3.1.0<br/>(Sep-2014) | 4.0.5<br/>(Dec-2018) | compile
io.dropwizard.metrics | metrics-jvm | 3.1.2<br/>(Apr-2015) | 4.0.5<br/>(Dec-2018) | compile
javassist | javassist | 3.8.0.GA<br/>(Jul-2008) | **replaced by**<br/>org.javassist:javassist<br/>3.24.1-GA<br/>(Dec-2018) | compile
javax.mail | mail | 1.4<br/>(May-2006) | **replaced by**<br/>javax.mail:javax.mail-api<br/>1.6.2<br/>(Aug-2018)| compile
javax.servlet | javax.servlet-api | 3.1.0<br/>(Apr-2013) | 4.0.1<br/>(Apr-2018)| provided
javax.servlet | jstl | 1.1.2<br/>(Nov-2005) | **replaced by**<br/>javax.servlet.jsp.jstl:jstl<br/>1.2<br/>(May-2015) | runtime
javax.servlet | servlet-api | 2.4<br/>(Nov-2005) | **replaced by**<br/>javax.servlet:javax.servlet-api<br/>4.0.1<br/>(Apr-2018) | provided
javax.servlet.jsp | jsp-api | 2.0<br/>(Jul-2006) | **replaced by**<br/>javax.servlet.jsp:javax.servlet.jsp-api<br/>2.3.3<br/>(Aug-2018) | provided
javax.transaction | transaction-api | 1.1<br/>(Jan-2010) | already the latest version | compile
javax.validation | validation-api | 1.0.0.GA<br/>(Feb-2010) | 2.0.1.Final<br/>(Dec-2017) | compile
joda-time | joda-time | 1.6<br/>(Dec-2008) | 2.10.1<br/>(Oct-2018) | compile
junit | junit | 4.11<br/>(Nov-2012) | **replaced by**<br/>org.junit.jupiter:junit-jupiter-api<br/>5.4.0<br/>(Feb-2019)| test
log4jdbc | log4jdbc4 | 1.2 | **available from the OC repo only** | compile
log4j | log4j | 1.2.14<br/>(Dec-2006) | **replaced by**<br/>org.apache.logging.log4j:log4j-core<br/>2.11.2<br/>(Feb-2019)| compile
net.sf.ehcache | ehcache-core | 2.1.0 | | pom</type></dependency>
net.sf.ezmorph | ezmorph | 1.0.6 | |
net.sf.json-lib | json-lib | 2.4 | |
net.sf.saxon | saxon | 8.7 | |
net.sf.saxon | saxon-dom | 8.7 | |
net.sourceforge.jexcelapi | jxl | 2.6.10 | | compile
net.sourceforge.pjl-comp-filter | pjl-comp-filter | 1.6.4 | |
opensymphony | sitemesh | 2.3 | |
oracle.ojdbc14 | ojdbc14 | 10g | |
org.akaza.openclinica.odm | openclinica-odm | 2.2 | |
org.apache.poi | poi | 3.0.1-FINAL | | compile
org.apache.ws.commons.schema | XmlSchema | 1.4.7 | |
org.apache.xmlgraphics | fop | 1.0 | |
org.apache.xmlgraphics | xmlgraphics-commons | 1.4 | |
org.codehaus.castor | castor | 1.2 | |
org.codehaus.castor | castor-core | 1.3.3 | |
org.codehaus.castor | castor-xml | 1.3.1 | |
org.codehaus.jackson | jackson-core-asl | 1.5.3 | |
org.codehaus.jackson | jackson-core-lgpl | 1.8.1 | |
org.codehaus.jackson | jackson-mapper-asl | 1.5.3 | |
org.codehaus.jackson | jackson-mapper-lgpl | 1.8.1 | |
org.codehaus.janino | janino | 2.7.5 | |
org.dbunit | dbunit | 2.4.9 | | test
org.freemarker | freemarker | 2.3.19 | |
org.hibernate | hibernate-annotations | 3.5.1-Final | |
org.hibernate | hibernate-core | 3.5.1-Final | |
org.hibernate | hibernate-validator | 4.0.2.GA | |
org.jdom | jdom | 1.1 | | compile
org.jmesa | jmesa | 2.4.2-oc | |
org.liquibase | liquibase-core | 1.9.5 | |
org.liquibase | liquibase-plugin | 1.9.5.0 | |
org.mockito | mockito-all | 1.9.5 | | test
org.mvel | mvel2 | 2.0.19 | |
org.quartz-scheduler | quartz | 1.8.6 | |
org.quartz-scheduler | quartz-oracle | 1.8.6 | |
org.slf4j | jcl-over-slf4j | 1.7.6 | | runtime
org.slf4j | jul-to-slf4j | 1.7.6 | |
org.slf4j | slf4j-api | 1.7.6 | |
org.slf4j | slf4j-log4j12 | 1.7.6 | | test
org.springframework | spring-aop | 3.0.5.RELEASE | |
org.springframework | spring-aspects | 3.0.5.RELEASE | |
org.springframework | spring-context | 3.0.5.RELEASE | |
org.springframework | spring-jdbc | 3.0.5.RELEASE | |
org.springframework | spring-orm | 3.0.5.RELEASE | |
org.springframework | spring-oxm | 3.0.5.RELEASE | |
org.springframework | spring-test | 3.0.5.RELEASE | |
org.springframework | spring-tx | 3.0.5.RELEASE | |
org.springframework | spring-web | 3.0.5.RELEASE | |
org.springframework | spring-web | 3.0.5.RELEASE | |
org.springframework | spring-webmvc | 3.0.5.RELEASE | |
org.springframework.security | spring-security-acl | 3.0.5.RELEASE | |
org.springframework.security | spring-security-config | 3.0.5.RELEASE | |
org.springframework.security | spring-security-core | 3.0.5.RELEASE | |
org.springframework.security | spring-security-ldap | 3.0.5.RELEASE | |
org.springframework.security | spring-security-taglibs | 3.0.5.RELEASE | |
org.springframework.security | spring-security-web | 3.0.5.RELEASE | |
org.springframework.security | spring-security-web | 3.0.5.RELEASE | | test
org.springframework.security.oauth | spring-security-oauth | 1.0.0.M2 | |
oro | oro | 2.0.8 | | compile
postgresql | postgresql | 9.1-901-1.jdbc4 | | runtime
rome | rome | 1.0 | | compile
rome | rome-fetcher | 1.0 | | compile
struts | struts | 1.2.4 | | test
taglibs | standard | 1.1.2 | | runtime
xom | xom | 1.2.5 | |

## necessary updates
### [commons-fileupload:commons-fileupload](https://mvnrepository.com/artifact/commons-fileupload/commons-fileupload)
reason: There are security issues (high and moderate severity) with versions < 1.3.3.  
proposed update: version 1.3.3 or higher (currently 1.4)

### [com.mockrunner.jdk15.jee5:mockrunner](https://openclinica.jfrog.io/openclinica/libs-release/com/mockrunner/jdk15/jee5/mockrunner/0.4.2/)
This lib is only available from the OC repository.<br/>
_com.mockrunner:mockrunner_ is public available and might be an alternative.

### [com.mockrunner.jdk15.jee5:mockrunner-servlet](https://openclinica.jfrog.io/openclinica/libs-release/com/mockrunner/jdk15/jee5/mockrunner-servlet/0.4.2/)
This lib is only available from the OC repository.<br/>
_com.mockrunner:mockrunner-servlet_ is public available and might be an alternative.