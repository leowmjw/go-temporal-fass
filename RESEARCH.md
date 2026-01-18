# RESEARCH

## Mussel v2

Mussel v2 is a persistent, high availability and low latency key-value storage engine for accessing derived data from offline and streaming events.


### Reference

New: https://medium.com/airbnb-engineering/building-a-next-generation-key-value-store-at-airbnb-0de8465ba354

Original: https://medium.com/airbnb-engineering/mussel-airbnbs-key-value-store-for-derived-data-406b9fa1b296

### Objective

By pairing a NewSQL backend with a Kubernetes-native control plane, Mussel v2 delivers the elasticity of object storage, the responsiveness of a low-latency cache, and the operability of modern service meshes — rolled into one platform. 

Engineers no longer need to stitch together a cache, a queue, and a datastore to hit their SLAs; Mussel provides those guarantees out of the box, letting teams focus on product innovation instead of data plumbing.


Meets four key requirements:

- Scale to petabytes of data
- Efficient bulk load (batch generation and uploading)
- Low latency reads (<50ms p99)
- Multi-tenant storage service that can be used by multiple customers

## Resources

- https://www.infoq.com/news/2025/10/airbnb-nextgen-kv-storage-mussel/
- https://medium.com/airbnb-engineering/from-static-rate-limiting-to-adaptive-traffic-management-in-airbnbs-key-value-store-29362764e5c2

### Tansu

- https://github.com/tansu-io/tansu

#### Architecture

- Replaces FE Dispatcher + Kafka + Relpayer + BE Dispatcher
- Buffers loccslly in while it gets persistent in Tigris Object Store in Parquet with a rnage of time be the namesapce / segment / sharding.  Default 1 hour, but has 30 nin, 15 mins + 5 mins
- Optional: Use TigrisFS instead ..
- Single binary per tenant? Horizontal scale for more partition write?
- Blue greem for data swap over during shardin g..
- Offers DuckDB as further transformation engine?
- HOWTO increase shard + rebalance?

