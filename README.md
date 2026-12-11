# Bluesky push notifier (archived)

This repository preserves Catbird’s former standalone push service. Push delivery moved to Nest in July 2026. For a missing notification, start with the service responsible for the affected step.

| Step | Current implementation |
| --- | --- |
| Read Bluesky relay events and enqueue social notification candidates | [Catbird firehose](https://github.com/joshlacal/catbird-firehose) |
| Register devices, apply preferences and deliver social or chat notifications | [Nest push services](https://github.com/joshlacal/nest/tree/main/catbird/src/services/push) |
| Generate encrypted chat wake requests for the push gateway | [MLS delivery service](https://github.com/joshlacal/mls-ds) |

The App Attest reports, monitoring instructions, recovery procedures and deployment notes in this checkout describe the retired service. For local work on its historical implementation, see the [development guide](AGENTS.md).
