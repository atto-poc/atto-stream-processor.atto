# Event-time window aggregation

An in-memory processor sums integer values in four fixed ten-tick windows. It accepts out-of-order input for open windows and rejects events for windows already closed by a monotonic watermark.

The fixture checks exact window boundaries, late-drop behavior, open-window corrections, watermark regression and the resulting sums.

## Run the proof of concept

From the repository root, use the Java backend launcher to check and run the
entry point declared in [.atto.pkg.toml](.atto.pkg.toml). The demo runs the
assertions in [src/main.atto](src/main.atto) and exits with an error on failure.

```sh
atto-java --check
atto-java
```

Expected stdout from the second command:

```text
PASS stream-processor
```

Here, `atto-java` is a launcher for [atto-source.java at the verified revision](https://github.com/atto-lang/atto-source.java/tree/473606254a04518d94efcd1714814ce359619743).
If you do not have a launcher, build that checkout with Maven and JDK 25, then
define this shell function with `compiler_dir` set to the checkout's absolute
path:

```sh
(cd "$compiler_dir" && mvn -q -DskipTests compile dependency:build-classpath \
  -Dmdep.outputFile=target/atto-classpath)

atto-java() {
  java --enable-native-access=ALL-UNNAMED --sun-misc-unsafe-memory-access=allow \
    -cp "$compiler_dir/target/classes:$(cat "$compiler_dir/target/atto-classpath")" \
    dev.oreslang.launcher.OresMain "$@"
}
```

Verified with the Java backend on macOS using interpreter fallback.

## Future work

The demo consumes a finite local fixture. Checkpointing, recovery, configurable windows and distributed processing are future work.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Aggregate late and reordered events and compare with batch oracle.

### Architecture
- source
- window operator
- watermark tracker
- sink

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- Deterministic window closure and explicit late-data policy.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

### Components and ownership
Source actor, bounded stage channels, keyed state, watermark/window engine. Typed message contracts, explicit owners, bounded buffers.

### Algorithm and implementation order
Use event-time tumbling windows with deterministic watermark progression and explicit late-data policy; bound queues, snapshot state and offsets consistently before acknowledging checkpoints.

### Executable acceptance workload
Feed out-of-order synthetic events, compare counts/sums with batch oracle, pause sink and recover from checkpoint; test late events and duplicate input.

### Formal obligations
Check window assignment, checkpoint equivalence, watermark monotonicity and bounded queues. Document assumptions, bounds, solver and counterexamples; model results do not certify compiled guests.

### Benchmark
Events/sec, end-to-end lag, state bytes and checkpoint duration. Pin workload, source/compiler SHA, environment and actual runner; report raw samples, allocation and peak memory.

### Delivery gates
- Deterministic Atto fixture and independent oracle; negative cases.
- Execute real guest, then add persistence/transport and interruption tests as applicable.
- Formal checks and applicable backend parity; AOT/zero-guest-GC require evidence. Host-only and zero-step CI are not executed guest evidence.
<!-- /atto-poc-implementation-v2 -->
