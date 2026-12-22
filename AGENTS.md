## Code Conventions

### Comment Discipline

- Default to self-documenting code. Prefer named helpers, constants, types, and small functions over explanatory comments.
- Do not add comments that restate code, narrate control flow, label obvious sections, or explain what a well-named symbol already says.
- Comments are allowed when they capture non-obvious **why**: hardware timing, protocol compatibility, datasheet constraints, race/lifetime assumptions, safety tradeoffs, or historical regression context.
- Keep comments concise and local. Aim for one line; use two only when the constraint genuinely needs it.
- If a comment wants to become a paragraph, first try to extract or rename code so the comment becomes unnecessary. Keep the paragraph only when the historical context is essential.
- When touching existing code, remove stale, redundant, or "what" comments in the edited area instead of preserving comment noise.

### Architecture Boundaries

- Treat `hardware/ESP32` and `hardware/windows_linux` as HAL/platform code. HAL files must not include `applicationInternal/...` headers or depend on application-layer internals.
- Application code should consume HAL functionality through `src/applicationInternal/hardware/hardwarePresenter.h`. The matching `.cpp` is the application-side bridge to `hardware/hardwareLayer.h`; do not include HAL headers or call `_HAL` functions directly from other application modules.
- Keep ownership with the layer that understands the behavior. When HAL needs app-owned configuration, pass it down through `hardwarePresenter` and explicit HAL setters instead of introducing generic buckets such as `src/shared` or `src/utilities`.
- Keep protobuf encode/decode and hub command semantics in the hub/application layer. ESP-NOW and WebSocket HAL APIs should describe generic byte/message transport unless the HAL behavior is truly protocol-specific.
- Keep MQTT, ESP-NOW, and WebSocket as valid first-class hub transports. Avoid fixes that only preserve one transport path unless the branch explicitly narrows scope.
- Keep ESP32 and `windows_linux` HAL interfaces in parity. When a HAL signature changes, update both implementations and the simulator/mock path together.
- HAL callbacks should be registered as function pointers and null-guarded before invocation. HAL code should not reach upward into app-specific objects directly.

### Control Flow

- Prefer guard clauses and early returns over nested conditionals. Keep the happy path flat and visible.
- When an error branch logs and exits, return immediately from that branch instead of wrapping the remaining work in an `else`.
