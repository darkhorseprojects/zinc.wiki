# Packets and Threads

Packets are immutable byte blobs. Threads are stored conversations made from ordered packet ranges.

```sql
create table packets (
  id text primary key,
  parent text,
  at integer not null,
  bytes blob not null
);

create table threads (
  id text primary key,
  title text,
  body text not null,
  updated integer not null
);
```

A thread body is JSON:

```json
{"ranges":[{"packet":"pkt_...","author":"user"}]}
```

Ranges may slice packet byte ranges with `from` and `to`. Packet bytes remain unchanged.

If a packet exceeds `packet-overflow-bytes`, Zinc writes the exact bytes to an OS temp file. The `packets.bytes` value becomes an overflow marker containing the pointer, original byte size, and tail bytes. Store reads and `zn packet read` resolve the marker and return exact original bytes.

Zinc builds context from a Thread before calling Circuitry. Context is a raw tail (most recent `raw-context-bytes` of packet text), sequential head packet refs, and Fibonacci-spaced middle packet refs. `raw-context-bytes` is the byte budget for both the raw tail and the head refs.
