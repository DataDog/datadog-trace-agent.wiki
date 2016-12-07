
# Components

## Agent

The agent runs locally on customers machines, it is written in Go and hosted in this repository. It collects spans locally and flushes pre-digested spans and aggregate statistics to the mothership.

### Receiver

It receives spans from local clients (usually in batches). Right now it uses HTTP but we could use other protocols

### Concentrator

The concentrator separates the dirt from the gold, it gets a stream of all spans and compute statistics about them, it also keeps track of span IDs for sampling purposes.

### Sampler
The sampler selects a statistically significant group of spans from those that it holds in memory. 

### Writer

Buffers spans and statistics and flushes them to the API, applies sampling.
