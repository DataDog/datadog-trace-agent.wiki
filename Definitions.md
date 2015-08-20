## Trace

A trace is a collection of [spans](Definitions#span) that represents a complete "transaction" going through a system.

As an example a web trace could be a collection a web framework span, a database query span, a cache query span, etc...

## Span

A span represents an event happening in a [service](Definitions#service) for a particular [resource](Definitions#resource)

```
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
      Meta       map[string]string `json:"meta"`        // arbitrary metrics/tags/metadata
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