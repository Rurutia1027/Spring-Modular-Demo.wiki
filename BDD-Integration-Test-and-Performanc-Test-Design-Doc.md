# BDD Design Doc -- Spring Project (Cloud-Native) & Integration Test

## Goals 
- Validate the running containers (black-box) via API/BFF endpoints
- Keep BDD isolated from business modules (no cross-module code deps)
- Make BDD runnable locally and in CI (after image build & push)
- Make BDD runnable locally and in CI (after image build & push)
- Provide utilities for DB/Redis bootstrapping & cleanup. 

## Repo & Module Layout 

```
Spring-Project/
├─ admin/
├─ project/
├─ gateway/
├─ bdd-tests/                <-- NEW (no dependency on business modules)
│  ├─ src/test/java/
│  │   ├─ steps/             (Cucumber step defs)
│  │   ├─ support/           (RestAssured base, Test hooks)
│  │   └─ utils/             (DB/Redis helpers)
│  ├─ src/test/resources/
│  │   ├─ features/          (Gherkin)
│  │   └─ bdd-config.properties
│  └─ pom.xml
├─ docker-compose.prod.yml   (runs project+deps for prod-like tests)
├─ .github/workflows/
│  ├─ ci.yml                 (build, unit tests, image build & push)
│  └─ bdd-ci.yml             (pull images, up env, run BDD)
└─ pom.xml                   (parent)
```

## Configuration Strategy 

### Spring profiles 
- `application.yml` -> dev defaults 
- `application-prod.yml` -> contariner profiel (internal hosts: mysql, redis, consul, envoy)
- images start with `-Dspring.profilesactive=prod` (set via Jib jvmFlag or CI args)

### ShardingSpehere 
- `shardingsphere-config.yaml` (dev, external 127.0.0.1:3316)
- `shardingsphere-config-prod.yaml` (prod, internal mysql:3306)

### BDD config (outside Spring)
- bdd-config.properties (endpoint & create via end override)

```
BASE_URL=http://localhost:8101
MYSQL_HOST=127.0.0.1
MYSQL_PORT=3316
MYSQL_USER=admin
MYSQL_PASS=admin
REDIS_HOST=127.0.0.1
REDIS_PORT=6389
```


### bdd-tests/pom.xml (JUnit + Cucumber + RestAssured + MySQL + Redis)
```xml 
<project>
  <modelVersion>4.0.0</modelVersion>
  <artifactId>bdd-tests</artifactId>
  <packaging>jar</packaging>
  <name>BDD Tests</name>
  <properties>
    <java.version>17</java.version>
    <cucumber.version>7.15.0</cucumber.version>
    <restassured.version>5.4.0</restassured.version>
    <junit.version>5.10.2</junit.version>
  </properties>

  <dependencies>
    <!-- Test frameworks -->
    <dependency>
      <groupId>io.cucumber</groupId><artifactId>cucumber-java</artifactId>
      <version>${cucumber.version}</version><scope>test</scope>
    </dependency>
    <dependency>
      <groupId>io.cucumber</groupId><artifactId>cucumber-junit-platform-engine</artifactId>
      <version>${cucumber.version}</version><scope>test</scope>
    </dependency>
    <dependency>
      <groupId>org.junit.platform</groupId><artifactId>junit-platform-suite</artifactId>
      <version>1.10.2</version><scope>test</scope>
    </dependency>

    <!-- HTTP -->
    <dependency>
      <groupId>io.rest-assured</groupId><artifactId>rest-assured</artifactId>
      <version>${restassured.version}</version><scope>test</scope>
    </dependency>

    <!-- DB/Redis utils (runtime only, no business deps) -->
    <dependency>
      <groupId>mysql</groupId><artifactId>mysql-connector-java</artifactId>
      <version>8.0.33</version><scope>test</scope>
    </dependency>
    <dependency>
      <groupId>redis.clients</groupId><artifactId>jedis</artifactId>
      <version>5.1.0</version><scope>test</scope>
    </dependency>

    <!-- Assert & JSON -->
    <dependency>
      <groupId>org.assertj</groupId><artifactId>assertj-core</artifactId>
      <version>3.25.3</version><scope>test</scope>
    </dependency>
    <dependency>
      <groupId>com.fasterxml.jackson.core</groupId><artifactId>jackson-databind</artifactId>
      <version>2.17.1</version><scope>test</scope>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <!-- Surefire runs Cucumber on JUnit Platform -->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId><artifactId>maven-surefire-plugin</artifactId>
        <version>3.2.5</version>
        <configuration>
          <useModulePath>false</useModulePath>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```

## Sample Feature & Steps 
- `src/test/resources/features/health.feature`

```gherkin
Feature: Service health
  Scenario: Hello endpoint returns greeting
    When I call "GET" "/api/medium/demo/project/hello/Bob"
    Then the response status should be 200
    And the response should contain "Hello Bob"
```

- `src/test/java/support/RestClient.java`
```java
package support;

import io.restassured.RestAssured;

public class RestClient {
  public static void init() {
    String base = System.getenv().getOrDefault("BASE_URL",
      System.getProperty("BASE_URL", "http://localhost:8101"));
    RestAssured.baseURI = base;
  }
}
```

- `src/test/java/steps/CommonSteps.java`

```java
package steps;

import io.cucumber.java.Before;
import io.cucumber.java.en.*;
import io.restassured.response.Response;
import support.RestClient;

import static io.restassured.RestAssured.given;
import static org.assertj.core.api.Assertions.assertThat;

public class CommonSteps {
  private Response resp;

  @Before public void setup() { RestClient.init(); }

  @When("I call {string} {string}")
  public void i_call(String method, String path) {
    switch (method.toUpperCase()) {
      case "GET" -> resp = given().when().get(path);
      case "POST" -> resp = given().when().post(path);
      default -> throw new IllegalArgumentException("Unsupported: " + method);
    }
  }

  @Then("the response status should be {int}")
  public void status(int code) { assertThat(resp.getStatusCode()).isEqualTo(code); }

  @Then("the response should contain {string}")
  public void bodyContains(String text) { assertThat(resp.getBody().asString()).contains(text); }
}
```

**DB/Redis utils (example)**
- `src/test/java/utils/DbUtils.java`
```java
package utils;

import java.sql.Connection; import java.sql.DriverManager; import java.sql.Statement;

public class DbUtils {
  public static void exec(String sql) throws Exception {
    String host = getenv("MYSQL_HOST","127.0.0.1");
    String port = getenv("MYSQL_PORT","3316");
    String user = getenv("MYSQL_USER","admin");
    String pass = getenv("MYSQL_PASS","admin");
    try (Connection c = DriverManager.getConnection(
      "jdbc:mysql://" + host + ":" + port + "/demo?useUnicode=true&characterEncoding=UTF-8&serverTimezone=UTC",
      user, pass);
         Statement st = c.createStatement()) {
      st.execute(sql);
    }
  }
  private static String getenv(String k, String def){ var v=System.getenv(k); return v!=null?v:def; }
}
```

- `src/test/java/utils/RedisUtils.java`

```java
package utils;

import redis.clients.jedis.Jedis;

public class RedisUtils {
  public static void flushAll() {
    String host = getenv("REDIS_HOST","127.0.0.1");
    int port = Integer.parseInt(getenv("REDIS_PORT","6389"));
    try (Jedis j = new Jedis(host, port)) { j.flushAll(); }
  }
  private static String getenv(String k, String def){ var v=System.getenv(k); return v!=null?v:def; }
}
```


### docker-compose for BDD (reuse prod mapping)

```yaml 
version: "3.9"
services:
  consul:
    image: hashicorp/consul:latest
    container_name: demo-consul
    command: "agent -dev -client=0.0.0.0"
    ports: ["8510:8500","8610:8600/udp"]
    healthcheck: { test: ["CMD","curl","-f","http://localhost:8500/v1/status/leader"], interval: 10s, timeout: 5s, retries: 5 }

  envoy:
    image: envoyproxy/envoy:v1.26.0
    container_name: demo-envoy
    ports: ["11000:10000"]
    volumes: ["./gateway/envoy.yml:/etc/envoy/envoy.yaml:ro"]
    depends_on: [consul]

  mysql:
    image: mysql:8.0
    container_name: demo-db
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: demo
      MYSQL_USER: admin
      MYSQL_PASSWORD: admin
    ports: ["3316:3306"]
    healthcheck: { test: ["CMD","mysqladmin","ping","-h","localhost","-u","admin","-padmin"], interval: 10s, timeout: 5s, retries: 8 }

  redis:
    image: redis:7.0
    container_name: demo-redis-cache
    ports: ["6389:6379"]
    healthcheck: { test: ["CMD","redis-cli","ping"], interval: 10s, timeout: 5s, retries: 5 }

  spring-project:
    image: nanachi1027/project:${APP_IMAGE_TAG}
    container_name: spring-project
    environment:
      JAVA_TOOL_OPTIONS: "-Dspring.profiles.active=prod"
    ports: ["8101:8101"]
    depends_on:
      mysql: { condition: service_healthy }
      redis: { condition: service_healthy }
      consul: { condition: service_healthy }
    healthcheck:
      test: ["CMD","curl","-f","http://localhost:8101/actuator/health"]
      interval: 10s
      timeout: 5s
      retries: 10
```


## CI: ci.yml (build & push)
- Builds modules, runs unit tests, builds images with Jib
- Sets image tag to a timestamp (for commit SHA)
- Publishes build-info.json artifact with the tag, for BDD workflow

```json 
{ "image": "nanachi1027/project", "tag": "20-08-2025-08-45-55" }
```

## CI: bdd-ci.yml (runs after ci.yml)
- Trigger: after ci.yml completes successfully
- Steps:
> Download build-info.json artifact (image & tag)
> `docker login`
> `docker pull project image by tag`
> `docker compose -f docker-compose-prod.yml up -d with APP_IMAGE_TAG`
> Wait for health check 
> run `mvn-pl bdd-tests -am verify` with envs for base URL/DB/Redis
> Upload Cucumber reports

**Sample bdd-ci.yml**
```yaml 
name: BDD Pipeline

on:
  workflow_run:
    workflows: ["CI Pipeline"]     # <-- must match ci.yml's workflow name
    types: [completed]
    branches: [main]

jobs:
  bdd:
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Download build-info
        uses: actions/download-artifact@v4
        with:
          name: build-info
          path: ./ci-artifacts

      - name: Read image tag
        id: read-tag
        run: |
          TAG=$(jq -r '.tag' ./ci-artifacts/build-info.json)
          IMAGE=$(jq -r '.image' ./ci-artifacts/build-info.json)
          echo "IMAGE=${IMAGE}" >> $GITHUB_ENV
          echo "APP_IMAGE_TAG=${TAG}" >> $GITHUB_ENV
          echo "Using ${IMAGE}:${TAG}"

      - name: Docker login (optional, public ok)
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Pull latest project image
        run: docker pull $IMAGE:${APP_IMAGE_TAG}

      - name: Start stack for BDD
        run: |
          APP_IMAGE_TAG=${APP_IMAGE_TAG} docker compose -f docker-compose.prod.yml up -d
          echo "Waiting for spring-project..."
          for i in {1..30}; do
            if curl -fsS http://localhost:8101/actuator/health >/dev/null; then echo "UP"; break; fi
            sleep 4
          done

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - name: Run BDD tests
        run: mvn -pl bdd-tests -am -B verify
        env:
          BASE_URL: http://localhost:8101
          MYSQL_HOST: 127.0.0.1
          MYSQL_PORT: "3316"
          MYSQL_USER: admin
          MYSQL_PASS: admin
          REDIS_HOST: 127.0.0.1
          REDIS_PORT: "6389"

      - name: Upload Cucumber HTML & JUnit reports
        uses: actions/upload-artifact@v4
        with:
          name: bdd-report
          path: |
            bdd-tests/target/cucumber-reports/**
            bdd-tests/target/surefire-reports/**

      - name: Teardown
        if: always()
        run: docker compose -f docker-compose.prod.yml down -v
```


## Test Data & Idempotency 
- Before each Scenario (Cucumber `@Before`)
> Clean Redis keys used by tests (RedisUtils.flushAll() or by namespace)
> Reset DB tables for tested entities (DbUtils.exec("TRUNCATE ..."), or seed fixtures. 
- Keep fixtures minimal; prefer creating data via API when possible.


## Versioning & Decoupling 
- BDD consumes images; it doesn't import code from business modules. 
- The **image tag** (timestamp or commit SHA) is the single source of truth propagated from `ci.yml` into `bdd-ci.yml` via the artifact. 
- This allows you to split repos in the future without changing the BDD flow. 

## Local Dev Quickstart 

```bash 
# 1) Build & push image (or build locally)
mvn -pl project -am -Pbuild-docker-image -Dapp.image.tag=dev-$(date +%s)

# 2) Run compose with your tag
APP_IMAGE_TAG=dev-123 docker compose -f docker-compose.prod.yml up -d

# 3) Run BDD locally
cd bdd-tests
BASE_URL=http://localhost:8101 mvn -B verify
```


## Done/Next
- Add `bdd-tests` module & bolilerplate above
- Make `ci.yml` publish `build-info.json` (image & tag)
- Enable `bdd-ci.yml` to consume the tag and run tests
- Grow features incrementally 
