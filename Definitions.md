# Traces
## Trace

A trace is a collection of [spans](Definitions#span) that represents a complete "transaction" going through a system.

As an example a web trace could be a collection a web framework span, a database query span, a cache query span, etc...

## Span

A span represents an event happening in a [service](Definitions#service) for a particular [resource](Definitions#resource)

```go
  type Span struct {
      // Mandatory
      TraceID  uint64 `json:"trace_id"` // ID that all spans in the same trace share
      SpanID   uint64 `json:"span_id"`  // unique ID given to any span
      Service  string `json:"service"`  // the name of the high-level application generating this span
      Resource string `json:"resource"` // the natural key of what we measure
      Error    uint32 `json:"error"`    // error status of the span, 0 == OK
      Start    uint64 `json:"start"`    // nanosecond epoch of span start
      Duration uint64 `json:"duration"` // in nanoseconds
  
      // Optional
      Type       string            `json:"type"`        // protocol associated with the span
      ParentID   uint64            `json:"parent_id"`   // span ID of the span in which this one was created
      Meta       map[string]string `json:"meta"`        // arbitrary tags/metadata
      Metrics    map[string]int64  `json:"metrics"`     // arbitrary metrics
  }
```

## Service

A service represents a high-level "application" that we track.

_Examples: dogweb, sqlalchemy_

## Resource

A resource is the natural key of the thing we measure for a given service.

_Examples: event.stream or series.batch_query for dogweb_

## Timestamp

We represent timestamps as epochs (time since 00:00:00 Coordinated Universal Time (UTC), Thursday, 1 January 1970) in **nanoseconds** as unsigned integers.

Some services we monitor, require at least a microsecond resolution (don't have the need for nanoseconds yet) but Go's returning nanoseconds by default. Also, integers are less awkward to do operations with than floats.

# Statistics

From traces, we compute a variety of different statistics that can be local to an agent or aggregated.

## Tag

Pretty straightforward:

```go
type Tag struct {
    Name  string `json:"name"`
    Value string `json:"value"`
}
```

## Tag set

A tag set is a combination of given tags, it is equivalent to contexts that we use for metrics. Although we choose a different terminology here to avoid confusion, and tag sets do not have a notion of activeness over time.

A tag can be:

* one of the fixed ones we defined in the span structure: service, resource and host
* one of the arbitrary metadata key included in the span (it needs to be turned on manually)

When we track statistics by tag sets, we basically track every tag combination we're interested in to create dimensions, for instance:
* `(service)`
* `(service, environment)`
* `(service, host)`
* `(service, resource, environment)`
* `(service, resource)`
* ...

```go
type TagSet []Tag
```

## Counts

A count keeps track of the total for a metric during a given time in a certain dimension. By default we keep count of "hits", "errors" and "durations".

Other can be added (from the `Metrics` map in a span), but they have to be enabled manually.

_Example: hits between X and X+5s for service:dogweb and resource:dash.list_

```go
type Count struct {
    Name   string `json:"name"`   // represents the entity we count, e.g. "hits", "errors", "time"
    TagSet TagSet `json:"tagset"` // set of tags for which we account this Distribution
    Value  int64  `json:"value"`  // accumulated values
}
```

## Distributions

A distribution works the same way Counts do, but instead of accumulating values it keeps a sense of the repartition of the values. It uses the Greenwald-Khanna online summary algorithm.

A distribution can answer to an arbitrary quantile query within a given epsilon. For each "range" of values in our pseudo-histogram we keep a trace ID (a sample) so that we can give the user an example of a trace for a given quantile query.

```go
type Distribution struct {
    Name    string  `json:"name"`    // represents the entity we count, e.g. "hits", "errors", "time"
    TagSet  TagSet  `json:"tagset"`  // set of tags for which we account this Distribution
    Summary Summary `json:"summary"` // actual representation of data
}
```

# Components

## Agent

The agent runs locally on customers machines, it is written in Go and hosted in this repository. It collects spans locally and flushes pre-digested spans and aggregate statistics to the mothership.

### Receiver

It receives spans from local clients (usually in batches). Right now it uses HTTP but we could use other protocols

### Concentrator

The concentrator separates the dirt from the gold, it gets a stream of all spans and compute statistics about them, it also keeps track of span IDs for sampling purposes.

### Writer

Buffers spans and statistics and flushes them to the API, applies sampling.

## API

Simple dispatcher, receiving agent requests, normalizing and producing a Kafka message for downstream processing.

## Writer

Reads from Kafka and writes normalized spans to Elasticsearch

## Smelter

Reads from Kafka and produces aggregate statistics (counts and distributions) and ranks for given scopes. Serves queries via a redis-like protocol.