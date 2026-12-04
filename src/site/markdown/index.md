## About AEM Mocks

Mock implementation of selected AEM APIs.

[![Maven Central](https://img.shields.io/maven-central/v/io.wcm/io.wcm.testing.aem-mock)](https://repo1.maven.org/maven2/io/wcm/io.wcm.testing.aem-mock/)
[![Maven Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdevops.wcm.io%2Fmaven-download-data%2Fartifact-download-data.json&query=%24%5B'io.wcm%3Aio.wcm.testing.aem-mock.core'%5D.downloads&label=downloads)](https://repo1.maven.org/maven2/io/wcm/io.wcm.testing.aem-mock/)


### Documentation

* [Usage](usage.html)
* [Test content loading and creation](usage-content-loader-builder.html)
* [Managing Maven Dependencies for AEM Mocks](usage-maven-dependencies.html)
* [Java ImageIO - Advanced Image File Format Support](usage-imageio.html)
* [API documentation (JUnit 4)](junit4/apidocs/)
* [API documentation (JUnit 5)](junit5/apidocs/)
* [Changelog](changes.html)


### Implemented mock features

The mock implementation supports:

* Access to [mocked OSGi][osgi-mock], [mocked JCR][jcr-mock] and [mocked Sling][sling-mock] environment provided by the Apache Sling project
* Resource access using different resource resolver types (see [Resource Resolver Types][sling-mock-rrtypes])
* Implementation of AEM WCM API objects `PageManager`, `Page`, `Template`, `ComponentManager`, `Component`, `TagManager`, `Tag`, `Designer`,
  `ComponentContext`, `EditContext`, `EditConfig`, `Style`, `ContentPolicy`, `ContentPolicyMapping`, `ContentPolicyManager`, `LanguageManager`
* Implementation of AEM DAM API objects `Asset`, `Rendition`, `ContentFragment`, `AssetStore`, `AssetHandler`.
* Implementation of AEM Granite API objects `ResourceCollectionManager`, `ResourceCollection`
* JUnit rule `AemContext` for easy access to all context objects and registering adapter factories and OSGi services
* Import and create test content for unit tests (see [Test content loading and creation](usage-content-loader-builder.html))
* Registers OSGi services and adapter factories supported by the mock implementations
* Full support for Sling Models
* Setting run modes
* Layer adapter factory
* Context Plugins


### Version Support Matrix

|AEM Mock version         |AEM version supported |JUnit version supported |Java version required
|-------------------------|----------------------|------------------------|----------------------
|AEM Mock 5.8.0 or higher |AEM 6.5.24+, AEM 6.6.2+, AEMaaCS  |JUnit 4, JUnit 5+        |Java 11+
|AEM Mock 5.5.0 - 5.7.4   |AEM 6.5.17+, AEM 6.6.0+, AEMaaCS  |JUnit 4, JUnit 5+        |Java 11+
|AEM Mock 5.0.0 - 5.4.4   |AEM 6.5.7+, AEMaaCS   |JUnit 4, JUnit 5        |Java 8/Java 11 since 5.2
|AEM Mock 4.x             |AEM 6.4+, AEMaaCS     |JUnit 4, JUnit 5        |Java 8
|AEM Mock 3.x             |AEM 6.3+              |JUnit 4, JUnit 5        |Java 8
|AEM Mock 2.x             |AEM 6.2+              |JUnit 4, JUnit 5        |Java 7/Java 8 since 2.2.2
|AEM Mock 1.x             |AEM 6.0+              |JUnit 4                 |Java 7


### Further Resources

* [adaptTo() 2021 Talk: What's new in AEM Mocks][adaptto-talk-2021-whats-new-in-aem-mocks]
* [Ask the AEM Community Expert March 2019: Unit Testing with AEM Mocks][atace-03-19-unit-testing-with-aem-mocks-video] | [Slides][atace-03-19-unit-testing-with-aem-mocks-slides]
* [adaptTo() 2018 Talk: JUnit 5 and Sling/AEM Mocks][adaptto-talk-2018-junit5-sling-aem-mocks]
* [adaptTo() 2016 Talk: Unit Testing with Sling & AEM Mocks][adaptto-talk-2016-unittesting-sling-aem-mocks]
* [adaptTo() 2014 Lightning Talk: Mock AEM & Co for Unit Tests][adaptto-talk-2014-mock-aem-unit-tests]


### GitHub Repository

Sources: https://github.com/wcm-io/io.wcm.testing.aem-mock


[osgi-mock]: https://sling.apache.org/documentation/development/osgi-mock.html
[jcr-mock]: https://sling.apache.org/documentation/development/jcr-mock.html
[sling-mock]: https://sling.apache.org/documentation/development/sling-mock.html
[sling-mock-rrtypes]: https://sling.apache.org/documentation/development/sling-mock.html#resource-resolver-types
[adaptto-talk-2021-whats-new-in-aem-mocks]: https://adapt.to/2021/en/schedule/whats-new-in-aem-mocks.html
[adaptto-talk-2018-junit5-sling-aem-mocks]: https://adapt.to/2018/en/schedule/junit-5-and-sling-aem-mocks.html
[adaptto-talk-2016-unittesting-sling-aem-mocks]: https://adapt.to/2016/en/schedule/unit-testing-with-sling-aem-mocks.html
[adaptto-talk-2014-mock-aem-unit-tests]: https://adapt.to/2014/en/schedule/lightning-talks.html
[atace-03-19-unit-testing-with-aem-mocks-video]: https://youtu.be/1xPzcukvzNk
[atace-03-19-unit-testing-with-aem-mocks-slides]: slides/190319_AtACE_UnitTestingWithAEMMocks.pdf
