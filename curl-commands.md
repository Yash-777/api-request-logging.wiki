```properties
api.request.logging.log-headers=true
# Comma-separated header names to omit entirely from the request log.
# Matching is case-insensitive. These never appear in the output.
api.request.logging.skip-headers=user-agent,postman-token,cache-control,accept-encoding,connection
```

```properties
# ── ApiDemoFilter ─────────────────────────────────────────────────────────
# Set to true to activate the demo consumer filter that validates the
# mandatory 'location' header and calls sendError(401) when absent.
# Demonstrates that ApiLoggingFilter captures the request body and error
# response even when the chain is short-circuited.
internal.app.non-consumer.filter=true

# ── EnableWebMVCConfig ────────────────────────────────────────────────────
# Set to true to activate @EnableWebMvc in the demo context.
# This intentionally disables WebMvcAutoConfiguration (and therefore
# OrderedRequestContextFilter at order -105) to reproduce the exception:
#   "No thread-bound request found: Scope 'request' is not active"
#
# The fix is in ApiRequestLoggingAutoConfiguration:
#   @Bean @ConditionalOnMissingBean(RequestContextFilter.class)
#   public OrderedRequestContextFilter starterRequestContextFilter() { ... }
#
# With the fix present, requests succeed normally even with @EnableWebMvc.
# Without the fix, every request throws BeanCreationException.
#
# WARNING: enabling this together with internal.app.non-consumer.filter=true
# is the most complete reproduction of a real consumer app scenario.
internal.app.non-consumer.web.mvc=true

internal.app.non-consumer.filter=true
```
<table>
  <tr>
    <th><code>Request/Response</code></th>
    <th><code>LOG</code></th>
  </tr>
<tr>
<td>
ApiDemoFilter : <code>internal.app.non-consumer.filter=true</code>
<pre lang="curl">
curl --location 'http://localhost:8080/api/orders' \
--header 'Content-Type: application/json' \
--data '{"customerId":"C-101","itemName":"Laptop","amount":999.99}'
</pre>
<pre lang="java">
{
    "timestamp": "2026-04-11T05:09:29.946+0000",
    "status": 401,
    "error": "Unauthorized",
    "message": "Please provide the required 'location' header.",
    "path": "/api/orders"
}
</pre>
</td>
<td><pre lang="java">
=========== Request Logs [req-id: b275e1d4-98c5-4b55-b4e2-b477fc420086] ===========
── INCOMING
   requestId: b275e1d4-98c5-4b55-b4e2-b477fc420086
   threadName: http-nio-8080-exec-1
   timestamp: 11/4/2026, 10:39:29 am
   url: /api/orders ➤ ContextPath[] — ServletPath[/api/orders]
   httpMethod: POST
   headers: {"content-type":"application/json","accept":"*/*","host":"localhost:8080","content-length":"58"}
   requestBodyType: raw
   requestBody: {"customerId":"C-101","itemName":"Laptop","amount":999.99}
   responseStatus: 401
   responseError: HTTP 401 — Unauthorized
   requestProcessedTime: 0h 0m 0s 33ms
════════════════════════════════════════════════════════
</pre></td>
</tr>
<tr>
<td>
ApiDemoFilter : <code>internal.app.non-consumer.filter=true</code> <br/>
with <code>--header 'location: IN'</code>
<pre lang="curl">
curl --location 'http://localhost:8080/api/orders' \
--header 'Content-Type: application/json' \
--header 'location: IN' \
--data '{"customerId":"C-101","itemName":"Laptop","amount":999.99}'
</pre>
<pre lang="java">
{
    "orderId": "ORD-878FE907",
    "status": "CONFIRMED",
    "customerId": "C-101",
    "itemName": "Laptop",
    "amount": 999.99,
    "transactionId": "TXN-B5D7960A",
    "requestId": "b6dd286a-c49c-425c-827e-23d7f8e6c8ce"
}
</pre>
</td>
<td><pre lang="java">
=========== Request Logs [req-id: ab36f58d-90b8-4280-9279-c063cc90d421] ===========
── INCOMING
   requestId: ab36f58d-90b8-4280-9279-c063cc90d421
   threadName: http-nio-8080-exec-6
   timestamp: 11/4/2026, 10:41:36 am
   url: /api/orders ➤ ContextPath[] — ServletPath[/api/orders]
   httpMethod: POST
   headers: {"content-type":"application/json","location":"IN","accept":"*/*","host":"localhost:8080","content-length":"58"}
   controllerHandler: OrderController#createOrder
   requestBodyType: raw
   requestBody: {"customerId":"C-101","itemName":"Laptop","amount":999.99}
   responseStatus: 200
   response: {"orderId":"***MASKED***","status":"CONFIRMED","customerId":"C-101","itemName":"Laptop","amount":999.99,"transactionId":"TXN-FAFF064C","requestId":"ab36f58d-90b8-4280-9279-c063cc90d421"}
   requestProcessedTime: 0h 0m 1s 473ms

── InventoryService/reserve [10:41:36.620]
   itemName: Laptop
   reserved: true

── PaymentGateway/charge [10:41:36.633]
   request: {"orderId":"***MASKED***","amount":999.99,"currency":"INR"}
   response: {"txnId":"***MASKED***","status":"SUCCESS","orderId":"***MASKED***","amount":999.99}

── https://api.open-meteo.com/v1/forecast?latitude=17.38&longitude=78.47&current=temperature_2m [10:41:36.711]
   request: (no body)
   response: {"latitude":"***MASKED***","longitude":"***MASKED***","generationtime_ms":0.0247955322265625,"utc_offset_seconds":0,"timezone":"GMT","timezone_abbreviation":"GMT","elevation":498.0,"current_units":{"time":"iso8601","interval":"seconds","temperature_2m":"°C"},"current":{"time":"2026-04-11T05:00","interval":900,"temperature_2m":35.5}}
════════════════════════════════════════════════════════
</pre></td>
</tr>

</table>

----

