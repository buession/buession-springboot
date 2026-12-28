# AGENTS.md

## Build and verify

- This is a multi-module Maven library of Spring Boot auto-configurations, not a runnable application. The aggregator is `buession-springboot-parent/`; there is no root `pom.xml` and no Maven wrapper.
- Full build (the README flow): `cd buession-springboot-parent && mvn install`
- Focused module build: `mvn -f buession-springboot-parent/pom.xml -pl :buession-springboot-web -am install -DskipTests`
- JDK 17+ and Maven 3.5+ are required. Dependency versions come from the external parent `com.buession:parent:5.0.2` (Spring Boot 3.5.16); module POMs normally should not pin managed dependency versions.
- If Maven cannot resolve the parent POM, install the matching `buession-parent` version locally first; current `5.0.2` may not be on Maven Central yet.
- Checkstyle runs in the `validate` phase using the root `checkstyle.xml`; the plugin configuration is inherited from the external parent.
- There are currently no real tests: surefire includes `**/*Test.java` and `**/*Tests.java`, but the two files under `src/test` are a test application and a utility class. Compile/install is the practical verification.
- No GitHub Actions job runs the Maven test suite. The workflows are docs deployment and security scans (CodeQL may compile via autobuild); `.travis.yml` is legacy JDK 8 configuration.

## Architecture

- `buession-springboot-boot` is the base module: `Application`/`Launcher`/`Daemon` abstractions plus core auto-configuration. Every other module depends on it.
- Dependency layering: `datasource` is used by `mybatis`; `httpclient` by `captcha`; `cache` by `shiro`. `web` contains separate `servlet` and `reactive` auto-configuration; `pac4j` and `shiro` are auth integrations; `cli`, `geoip`, and `mongodb` are smaller integrations.
- Each module is a library JAR with package root `com.buession.springboot.<module>`. Auto-configuration classes use `@AutoConfiguration` and `@EnableConfigurationProperties`; configuration properties expose a `PREFIX` constant where applicable.
- Any new auto-configuration class must be added to `src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`. `buession-springboot-shiro` also uses `META-INF/spring.factories` for its `EnvironmentPostProcessor` and failure analyzer.
- `buession-springboot-datasource/src/main/java/org/springframework/boot/jdbc/metadata/DruidDataSourcePoolMetadata.java` intentionally lives in Spring Boot's package. Do not "fix" its package.
- The code targets Spring Boot 3.5 / Jakarta (`jakarta.*`). The README and `site/ydoc.json` still say "Spring Boot 2"; that wording is stale.

## Conventions

- Every Java file starts with the Apache 2.0 + Buession copyright header; copy one from a neighboring file when adding a class.
- Most existing Java files use tabs for indentation and compact brace style (`if(...){`). Match the surrounding file instead of reformatting. Chinese comments and Javadoc are normal.
- The release version `5.0.2` is duplicated in every module's `<parent>` block. Use Maven release/versions tooling rather than editing a single POM by hand.

## Documentation site

- `site/` is an independent ydoc site. Content is Markdown/HTML under `site/src`; navigation is defined in `SUMMARY.md` files.
- Local preview: `cd site && npm install ydoc -g && yarn && ydoc serve`
- Production build: `cd site && npm install ydoc -g && yarn --frozen-lockfile && ydoc build`
- `.github/workflows/deployment.yaml` publishes `site/_site` from `master` through `scripts/deploy.sh`. The site build is unrelated to the Maven build.
