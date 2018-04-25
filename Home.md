

### Usage

```java
		Blockchain bc = new EthereumBlockchain(nodes, accounts);

		BCTransaction tr = new BCTransaction();
		String trid = bc.saveTransaction(tr);

		BCTransaction tr2 = bc.readTransaction(trid);

```

### Dependencies

- SLF4J
- Spring Web
Using only Spring `RestTemplate`.

Also requires one of JSON library, that Spring supports:
- Jackson (prefered and tested)
- gson
The library should just be on classpath.

The resulting declaration within maven will be

```xml
	<properties>
		...
		<blockchain-driver.version>0.1.0</blockchain-driver.version>
	</properties>
	
	<dependencies>
		...
		<dependency>
			<groupId>bcc</groupId>
			<artifactId>blockchain</artifactId>
			<version>${blockchain-driver.version}</version>
		</dependency>
		<dependency>
			<groupId>com.fasterxml.jackson.core</groupId>
			<artifactId>jackson-databind</artifactId>
			<version>2.8.10</version>
		</dependency>
	</dependencies>
```

Or within Spring Boot app (with `spring-boot-starter-web`)

```xml
	<properties>
		...
		<blockchain-driver.version>0.1.0</blockchain-driver.version>
	</properties>
	
	<dependencies>
		...
		<dependency>
			<groupId>bcc</groupId>
			<artifactId>blockchain</artifactId>
			<version>${blockchain-driver.version}</version>
		</dependency>
	</dependencies>
```

Or with Gradle

```gradle
	compile 'bcc:blockchain:0.1.0'

```

