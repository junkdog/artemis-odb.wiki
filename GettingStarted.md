## Maven

### Embracing Artemis
```xml
	<properties>
		<artemis.version>0.6.5</artemis.version>
	</properties>
	
	<dependencies>
		<!-- base library -->
		<dependency>
			<groupId>net.onedaybeard.artemis</groupId>
			<artifactId>artemis-odb</artifactId>
			<version>${artemis.version}</version>
		</dependency>
	</dependencies>

	<build>
		<plugins>
			<plugin>
				<groupId>net.onedaybeard.artemis</groupId>
				<artifactId>artemis-odb-maven-plugin</artifactId>
				<version>${artemis.version}</version>
				<executions>
					<execution>
						<goals>
							<!-- enables @PooledWeaver and @PackedWeaver -->
							<goal>artemis</goal>
							
							<!-- generates the component dependency matrix report -->
							<goal>matrix</goal>
						</goals>
					</execution>
				</executions>
			</plugin>
		</plugins>
	</build>
```

### Minimal (no weaving/compile-time transformations)
```xml
<dependency>
	<groupId>net.onedaybeard.artemis</groupId>
	<artifactId>artemis-odb</artifactId>
	<version>0.6.5</version>
</dependency>
```

## Gradle

Add to your core module:
```
  dependencies {
        // Support for artemis-odb
        compile "net.onedaybeard.artemis:artemis-odb:0.6.5"
        compile "net.onedaybeard.artemis:artemis-odb:0.6.5:sources"
    }
```

Add to your gwt module, if any.
```
  dependencies {
        compile "net.onedaybeard.artemis:artemis-odb-gwt:0.6.5"
        compile "net.onedaybeard.artemis:artemis-odb-gwt:0.6.5:sources"
        compile "net.onedaybeard.artemis:artemis-odb:0.6.5:sources"
}
```

## GWT

Check the [[GWT]] page.

## Direct Download

Jars can be downloaded manually from the maven repository:
 - **Main library:** http://repo1.maven.org/maven2/net/onedaybeard/artemis/artemis-odb/0.6.5/
 - **[Command-line tool][cli]:** http://repo1.maven.org/maven2/net/onedaybeard/artemis/artemis-odb-cli/0.6.5/
