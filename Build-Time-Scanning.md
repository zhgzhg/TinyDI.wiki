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


### Android

TinyDI provides the `tinydi.android-json-scan-appender-plugin` which interacts with the Android Gradle Plugin (AGP) in order to generate static scan JSON results during compilation. In this scenario the "tinydi-scanresult.json" will be written in the "_src/main/assets_" directory of the project.

The plugin requires AGP v7.4.1 or later, and can be used in the following way:

_build.gradle_:
```
buildscript {
  dependencies {
    classpath 'com.github.zhgzhg.tinydi:android-json-scan-appender-plugin:0.3.0'
  }
}
```

app's _build.gradle_:
```
plugins {
  id 'com.android.application'
  id 'tinydi.android-json-scan-appender-plugin'
}

tinidiStaticJsonScanForAndroid {
    scanArgs = [ "-bptinydi.helloworld" ]
}
```

The `tinidiStaticJsonScanForAndroid` extension block supports the following options:
* scanArgs - an array of additional parameters passed to the _com.github.zhgzhg.tinydi.build.BuildTimeScan_ utility
* buildTargets - an array of build targets activating the plugin. By default is `[ "Debug", "Release" ]`.
* cleanProducedAssets - boolean flag, which if set will remove the generated scan JSON file from the assets directory. By default is `true`.
* removeClassPathInfo - boolean flag, which if set will remove the overridden class path data from the scan JSON file. By default is `true`.

It is recommended to combine the plugin with desugared Java 11 language features (which requires AGP 7+ and Gradle 7+):

app's _build.gradle_:
```
android {
  // ...
  compileOptions {
    coreLibraryDesugaringEnabled true
    sourceCompatibility JavaVersion.VERSION_11
    targetCompatibility JavaVersion.VERSION_11
  }
  dependencies {
    coreLibraryDesugaring 'com.android.tools:desugar_jdk_libs:2.0.2'
  }
  // ...
}
```

#### JPMS
For compatility reasons `tinydi.android-json-scan-appender-plugin` does not define a named JPMS module, however it declares an automatic module name called `com.github.zhgzhg.tinydi.android_json_scan_appender_plugin`.
 

Maven
-----

Add the following fragment to the `pom.xml` file:

```
<build>
    <plugins>
        <plugin>
            <groupId>org.codehaus.mojo</groupId>
            <artifactId>exec-maven-plugin</artifactId>
            <version>3.1.0</version>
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


