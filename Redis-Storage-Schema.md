* * *

# Work in Progress

> This document is incomplete.

* * *

Each _river_ will be stored in the same fashion. The following describes this, given the following variable values:

- `<river-name>`: The name of the _river_, identified by the name of its directory in `/river`.
- `<id>`: The unique identifier for a temporal data stream.

### Data Element Properties

Each data element might have static properties that do not change temporally. These are stored in the `<river-name>:<id>:props` key, and the value is a one-level JSON object.

### Data Element Stream

Temporal data for a data stream are stored as a sorted set in Redis, keyed by `<id>` and using timestamp as the "score".

`<river>:<id>`
