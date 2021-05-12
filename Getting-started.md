## Install as dependency

### Step 1 - Maven
pom.xmlに以下を追加します
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
	<groupId>com.github.Be4rJP</groupId>
	<artifactId>Cinema4C</artifactId>
	<version>v1.0.1</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

### Step 2
"plugin.yml"に次の行のいずれかを追加します
```yaml
depend: [Cinema4C]
```
or
```yaml
softdepend: [Cinema4C]
```
example:
```yaml
name: ExamplePlugin
version: 1.0
description: example plugin.
depend: [Cinema4C]
```