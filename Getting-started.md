# Table of contents
* [Binaries](#binaries)
* [Sikuli extension client](#sikuli-extension-client)
* [File extension client](#file-extension-client)

# Binaries

Binaries and dependency information for Maven, Gradle and other build tools can be found at [http://search.maven.org](http://search.maven.org/#search%7Cga%7C1%7Cio.sterodium).

#### For Maven:

```xml
<dependency>
    <groupId>io.sterodium</groupId>
    <artifactId>sikuli-extension-client</artifactId>
    <version>x.y.z</version>
</dependency>
<dependency>
    <groupId>io.sterodium</groupId>
    <artifactId>file-extension-client</artifactId>
    <version>x.y.z</version>
</dependency>
```

# Sikuli extension client

Get session id from RemoteWebDriver

```java
String sessionId = remoteWebDriver.getSessionId();
```

Create Sikuli client and upload images to selenium node:

```java
SikuliExtensionClient client = new SikuliExtensionClient(host, port, sessionId);
client.uploadResourceBundle("my_images_folder");
```

Locate image on screen and click:

```java
TargetFactory targetFactory = client.getTargetFactory();
ImageTarget imageTarget = targetFactory.createImageTarget("image.png");

DesktopScreenRegion desktop = client.getDesktop();
ScreenRegion screenRegion = desktop.find(imageTarget);

Mouse mouse = client.getMouse();
mouse.click(screenRegion.getCenter());
```

Refer to [Sikuli docs](https://code.google.com/p/sikuli-api/wiki/BasicUsage?hl=en) for basic Sikuli API usage.

# File extension client

File upload to selenium node:

```java
FileExtensionClient fileExtensionClient = new FileExtensionClient(host, port, sessionId);
String uploadPath = fileExtensionClient.upload(resourceBundlePath);
```

File download from selenium node:

```java
FileExtensionClient fileExtensionClient = new FileExtensionClient(host, port, sessionId);
File fileFromNode = fileExtensionClient.download(pathToFile);
```
