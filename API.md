## Maven
Before you can use the API, you must first include the _LibSequence_ Artifact into your plugin build. For this you must add the following lines to your _pom.xml_ file.

    <repositories>
        ....
        <!-- This adds the Polarwolf repository to the build -->
        <repository>
            <id>polarwolf-repo</id>
            <url>https://polarwolf.de/mvn-repo/</url>
        </repository>
        ....
    </repositories>

    <dependencies>
        ....
        <!--This adds LibSequence to the build -->
        <dependency>
            <groupId>de.polarwolf</groupId>
            <artifactId>LibSequence</artifactId>
            <version>2.0</version>
            <scope>provided</scope>
        </dependency>
        ....
    </dependencies>

## API-Provider
Before you can use one of the three parts of LibSequence (Sequencer, Directory and Controller), you must fetch the LibSequenceAPI-Object first.

    LibSequenceAPI lsAPI = LibSequenceProvider.getAPI();

With this API-Object you get access to the three module-specific APIs, so you can execute all functions as described in the following chapters.

Internally the plugin is divided into sections called "Managers". The LibSequenceAPI is a comprehensive function-library presenting access to all the functions exported by the different managers.

Please see the sidebar on the right to select a topic.
