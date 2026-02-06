# tlog

A tiny, header-only tracing helper for [fmtlog](https://github.com/MengRao/fmtlog).

Goals:
- Keep fmtlog callsite semantics and performance
- Provide TLS trace/span context
- Propagate that context through message headers (SPSC-friendly)
- Emit a fixed-size snapshot per log call (no formatting until fmtlog)

## Layout
- `tlog` - single header (no extension), qlibs-style

## Semantics
- `carrier` contains the *current* span + its parent + trace + correlation key
- `adopt()` restores that current span and its parent in the receiver
- `TSPAN()` creates a child span (parent = previously current span)

## Quick Start
```cpp
#include "tlog"

struct Msg { tlog::carrier ctx; /* payload */ };

void init() {
  tlog::init_thread(0);
}

void on_new_work(uint64_t order_id) {
  TINGRESS("order_id", order_id);
  TSPAN();
  TLOGI("event=ingress");

  Msg m;
  TSEND(m);
  // queue push...
}

void on_msg(const Msg& m) {
  TADOPT(m.ctx);
  TSPAN();
  TLOGI("event=stage.price");
}
```

## RFQ Example (with output)
```cpp
struct Msg { tlog::carrier ctx; /* payload */ };

void on_rfq_ingress(uint64_t rfq_id) {
  TINGRESS("rfq_id", rfq_id);
  TSPAN();
  TLOGI("event=rfq.ingress");

  Msg m;
  TSEND(m);
  // enqueue to pricing stage
}

void on_pricing_stage(const Msg& m) {
  TADOPT(m.ctx);
  TSPAN();
  TLOGI("event=rfq.price.lookup");

  Msg out;
  TSEND(out);
  // enqueue to response stage
}

void on_response_stage(const Msg& m) {
  TADOPT(m.ctx);
  TSPAN();
  TLOGI("event=rfq.response.send");
}
```

Example output (prefix is injected by `tlog`, rest is your message):
```
[tid=0 trace=00112233445566778899aabbccddeeff span=0001000000000001 parent=0000000000000000 k8f76f6e1=00000000000004d2 f=00] event=rfq.ingress
[tid=0 trace=00112233445566778899aabbccddeeff span=0001000000000002 parent=0001000000000001 k8f76f6e1=00000000000004d2 f=00] event=rfq.price.lookup
[tid=0 trace=00112233445566778899aabbccddeeff span=0001000000000003 parent=0001000000000002 k8f76f6e1=00000000000004d2 f=00] event=rfq.response.send
```

## Notes
- Requires C++20 for `consteval` hashing (`TLOG_KEY`).
- Provide a trace id generator via `tlog::set_trace_source()` for real trace ids.
- `carrier` includes `parent` so logs can preserve lineage across hops even before span export.
- `tlog::set_corr(k, v)` updates the correlation key without starting a new trace.
- `tlog::set_flags(f)` and `tlog::or_flags(f)` update trace flags without new ingress.
- `tlog::reset()` clears trace/span/corr context without changing `tidx` or `span_seq`.
- `tlog::logi(fmt, ...)` style helpers accept non-literal formats (macros require literals).
- `TLOG_TRACE_SOURCE_REQUIRED` asserts if no trace source is set at ingress.
- `TLOG_TRACE_SOURCE_RDTSC` uses a rdtsc-based fallback if no trace source is set.
- `TLOG_NOFMTLOG` makes `TLOG*` macros and `tlog::log*` helpers no-op (no fmtlog dependency).

Example flags:
```
-DTLOG_TRACE_SOURCE_REQUIRED -DTLOG_NOFMTLOG
```

Examples:
```cpp
// clear context between unrelated jobs
tlog::reset();

// zeroed carrier for pooled messages
auto c = tlog::carrier_zero();

// set/flip trace flags
tlog::set_flags(0x01);
tlog::or_flags(0x02);

// skip init asserts in hot paths (only if you guarantee init_thread is called)
// g++ ... -DTLOG_ASSUME_TLS_INIT

// placeholder ingress when ID is only known after parsing
TINGRESS_PENDING("rfq_id");
// ...parse...
tlog::set_corr(TLOG_KEY("rfq_id"), rfq_id_u64);
```

`TINGRESS_PENDING` is intended for low-latency parsing flows where the correlation id
is not immediately available. It starts the trace with a zero value for the key and
lets you fill the real id later via `tlog::set_corr()`. This keeps early logs traced
without forcing a hash or parse in the ingress hot path.
