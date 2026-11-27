
# WireDrop
### Local Network File Transfer

**A lightweight, concurrent file transfer utility for Linux, built from the ground up in C.**

## Overview

WireDrop is a systems programming project focused on developing a reliable file transfer utility for devices connected to the same Local Area Network (LAN).

Built around a client-server architecture, WireDrop aims to enable direct file transfers over TCP/IPv4 without relying on cloud-based services or external file-sharing platforms.

The server is designed to handle multiple incoming connections concurrently through a POSIX thread pool, while file integrity will be verified using SHA-256 checksums.

## Project Objectives

- Implement a custom application-layer protocol over TCP/IPv4.
- Support concurrent client connections using POSIX threads.
- Transfer files efficiently through fixed-size data chunks.
- Ensure file integrity through SHA-256 verification.
- Handle network interruptions and resource management.
- Evaluate transfer performance and resource consumption.

## Technical Stack

- **Language:** C (C17)
- **Platform:** Linux
- **Networking:** TCP/IP Sockets
- **Concurrency:** POSIX Threads
- **Integrity Verification:** SHA-256 (OpenSSL)
- **Build System:** GCC & GNU Make

## Development Status

WireDrop is currently in its initial development stage.

The project architecture and technical specifications have been defined. Implementation is currently underway.
