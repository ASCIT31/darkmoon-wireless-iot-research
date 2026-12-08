
# Darkmoon Wireless & IoT Research

Applied, laboratory-scoped research on **MQTT/AMQP/BLE/Zigbee IoT messaging and wireless**, behind the `wireless-iot` specialist in **Darkmoon Pro**.

> **Authorised testing only.** No weaponised payloads, no step-by-step attacks, no Pro-only internals.

## Research question
Can a guardrailed agent enumerate and reason about this surface in a controlled lab and produce auditable, human-reviewable findings — without destructive operations?

## Method
See `METHODOLOGY.md` (shared). Designated laboratory/simulator targets on a closed lab network; non-destructive consultations; findings via the campaign to findings to report pipeline, provenance where available; human review.

## Experimental results (laboratory, system-reported) — stated plainly
- **One e2e LLM campaign** on this surface (2026-12-07, lab: RabbitMQ 3.13.7 broker; campaign `b47afcb9`; source: dm-fix6/bench banc3 provenance) recorded **27 system-reported findings**, status **completed**.
- These are **system-reported, for human review — NOT independently verified or certified**. Counts differ between campaigns (this agent was exercised more than once with different results) and **must not be aggregated** into a single total.
- Results are specific to `wireless-iot` and are **not** transferable to other specialists.
- No claim of universal accuracy, "zero false positives", comprehensive coverage, or production-level effectiveness.

## Limitations
- System-reported lab results; network isolation and runtime-discovered-identifier confidentiality are **deployment responsibilities**.
- Guardrails are defence-in-depth, **not** a complete safety boundary.
- Full evidence registry: [`evidence/E2E-CAMPAIGNS-PUBLIC.csv`](evidence/E2E-CAMPAIGNS-PUBLIC.csv).

## Who this is relevant to
Operators, manufacturers, integrators and Product Security / CISO teams in this sector — **as relevant audiences, not customers**.

## License
See `LICENSE` (CC-BY-4.0 docs/data + Apache-2.0 code); owner to confirm before release.
