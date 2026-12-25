# BLE Peripheral Architecture

This document describes the separately inspected Node.js peripheral package and its relationship to the [research report](docs/Project%20-%20report.pdf). The review used static inspection. Hardware behavior was not independently tested.

## Component boundaries

The package contains a bleno peripheral, configuration, and bundled dependencies. The peripheral advertises for discovery and exposes a GATT service with a writable command characteristic and a notification response characteristic. The complementary central application is absent. Receiver-side reconstruction and recovery therefore remain unverified.

The peripheral handles local file reads and shell commands with the running process's permissions. It does not implement initial compromise or persistence. Command senders are not authenticated by the application. Platform pairing and consent behavior depend on the operating system and were not tested.

## Response handling

The peripheral fragments responses into indexed notifications, sends them with application-level pacing, and retains chunks for requested retransmission. Acknowledgments are recognized without updating transfer state. The configured chunk size leaves up to 97 payload bytes after a four-byte index. The application uses a nominal 30 ms pacing interval and batches of six. These settings do not establish the negotiated MTU or controller behavior. Notification size is not adapted to the value supplied by the subscription callback.

## Relationship to the report

Section IV-D describes a Node.js/Noble central and Swift/CoreBluetooth peripheral, with a different notification layout. The inspected package uses Node.js/bleno for the peripheral. The reported measurements cannot be attributed to this exact package from the available evidence.

Section V describes 200 KB transfers and end-to-end measurements. Table I reports 29.97 KB/s at close range for two Apple Silicon Macs, 22.1 KB/s at 50 feet in the same room, and failure at 70 feet. With a closed door, the result was 19.9 KB/s at 50 feet and failure at 60 feet. Table II reports 15.2 KB/s at close range for an Apple Silicon and Intel pair, 0.4 KB/s at 120 feet, and failure at 125 feet.

The reported 64–127× comparison uses a published advertisement baseline of 236 bytes/s. Trial counts and statistical uncertainty are unspecified. The package lacks the central application, benchmark harness, and raw logs needed for replication.

## Detection research

Section VI describes a proof of concept using an nRF52840 dongle with Raccoon firmware, Python processing, and a Flask dashboard. The prototype uses cumulative data volume for alerts. Pairing detection was unfinished, and quantitative detection accuracy is unreported. The inspected package contains no sniffer integration or detector.

## Validation

The package was reviewed without running the code or performing BLE hardware tests. The report documents experiments on the system described in the paper. Compatibility, pairing behavior, throughput, and range for the inspected package remain unverified.
