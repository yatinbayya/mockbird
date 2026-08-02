<p align="center">
  <img src="assets/mockbird-icon-rounded.png" width="128" alt="Mockbird app icon">
</p>

<h1 align="center">Mockbird</h1>

<p align="center">
  A native HTTP(S) debugger and mocking app for macOS.
</p>

<p align="center">
  <a href="https://github.com/yatinbayya/mockbird/releases/latest"><img alt="Releases" src="https://img.shields.io/badge/Releases-5B5BD6?style=flat-square"></a>
  <img alt="macOS 15 or later" src="https://img.shields.io/badge/macOS-15%2B-111111?style=flat-square&logo=apple&logoColor=white">
  <img alt="Apple silicon" src="https://img.shields.io/badge/Apple%20silicon-required-111111?style=flat-square&logo=apple&logoColor=white">
  <img alt="Built with Swift" src="https://img.shields.io/badge/Swift-native-F05138?style=flat-square&logo=swift&logoColor=white">
</p>

<p align="center">
  <a href="https://github.com/yatinbayya/mockbird/releases/latest"><strong>Download the latest version</strong></a>
  ·
  <a href="https://mockbird.io/legal/">Privacy &amp; Terms</a>
</p>

## Features

- Capture HTTP, HTTPS, WebSocket, GraphQL, and protobuf traffic.
- Inspect headers, bodies, cookies, authentication, timing, and WebSocket frames.
- Replay requests, compare responses, generate cURL, and export HAR data.
- Create response mocks and apply rules such as blocking, mapping, DNS spoofing, and latency.
- Follow guided setup for Macs, Apple simulators and devices, Android, and common backend runtimes.

## Install

1. Download `Mockbird.dmg` from the [latest release](https://github.com/yatinbayya/mockbird/releases/latest).
2. Open the disk image.
3. Drag **Mockbird** into **Applications**.
4. Open Mockbird and follow the capture setup guide.

Mockbird requires macOS 15 or later on Apple silicon.

> [!NOTE]
> The current build is not notarized. If macOS blocks it, open **System Settings → Privacy & Security** and choose **Open Anyway**.

## Privacy

Captured traffic stays on your Mac unless you explicitly copy, export, share, or replay it. Mockbird sends limited anonymous product analytics, but never sends intercepted URLs, headers, bodies, cookies, tokens, or certificate data.

Read the complete [Privacy Policy and Terms of Use](LEGAL.md).

Only inspect traffic from apps, devices, and services you own or are authorized to test.

## Support

Found a bug or have a feature request? [Open an issue](https://github.com/yatinbayya/mockbird/issues). Remove credentials and private traffic from any logs or screenshots before sharing them.
