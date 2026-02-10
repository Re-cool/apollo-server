---
'@apollo/server': minor
'@apollo/server-gateway-interface': minor
---

Add incremental delivery support for the gateway executor path. Previously, the gateway executor always returned results as a single `ExecutionResult`, which meant `@defer` and `@stream` directives were silently ignored when using a gateway. The gateway executor can now return incremental execution results in both the legacy (`deferSpec=20220824`) and current (`incrementalSpec=v0.2`) formats.

`GatewayExecutionResult` is now a union of `ExecutionResult`, `GatewayIncrementalExecutionResultsAlpha2`, and `GatewayIncrementalExecutionResultsAlpha9`. Gateway implementations that support incremental delivery can return these new result types, and Apollo Server will correctly stream them to clients using the appropriate multipart response format.
