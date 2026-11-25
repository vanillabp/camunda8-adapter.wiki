To test a Spring Boot application on this adapter with Camunda Process Test, add the artifact
`io.vanillabp:camunda8-adapter-spring-boot-process-test` as a test dependency next to Camunda's own
one, and keep writing your tests the way Camunda's guide shows: `@SpringBootTest` plus
`@CamundaSpringProcessTest`. You do not configure a cluster address. Before each test method the
adapter connects to the cluster of Camunda Process Test, deploys your workflow modules there and
opens its workers. After the method it closes them again. A test class written for VanillaBP 1
keeps its code. Its test configuration needs two keys, see [A test class](#a-test-class).

1. [Dependencies per release line](#dependencies-per-release-line)<br>
   Camunda's artifact differs on 8.8, and the version follows your line.
1. [A test class](#a-test-class)<br>
   What the class and the test configuration look like.
1. [What happens around each test method](#what-happens-around-each-test-method)<br>
   Why the adapter deploys again for every method, and what the start says about it.
1. [Making the tests faster](#making-the-tests-faster)<br>
   One key which saves about ten seconds per test method.
1. [Limits](#limits)<br>
   The clock, workflows and jobs left over from a method, several adapter ids, extensions and
   Quarkus.
1. [A test without Camunda Process Test](#a-test-without-camunda-process-test)<br>
   A cluster from Testcontainers, started before the application context.

## Dependencies per release line

Take the Spring integration of Camunda Process Test which Camunda's guide names for your line, in
the version of the Camunda client your adapter line is built against. The adapter's version ends
with the line, see [Which release line to use](Home#which-release-line-to-use).

| Line | Camunda's artifact                                  | Camunda's guide                                                                            |
|------|-----------------------------------------------------|--------------------------------------------------------------------------------------------|
| 8.10 | `io.camunda:camunda-process-test-spring`            | [Getting started](https://docs.camunda.io/docs/apis-tools/testing/getting-started/)      |
| 8.9  | `io.camunda:camunda-process-test-spring`            | [Getting started](https://docs.camunda.io/docs/8.9/apis-tools/testing/getting-started/)  |
| 8.8  | `io.camunda:camunda-process-test-spring-boot-4`     | [Getting started](https://docs.camunda.io/docs/8.8/apis-tools/testing/getting-started/)  |

On 8.8 the artifact `camunda-process-test-spring` is built for Spring Boot 3. VanillaBP 2.0 runs
on Spring Boot 4, so take the one with `-boot-4` there.

For the line 8.10:

```xml
<dependency>
  <groupId>io.camunda</groupId>
  <artifactId>camunda-process-test-spring</artifactId>
  <version>8.10.10</version>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>io.vanillabp</groupId>
  <artifactId>camunda8-adapter-spring-boot-process-test</artifactId>
  <version>2.0.0-8.10</version>
  <scope>test</scope>
</dependency>
```

The artifact of VanillaBP does not bring Camunda Process Test with it. You choose its version, and
Camunda's Spring starter, which comes with it, stays in your tests and out of your application.

## A test class

The test class is Camunda's. Nothing in it is about VanillaBP:

```java
@SpringBootTest
@CamundaSpringProcessTest
class OrderWorkflowTest {

  @Autowired
  private ProcessService<Order> processService;

  @Autowired
  private OrderRepository orders;

  @Autowired
  private TransactionTemplate transaction;

  @Test
  void theWorkflowEnds() {
    final var id = UUID.randomUUID().toString();
    transaction.executeWithoutResult(status -> processService.startWorkflow(new Order(id)));

    await().atMost(Duration.ofSeconds(30)).untilAsserted(() ->
        assertThat(orders.findById(id)).get()
            .extracting(Order::getStatus)
            .isEqualTo("PROCESSED"));
    CamundaAssert.assertThatProcessInstance(ProcessInstanceSelectors.byProcessId("DemoProcess")).isCompleted();
  }

}
```

The test configuration needs two keys which a cluster of your own may not need. The cluster of
Camunda Process Test has no multi-tenancy, and the adapter deploys each workflow module into a
tenant of its own unless you say otherwise. So set `name-clash-avoidance` to `none` or `use-prefix`.
`none` is what `use-tenants: false` was in VanillaBP 1, and it needs
`accept-unscoped-identifiers: true` beside it. The snippet adds to the configuration of your
application. On 8.10 that configuration already sets `job-lease`, because the application does
not start without it:

```yaml
vanillabp:
  adapters:
    camunda8:
      type: camunda8
      name-clash-avoidance: none
      accept-unscoped-identifiers: true
      job-lease: do-not-use   # 8.10 only, if your application does not set it yet
```

Without `name-clash-avoidance`, the adapter refuses the deployment before each test method, so
every test method fails. The message names the key.

Without the artifact of VanillaBP, a test class with `@CamundaSpringProcessTest` ends at its start.
The message names the artifact. Otherwise the adapter would wait for a cluster which Camunda
Process Test starts only after the application context.

A test class of the same application without `@CamundaSpringProcessTest` is not affected. There the
adapter connects to the cluster it is configured for, as it always does.

## What happens around each test method

Camunda Process Test starts its cluster only after the application context has started. Before
each test method it hands out a client of its own. After the method it deletes everything in its
cluster, the deployments included. The adapter follows that:

1. While the application starts, the adapter builds no client and waits for no cluster. It reads
   and checks your models as always, and the start goes on without a cluster.
1. Before each test method it builds its own client against the address of Camunda Process Test,
   with the credentials Camunda Process Test uses. It waits for the cluster up to one minute, or up
   to `startup-wait` if you set it. Then it deploys every workflow module and opens the workers.
   All of that happens before your test method starts. If the deployment fails, that test method
   fails, and the next one starts over with a cluster of its own.
1. After the test method it closes the workers the way a shutdown does, so a handler which is
   still running may finish. Then it closes its client, and Camunda Process Test deletes the data.

The adapter's workers keep your configuration: the execution slots, `max-jobs-active`, the job
timeout and the request timeout. So a test runs the workers the way your application runs them.
Environment variables of the Camunda client, such as `CAMUNDA_REST_ADDRESS` or
`CAMUNDA_CLIENT_*`, do not reach the adapter in such a test, so none of them can move it to
another cluster.

The start says it once per adapter id:

```text
Camunda 8 adapter 'camunda8' connects to the cluster of the test runtime (Camunda Process Test). It
deploys the workflow modules and opens their workers before each test method, and it closes the
workers after it, because the test runtime deletes everything in its cluster then.
```

If your test configuration sets keys which say how the adapter reaches a cluster, for example
`rest-address`, `mode` or `auth`, the same line names them, because they are not used in such a
test. The credentials come from Camunda Process Test, which reads `camunda.client.auth.*`.

## Making the tests faster

After each test method the adapter waits until its workers have ended their open request at the
cluster. A worker which is closed while its request is still waiting there could otherwise take
the first job of the next test method, and that job would wait for its job timeout. The request
waits up to `request-timeout`, which is ten seconds unless you set it.

So set a short request timeout in your test configuration:

```yaml
vanillabp:
  adapters:
    camunda8:
      request-timeout: PT1S
```

Measured on 2026-11-24 with three test methods against `camunda/camunda:8.10.10`: 48 seconds with
the default, 17 seconds with `PT1S`. One second is the shortest value the adapter takes without a
warning.

## Limits

Start workflows from inside a test method, because outside of one there is no cluster. A start
which the outbox has not sent when the method ends goes out later, into the cluster of the next
test method. So let each test wait for what it started, as the example above does.

The clock of the cluster is not the clock of your application. Camunda Process Test can move the
clock of its cluster forward, and timers and job timeouts follow it. The adapter's own waits, such
as `workflow-visibility-timeout` and the retries of the outbox, follow the clock of your
application. If a test moves the cluster clock past the job timeout while a handler runs, the
cluster hands the job out again, and a second handler may start before the first one has finished.
Move the clock while no handler runs.

A job which a handler leaves to its lock, for example because the method ended while the handler
still ran, can come back in a later test method. That happens where the cluster keeps its data
between methods: with `camunda.process-test.data-deletion-mode: none` on 8.10, or with a remote
runtime. VanillaBP then does not recognise it as a delivery it already processed, and the handler
runs a second time. So let each test wait until its handlers are done.

Every Camunda 8 adapter id connects to the one cluster of Camunda Process Test. A test of a
migration between two Camunda 8 clusters needs clusters of its own, see
[A test without Camunda Process Test](#a-test-without-camunda-process-test). This includes an
adapter id which your application starts degraded, because its connection keys are missing and
its `deployment-failure` is `warn`. In such a test the connection comes from Camunda Process Test,
so nothing is missing, and the adapter id deploys and runs its workers like every other one.

An extension which opens workers of its own does not follow Camunda Process Test yet. Only the
adapter's own workers do.

Camunda Process Test has no integration for Quarkus, so this works on Spring Boot only. Test a
Quarkus application against a cluster of its own.

## A test without Camunda Process Test

Without Camunda Process Test, start a cluster before the application context and hand its
addresses to the adapter. You need no artifact of VanillaBP for testing then. This is how the
integration tests of the adapter itself run.

```java
@SpringBootTest
class OrderWorkflowTest {

  static final GenericContainer<?> CLUSTER = new GenericContainer<>("camunda/camunda:8.10.10")
      .withExposedPorts(8080, 26500, 9600)
      .withEnv("SPRING_PROFILES_ACTIVE", "broker,consolidated-auth,security")
      .withEnv("CAMUNDA_SECURITY_AUTHENTICATION_UNPROTECTEDAPI", "true")
      .withEnv("CAMUNDA_SECURITY_AUTHORIZATIONS_ENABLED", "false")
      .withEnv("CAMUNDA_DATA_SECONDARYSTORAGE_TYPE", "rdbms")
      .withEnv("CAMUNDA_DATA_SECONDARYSTORAGE_RDBMS_URL", "jdbc:h2:mem:cluster;DB_CLOSE_DELAY=-1;MODE=PostgreSQL")
      .withEnv("CAMUNDA_DATA_SECONDARYSTORAGE_RDBMS_USERNAME", "sa")
      .withEnv("CAMUNDA_DATA_SECONDARYSTORAGE_RDBMS_PASSWORD", "")
      .withEnv("ZEEBE_BROKER_EXPORTERS_RDBMS_CLASSNAME", "io.camunda.exporter.rdbms.RdbmsExporter")
      .withEnv("ZEEBE_BROKER_EXPORTERS_RDBMS_ARGS_FLUSH_INTERVAL", "PT0S")
      .waitingFor(Wait.forHttp("/actuator/health/status").forPort(9600)
          .withStartupTimeout(Duration.ofMinutes(3)));

  static {
    CLUSTER.start();
  }

  @DynamicPropertySource
  static void cluster(final DynamicPropertyRegistry registry) {
    registry.add("vanillabp.adapters.camunda8.rest-address",
        () -> "http://" + CLUSTER.getHost() + ":" + CLUSTER.getMappedPort(8080));
    registry.add("vanillabp.adapters.camunda8.grpc-address",
        () -> "http://" + CLUSTER.getHost() + ":" + CLUSTER.getMappedPort(26500));
  }

}
```

Take the image of your line. The cluster keeps its secondary storage in an H2 database inside its
own container, so the adapter can search it. The cluster keeps its data between test methods, and
the adapter deploys once, when the context starts. Without Camunda Process Test you have no
`CamundaAssert`, so check the end of a workflow through your aggregate or through
`ProcessService`.
