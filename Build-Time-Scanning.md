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

task fatJar(type: Jar) {
    dependsOn serializedDIScan
    manifest {
        attributes 'Implementation-Title': 'Jar with Build Time JSON Scan File',
                'Implementation-Version': archiveVersion
    }
    archiveBaseName = project.name + '-all'
    from {
        configurations.runtimeClasspath.collect {
            it.isDirectory() ? it : zipTree(it)
        }
    }
    with jar
}

```

The code above when execited via `gradlew fatJar` will create fat jar with "tinydi-scanresult.json" inside. 

Maven
-----

tbd