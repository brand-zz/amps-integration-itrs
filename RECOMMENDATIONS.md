# Recommendations for AMPS ITRS Geneos Integration

After reviewing the current implementation of the AMPS ITRS Geneos integration
(specifically the `AMPS_ITRS_Netprobe.xml` configuration and accompanying
documentation), here are several recommendations to enhance performance,
maintainability, scalability, and security.

## 1. Performance and Scalability Improvements

**Current State**: The `AmpsWebPage` sampler uses the `web-mon` plugin to fetch
the entire state of the AMPS server by requesting the root `/amps.xml`
endpoint.

**Recommendation**:

* **Targeted Endpoints**: As an AMPS deployment scales (thousands of clients,
  numerous SOW topics, replication links), the payload returned by `/amps.xml`
  can grow significantly. This causes high CPU/Memory overhead on both the AMPS
  Server (generating the response) and the Geneos Netprobe (extracting and
  parsing large XML trees). Instead of pulling the entire tree, use targeted
  endpoints. For example:
  * `/amps/instance/clients.xml` for client stats.
  * `/amps/instance/replication.xml` for replication stats.

* **Transition to JSON**: AMPS natively supports JSON endpoints (e.g.,
  `/amps.json` or `/amps/instance/clients.json`). JSON is generally more
  compact and faster to parse. Using the Geneos REST/JSON extractor instead of
  the XML extractor can significantly reduce Netprobe resource consumption.

## 2. Parameterization of Rule Thresholds

**Current State**: Alert rules within the configuration have hardcoded integer
thresholds. For example, `queue_max_latency` alerts critical at `> 10` and
warning at `> 5`.

**Recommendation**:

* **Use Gateway Variables**: Hardcoded thresholds require administrators to
  modify the core XML file to tune alerts for different environments (e.g., UAT
  vs. Production). Replace these hardcoded values with Geneos variables (e.g.,
  `var-amps-crit-queue-latency`). This allows users to override thresholds at
  the Managed Entity or Managed Entity Group level without changing the base
  template.

## 3. Security Enhancements

**Current State**: The `AmpsWebPage` sampler strictly defines the protocol as
`<http/>` and does not include any authentication configuration.

**Recommendation**:

* **HTTPS Support**: Parameterize the protocol to allow both HTTP and HTTPS,
  enabling monitoring of AMPS admin endpoints that are secured via TLS.

* **Authentication Support**: If the AMPS Administrative interface requires
  authentication (e.g., Basic Auth), the Netprobe `web-mon` configuration must
  be updated to securely pass credentials.

## 4. Expanding Monitored Metrics & Rules

**Current State**: The configuration extracts several dataviews but only
provides 5 out-of-the-box rules (`last_active`, `queue_max_latency`,
`seconds_behind`, `file_system_free_percent`, `view_queue_depth`).

**Recommendation**: Add rules for additional critical AMPS metrics highlighted
in the documentation and general AMPS best practices:

* **Slow Consumers / Client Queues**: Monitor `queue_depth_out` and
  `queued_bytes_out` on a per-client basis. High outbound queues indicate slow
  consumers, which can eventually impact AMPS server performance.

* **Security & Authorization**: Alert on `denied_reads` and `denied_writes`.
  Any value greater than `0` (or an increasing rate) indicates clients
  attempting unauthorized actions.

* **Replication Link State**: The current configuration monitors
  `seconds_behind`, but it is also vital to monitor the connection status of
  replication destinations to alert immediately if a link disconnects.

* **State of the World (SOW) Memory Usage**: Add rules to monitor SOW topic
  memory usage (`bytes` or `record_count`) to ensure they do not exceed server
  capacity.

## 5. Polling Interval Considerations

**Current State**: The `sampleInterval` for the dataviews is hardcoded to `24`
seconds.

**Recommendation**: Extract the `sampleInterval` into a variable. A 24-second
interval might be too aggressive for heavily loaded AMPS instances (especially
when polling the root `/amps.xml`), or too slow for ultra-low latency
requirements. Making this a variable allows deployment-specific tuning.
