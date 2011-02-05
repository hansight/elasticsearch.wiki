The index gateway is automatically derived from the [[Gateway]] is configured with to provide long term persistency on the index level (which the node does that on the cluster state level).

When creating an index, it will use the configured [[Gateway]] of the cluster, but, gateway support can be disabled by setting `index.gateway.type` to `none`.

## Shared Index Gateway

When using shared index gateway, the following settings are relevant:

* `index.gateway.snapshot_interval`: Time setting allowing to configure the interval at which snapshotting of the index shard to the gateway will take place. Note, only primary shards start this scheduled snapshotting process. It defaults to `10s`, and can be disabled by setting it to `-1`.
* `snapshot_on_close`: When a primary shard is shut down explicitly (not relocated), the `index.gateway.snapshot_on_close` flag can control if while shutting down, a gateway snapshot should be performed. It defaults to `true`.
