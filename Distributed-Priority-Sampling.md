# Distributed priority sampler

We are rolling up a new sampling system ensuring the completeness of all sampled distributed traces.


## How does it work?

It replaces some of the old logic with a deterministic approach to decide if a trace is sampled or not. It relies on the propagation of a `priority` flag along the distributed trace. For now, it can have 4 different values:

- `USER_REJECT` (`-1`): The asked to reject the trace. The client library should send it to the Agent. The Agent will drop it.
- `AUTO_REJECT` (`0`): The sampler automatically decided to reject the trace. The client library should send it to the Agent. The Agent will drop it.
- `AUTO_KEEP`: (`1`): The sampler automatically decided to keep the trace. The Agent will keep it. Might be sampled server-side.
- `USER_KEEP`: (`2`): The user asked the keep the trace. The Agent will keep it. The server will keep it too.

As we now decide directly in the client if a trace is kept, it trades some magic (formerly happening in the Agent)  with the certainty of having full traces. As a result, with priority sampling, you might see less traces from low-volume resources. But as you can also provide hints to the sampler, you can compensate by indicating the ones that matter.

Note that rejecting or keeping the trace is a decision taken within the library, but the trace is ultimately rejected or kept in the Agent.
All traces reach the Agent, as it needs them to compute accurate statistics. Rejecting a trace using priority means that it will never be sent to our API,
and will never be stored, but it is still instrumented and included in the statistics metrics (hits, latency, errors).

## Installation

### Upgrade your Agent

It requires the latest version of the Agent, [5.19.0](https://github.com/DataDog/datadog-trace-agent/releases/tag/5.19.0) (Nov 2017) or higher.
There is not need to activate distributed priority sampling on the Agent, if it is up to date, it will by default honor the priorities sent by client libraries.

### Upgrade your clients

It requires recent version of the intrumentation.

- `dd-trace-py`: `0.10.0` or higher.
- `dd-trace-rb`: `0.10.0` or higher.
- `dd-trace-go`: soon.

## Client configuration

You need to both enable the distributed sampler and ensure that you are properly propagating the priority flag.

### Propagation compatibility

- Python: http://pypi.datadoghq.com/trace/docs/#distributed-tracing

Most HTTP integrations got updated to read or propagate the new `priority` flag.
As this is integration-specific, please refer to the library documentation.

If you were propagating the context (traceID, spanID) manually, you will need to also propagate the `priority` over the wire then to set it on the remote trace to ensure that the trace will be complete. Examples are available in the documentation.

### Manual priority

If you absolutely want to keep a given trace, you can explicit it in the code with the client.
In a similar way, you can say which ones to ignore.

This must be done early in your trace lifetime ie. before it runs its first remotely instrumented call (for the right `priority` to be propagated).

- Python: http://pypi.datadoghq.com/trace/docs/#priority-sampling

## Agent Configuration

The default sampling priority still rely on the use of a local max volume configuration. The client and Agent will communicate to ensure that the client will stay below `maxTPS` traces per second. Its default is `10`, but you can configure it in your Agent:


```
# In /etc/dd-agent/datadog.conf
[trace.sampler]
max_traces_per_second = 10
```


It allows you to regulate the volume of transactions instrumented for services creating new traces.
If the global volume it too large, the server-side sampling might still apply an extra sampling.


## Server-side sampling

As a control mechanism over the overall volume kept by Datadog, we apply a server-side sampling.
It triggers when the ingested volume is too large. This mechanism won't break distributed traces.

This mostly concerns traces with a priority of 1. But there is also a hard limit on traces with a priority 2, so be sure to only use it for the important traces.
