# BLE Covert Channel Research in Air-Gapped Systems

This repository documents Bluetooth Low Energy (BLE) covert channel research. The [project report](docs/Project%20-%20report.pdf) describes experiments and a detection prototype. Implementation source is not published here.

## Implementation scope

The separately inspected package contains a Node.js BLE peripheral using bleno, configuration, and bundled dependencies. It supports connected GATT command writes, response notifications, local file and command handling, indexed response chunks, and requested retransmissions. The package lacks the complementary central application, detector, benchmark harness, and raw measurement logs.

The report describes a Node.js/Noble central and Swift/CoreBluetooth peripheral. The inspected Node.js/bleno peripheral differs from the reported test implementation. Its application pacing settings do not establish negotiated BLE parameters or measured throughput.

See [ARCHITECTURE.md](ARCHITECTURE.md) for details and limitations.

## Reported results

Section V describes 200 KB transfers and end-to-end throughput measurements. Table I reports 29.97 KB/s at 0 feet for two Apple Silicon Macs, 22.1 KB/s at 50 feet in the same room, and failure at 70 feet. With a closed door, throughput was 19.9 KB/s at 50 feet and the connection failed at 60 feet. Table II reports 15.2 KB/s at 0 feet for an Apple Silicon and Intel Mac pair, 0.4 KB/s at 120 feet, and failure at 125 feet.

The reported 64–127× improvement compares close-range results with a published 236 bytes/s advertisement baseline. The report does not establish a matched hardware comparison or provide trial counts and statistical uncertainty. These experiments were not independently repeated during the package review.

## Detection research

Section VI describes a proof of concept using an nRF52840 dongle, Raccoon firmware, Python processing, and a Flask dashboard. It uses cumulative data volume for alerts. The report identifies pairing detection as unfinished and provides no quantitative accuracy evaluation. The inspected peripheral package contains no detector.

This work is intended for authorized security research and defensive study.
