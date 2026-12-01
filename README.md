# Alaric Chen

I’m building **[Bedwyn](https://github.com/AlaricZz/bedwyn)**, a Go gateway that turns read-only HTTP operations into MCP tools. Teams choose which services can discover and call each tool. I also study automated program repair.

<a href="https://github.com/AlaricZz/bedwyn#quickstart">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/AlaricZz/AlaricZz/main/assets/bedwyn-mobile.png">
    <img src="https://raw.githubusercontent.com/AlaricZz/AlaricZz/main/assets/bedwyn.png" alt="Bedwyn is a Go MCP gateway. Its ticket demo publishes the read-only OpenAPI operation GET /tickets/{id} as the MCP tool get_ticket.">
  </picture>
</a>

In the ticket demo, the `reader` service can call `get_ticket` to fetch `OPS-42`. Move that grant to `observer` and both clients see their new permissions on the next request, over the same connections.

**[Run the demo](https://github.com/AlaricZz/bedwyn#quickstart)** · [Connect your own API](https://github.com/AlaricZz/bedwyn/blob/main/docs/openapi.md) · [中文文档](https://github.com/AlaricZz/bedwyn/blob/main/README_zh.md) · [CI](https://github.com/AlaricZz/bedwyn/actions/workflows/ci.yml)

## Program repair

I implemented ChatRepair in Python to study how language models revise a Java patch after a test fails. The Defects4J experiments include prompts, candidate patches, and results you can inspect. [Implementation](https://github.com/AlaricZz/an-implementation-of-chatrepair) · [Java patches](https://github.com/AlaricZz/an-implementation-of-chatrepair/tree/master/patches) · [Experiment results](https://github.com/AlaricZz/an-implementation-of-chatrepair/tree/master/Results)
