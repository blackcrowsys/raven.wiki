# Including in your project
Raven is available from jitpack.io. To include, you will need to include jitpack.io repository and then add the dependancy.

## Maven

**Repository**
> <repositories>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
</repositories>

**Dependency**
> <dependency>
	<groupId>com.github.blackcrowsys</groupId>
	<artifactId>raven</artifactId>
	<version>1.0.0</version>
</dependency>

##  Gradle

Add the following repository:
`maven { url 'https://jitpack.io' }`

Add the following dependancy:
`dependencies {`
	        `compile 'com.github.blackcrowsys:raven:1.0.0'`
	`}`