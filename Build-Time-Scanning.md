Main Idea
=========

After compiling the application, an additional class path scan result in the form of JSON file will be stored in the 'resources' directory of the produced JAR file, which can be used by TinyDI as an alternative to obtaining the same information at run time.

Gradle
------

```
plugins {
    id 'java'
}

task copyToLib(type: Copy) {
    into "${buildDir}/libs"
    from configurations.runtimeClasspath
}
build.dependsOn(copyToLib)

task serializedDIScan(type: JavaExec) {
    dependsOn copyToLib

    mkdir "${buildDir}/resources/main"

    workingDir = file(buildDir)
    classpath = fileTree("${buildDir}/libs")
    mainClass = "com.github.zhgzhg.tinydi.build.BuildTimeScan"

    // -od = output directory, -bp = base root package to be scanned
    // for more info read the javadoc of com.github.zhgzhg.tinydi.build.BuildTimeScan
    args = [ "-od${buildDir}/resources/main", '-bptinydi.helloworld']
}
jar.dependsOn(serializedDIScan)

```

The code above when executed via `gradlew build` will create project's jar with "tinydi-scanresult.json" inside. 

Maven
-----

Add the following fragment to the `pom.xml` file:

```
<build>
    <plugins>
        <plugin>
            <groupId>org.codehaus.mojo</groupId>
            <artifactId>exec-maven-plugin</artifactId>
            <version>3.0.0</version>
            <executions>
                <execution>
                    <phase>process-classes</phase>
                    <goals>
                        <goal>java</goal>
                    </goals>
                </execution>
            </executions>
            <configuration>
                <mainClass>com.github.zhgzhg.tinydi.build.BuildTimeScan</mainClass>
                <commandlineArgs>-od${project.build.outputDirectory} -bptinydi.helloworld</commandlineArgs>
                <addResourcesToClasspath>true</addResourcesToClasspath>
                <!-- Avoid IllegalThreadStateException if you use
                     ForkJoinPool.commonPool() see:
                         https://stackoverflow.com/a/25166013/3950982
                         https://github.com/classgraph/classgraph/issues/221
                -->
                <cleanupDaemonThreads>false</cleanupDaemonThreads>
            </configuration>
        </plugin>
    </plugins>
</build>
```

When executed with `mvnw clean package` the produced jar will contain "tinydi-scanresult.json" file inside.