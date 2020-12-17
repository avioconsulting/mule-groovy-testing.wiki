In order to use the mule-groovy-testing framework you will configure your existing Mule 4 project to contain the required repositories, dependencies and plugins, and then create your groovy test cases within your Mule project.

1. Add the following repositories to your pom.xml if they don't exist:
```xml
      <repository>
            <id>maven-central</id>
            <name>maven central</name>
            <url>http://central.maven.org/maven2/</url>
            <layout>default</layout>
        </repository>
        <repository>
            <id>avio-releases</id>
            <name>AVIO Releases Repository</name>
            <url>https://devops.avioconsulting.com/nexus/repository/avio-releases/</url>
        </repository>
        <repository>
            <id>anypoint-exchange</id>
            <name>Anypoint Exchange</name>
            <url>https://maven.anypoint.mulesoft.com/api/v1/maven</url>
            <layout>default</layout>
        </repository>
```
2. Add the following pluginRepositories to your pom.xml if they don't exist:
```xml
        <pluginRepository>
            <id>avio-releases</id>
            <name>AVIO Releases Repository</name>
            <url>https://devops.avioconsulting.com/nexus/repository/avio-releases/</url>
        </pluginRepository>
        <pluginRepository>
            <id>groovy</id>
            <name>Groovy</name>
            <layout>default</layout>
            <url>https://dl.bintray.com/groovy/maven/</url>
            <snapshots>
                <enabled>false</enabled>
            </snapshots>
        </pluginRepository>
```
3.  Be sure you have your AVIO Nexus and Anypoint credentials set in your settings.xml with the corresponding server ids:
```xml
    <server>
      <id>anypoint-exchange</id>
      <username>adesjardin-avio</username>
      <password>XXXXXXXXXXXXXXX</password>
    </server> 
    <server>
      <id>avio-releases</id>
      <username>adesjardin@avioconsulting.com</username>
      <password>XXXXXXXXXXXXXXXXX</password>
    </server>
```
4.  Add the following properties to your pom.xml:
```xml
<properties>
...
    <groovy.compiler.version>2.4.15</groovy.compiler.version>
</properties>
```
5.  Add the following resource and plugin configuration to the <build> section of your pom.xml:
```xml
<build>
    <!-- This resources section isn't required but it will help IntelliJ, if you choose
         to use IntelliJ, immediately understand the src/main/mule needs to be
        "compiled" to target/classes when it builds the project -->
    <resources>
        <resource>
            <directory>${project.basedir}/src/main/resources</directory>
        </resource>
        <resource>
            <directory>${project.basedir}/src/main/mule</directory>
        </resource>
    </resources>
    <plugins>
        <plugin>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.6.1</version>
            <configuration>
                <compilerId>groovy-eclipse-compiler</compilerId>
            </configuration>
            <dependencies>
                <dependency>
                    <groupId>org.codehaus.groovy</groupId>
                    <artifactId>groovy-eclipse-compiler</artifactId>
                    <version>3.0.0-01</version>
                </dependency>
                <dependency>
                    <groupId>org.codehaus.groovy</groupId>
                    <artifactId>groovy-eclipse-batch</artifactId>
                    <version>${groovy.compiler.version}-02</version>
                </dependency>
            </dependencies>
        </plugin>
        <plugin>
            <groupId>com.avioconsulting.mule</groupId>
            <artifactId>dependency-resolver-maven-plugin</artifactId>
            <version>1.0.4</version>
            <executions>
                <execution>
                    <id>generate-dep-graph</id>
                    <goals>
                        <goal>resolve</goal>
                    </goals>
                    <phase>generate-test-resources</phase>            
                </execution>
            </executions>
        </plugin>
    </plugins>
```
6.  Add the following dependencies to your pom.xml:
```xml
<dependencies>
    <dependency>
        <groupId>org.codehaus.groovy</groupId>
        <artifactId>groovy-all</artifactId>
        <version>${groovy.compiler.version}</version>
        <!-- Doesn't need to be deployed in ZIP -->
        <scope>provided</scope>
    </dependency>
    <dependency>
        <groupId>com.avioconsulting.mule</groupId>
        <artifactId>testing</artifactId>
        <version>2.0.47</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

7. As you go, add respective jaxb2-maven-plugin or jsonschema2pojo-maven-plugin usages to generate sources to use during tests
 
8. Create your test classes

**NOTE:** If you do much SOAP work in your project, XMLBeans, which WS-Consumer/Mule uses, can have performance issues with some schema/WSDL combinations when JVM assertions are enabled. This problem does not show up with pure MUnit because MUnit does not rely on JUnit test runs via Surefire but this approach does. You might want to tell Surefire to not enable assertions (which it does by default) using the following plugin snippet:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>2.22.0</version>
    <configuration>
        <!-- XMLBeans and some schemas have performance issues when running tests with assertions enabled -->
        <enableAssertions>false</enableAssertions>
    </configuration>
</plugin>
```

9. Running - You can use Studio/Eclipse (with Groovy's Eclipse plugin) or IntellIJ. IntelliJ will provide the better experience. If you do use IntelliJ, under Preferences->Build/Execution/Deployment->Build Tools->Maven->Importing, change `Phase to be used for folders update` to `generate-test-resources`. Then whenever you update Maven folders, this will ensure that any generated code AND the `mule4_dependencies.json` file are created inside the `target` directory. 
