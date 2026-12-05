# Third-Party Notices

This project's own code is released under the MIT License (see `LICENSE`).
It uses the following third-party components, each under its own open license.

## Font Awesome Free 6.5.0
- Used for: UI icons in the Thymeleaf templates (`src/main/resources/templates/`).
- How it's included: loaded from the cdnjs CDN via a `<link>` tag. No Font Awesome files are bundled in this repository.
- License: Font Awesome Free License: icons under CC BY 4.0, fonts under SIL OFL 1.1, code under MIT.
  https://fontawesome.com/license/free
- Copyright: Fonticons, Inc.

## Apache Maven Wrapper
- Used for: `mvnw`, `mvnw.cmd`, `.mvn/wrapper/maven-wrapper.properties` (build scripts).
- License: Apache License 2.0. https://www.apache.org/licenses/LICENSE-2.0
- Copyright: The Apache Software Foundation.

## Build dependencies
Spring Boot, Spring Security, Hibernate, MapStruct, jjwt, the PostgreSQL JDBC driver, Spring Data Redis, and springdoc-openapi are downloaded by Maven at build time from `pom.xml`. They are not bundled here. Each is distributed under its own open-source license (Apache 2.0, MIT, BSD, or LGPL).
