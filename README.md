# Alaric Chen

I write integration tests for workflow systems and study how coding agents use failing tests to repair Java programs.

<a href="https://github.com/temporalio/sdk-go/pull/2921">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/AlaricZz/AlaricZz/main/assets/nexus-mobile.png">
    <img src="https://raw.githubusercontent.com/AlaricZz/AlaricZz/main/assets/nexus.png" alt="Temporal Go SDK, merged PR 2921. Three concurrent callers each request +5 with the same update ID. The counter goes from 10 to 15 once, and all three callers receive 15.">
  </picture>
</a>

In the **Temporal Go SDK**, I traced a timeout to a test server that could drop a duplicate caller’s completion callback. Updating the test server let us re-enable the Nexus integration test. [Merged PR #2921](https://github.com/temporalio/sdk-go/pull/2921) · [Read the test](https://github.com/temporalio/sdk-go/blob/2bacf8ddf23916149156fe7d37f0862e9faa0a2d/test/nexus_update_op_test.go#L199-L232)

## More upstream work

- **agentgateway** · I proposed notifying subscribed MCP clients when a route’s tool permissions change, so they can refresh their tool list on the same connection. [PR #4597](https://github.com/agentgateway/agentgateway/pull/4597)
- **Apache Airflow** · I proposed building the Python client from the checkout for the XCom end-to-end test, so a change to the API and its generated client are tested together. [PR #77581](https://github.com/apache/airflow/pull/77581)

## Selected projects

- **ChatRepair reproduction** · A Python implementation of ChatRepair for Defects4J. The repository includes the generated Java patches and experiment results. [Repository](https://github.com/AlaricZz/an-implementation-of-chatrepair) · [Browse patches](https://github.com/AlaricZz/an-implementation-of-chatrepair/tree/master/patches)
- **Vortex** · A team-built Java order-matching engine. It matches orders by price and time, rejects self-trades, and streams order-book updates to a dashboard. [Repository](https://github.com/AlaricZz/Vortex) · [API examples](https://github.com/AlaricZz/Vortex/blob/dev/docs/api_spec.md)
