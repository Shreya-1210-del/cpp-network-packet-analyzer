# C++ Network Packet Analyzer & Deep Packet Inspection Engine

A C++17 network analysis project that combines PCAP packet parsing, Deep Packet Inspection (DPI), connection tracking, application-layer metadata extraction, rule-based traffic filtering, and multithreaded packet processing.

The project explores how network traffic can be inspected at multiple layers, how packets can be grouped into flows, and how traffic-processing workloads can be distributed across concurrent workers.

## Overview

Network packets contain information across multiple protocol layers. Inspecting individual packets provides only part of the picture; understanding communication patterns also requires examining transport metadata, application-layer information, and relationships between packets belonging to the same connection.

This project implements a packet-analysis and DPI system with multiple processing approaches:

- A packet analyzer for inspecting Ethernet, IPv4, TCP and UDP packet structures.
- A single-threaded DPI engine for application-aware inspection and traffic filtering.
- A multithreaded DPI pipeline using hash-based load balancing, fast-path workers and thread-safe queues.
- A modular DPI implementation with dedicated components for connection tracking, rule management, load balancing and packet processing.

The implementations operate on saved PCAP files and produce packet-analysis information and filtered PCAP output.

## Features

### 1. Network Packet Parsing

- Reads packets from PCAP capture files.
- Parses Ethernet headers and extracts source and destination MAC addresses.
- Inspects IPv4 headers, including source and destination IP addresses, protocol identifiers and TTL.
- Extracts TCP ports, sequence numbers, acknowledgement numbers and TCP flags.
- Extracts UDP source and destination ports.
- Identifies packet payloads and displays payload length and hexadecimal previews.
- Reports packet counts and parsing errors.

### 2. Deep Packet Inspection

Inspects supported application-layer metadata to identify information beyond basic network and transport headers.

- **TLS:** Extracts Server Name Indication (SNI) from supported TLS ClientHello packets.
- **HTTP:** Extracts Host information from supported HTTP requests.
- **DNS:** Extracts domain information from supported DNS queries.
- **Application classification:** Uses extracted domain information and port-based fallbacks to classify supported traffic.

### 3. Connection and Flow Tracking

- Identifies flows using the network five-tuple: source IP, destination IP, source port, destination port and protocol.
- Maintains per-flow packet and byte statistics.
- Tracks TCP connection-state information using flags such as SYN, ACK, FIN and RST.
- Supports reverse-tuple lookup in the connection-tracking component.
- Includes connection cleanup based on inactivity.

### 4. Rule-Based Traffic Filtering

Provides configurable traffic-filtering functionality.

- Block traffic based on source IP addresses.
- Block traffic based on application classification.
- Block traffic using domain-name matching.
- Support exact and wildcard domain rules in the modular rule manager.
- Load and manage filtering rules through dedicated rule-management components.
- Forward permitted packets and discard packets matching configured blocking rules.
- Write forwarded traffic into an output PCAP file.

### 5. Multithreaded Packet Processing

Implements a concurrent processing pipeline to distribute packet-processing work across multiple threads.

- A PCAP reader supplies packets to the processing pipeline.
- Load-balancer threads distribute packets using five-tuple-based hashing.
- Fast-path worker threads perform flow tracking, inspection, classification and filtering.
- Thread-safe queues coordinate communication between processing stages.
- An output-writer stage collects and writes forwarded packets.
- Supports configurable load-balancer and fast-path worker counts in the multithreaded implementation.

### 6. Statistics and Reporting

- Tracks packet-processing totals.
- Reports forwarded and dropped packets.
- Maintains flow-level packet and byte statistics.
- Provides application-classification statistics.
- Reports processing distribution across load balancers and fast-path workers in the multithreaded implementation.

## Architecture

The multithreaded DPI implementation follows a producer–consumer processing model.

```text
                  PCAP Input
                      |
                      v
                 PCAP Reader
                      |
                      v
             Five-Tuple Hashing
                      |
             +--------+--------+
             |                 |
             v                 v
        Load Balancer 0   Load Balancer 1
             |                 |
        +----+----+       +----+----+
        |         |       |         |
        v         v       v         v
      Fast      Fast    Fast      Fast
      Path 0    Path 1  Path 2    Path 3
        |         |       |         |
        +---------+-------+---------+
                      |
                      v
                Output Queue
                      |
                      v
                 PCAP Writer
                      |
                      v
                Output PCAP
```

The architecture separates packet ingestion, distribution, inspection and output generation. Hash-based distribution helps keep packets belonging to the same five-tuple assigned to the same processing path.

The repository also contains a modular DPI implementation with separate components for packet parsing, connection tracking, load balancing, fast-path processing and rule management.

## Technology Stack

- **Language:** C++17
- **Network Capture:** PCAP
- **Build System:** CMake
- **Concurrency:** C++ threads and synchronization primitives
- **Core Concepts:** TCP/IP, packet parsing, DPI, flow tracking, producer–consumer architecture, hash-based load balancing and rule-based filtering

## Repository Structure

```text
cpp-network-packet-analyzer/
|
|-- include/
|   |-- connection_tracker.h
|   |-- dpi_engine.h
|   |-- fast_path.h
|   |-- load_balancer.h
|   |-- packet_parser.h
|   |-- pcap_reader.h
|   |-- platform.h
|   |-- rule_manager.h
|   |-- sni_extractor.h
|   |-- thread_safe_queue.h
|   |-- types.h
|
|-- src/
|   |-- connection_tracker.cpp
|   |-- dpi_engine.cpp
|   |-- dpi_mt.cpp
|   |-- fast_path.cpp
|   |-- load_balancer.cpp
|   |-- main.cpp
|   |-- main_dpi.cpp
|   |-- main_simple.cpp
|   |-- main_working.cpp
|   |-- packet_parser.cpp
|   |-- pcap_reader.cpp
|   |-- rule_manager.cpp
|   |-- sni_extractor.cpp
|   |-- types.cpp
|
|-- test_dpi.pcap
|-- output.pcap
|-- generate_test_pcap.py
|-- CMakeLists.txt
|-- WINDOWS_SETUP.md
|-- README.md
```

## Getting Started

### Requirements

- A C++17-compatible compiler.
- CMake 3.16 or later.
- The required PCAP development library and headers for the target platform.

### Build the Packet Analyzer

The supplied CMake configuration builds the basic packet-analyzer executable.

```bash
git clone <repository-url>
cd cpp-network-packet-analyzer

mkdir build
cd build

cmake ..
cmake --build .
```

### Run the Packet Analyzer

```bash
./packet_analyzer <input.pcap>
```

Refer to `WINDOWS_SETUP.md` for the Windows environment and setup instructions.

### DPI Implementations

The repository contains separate entry points for the single-threaded, multithreaded and modular DPI implementations. Their source files and command-line options are available in `src/`.

The CMake target above builds the basic packet analyzer; it does not automatically build every DPI implementation. Build requirements and entry points should be checked for the selected implementation.

## Technical Concepts Demonstrated

- Ethernet and IPv4 packet parsing
- TCP and UDP header inspection
- Application-layer metadata extraction
- Deep Packet Inspection
- Five-tuple-based flow identification
- TCP connection-state tracking
- Domain-based application classification
- Rule-based packet filtering
- Multithreading and thread-safe queues
- Hash-based load balancing
- Producer–consumer architecture
- PCAP input and output processing

## Limitations

- Packet processing is based on saved PCAP files rather than live network capture.
- The packet parser's supported network-layer implementation focuses on IPv4.
- TLS inspection extracts supported handshake metadata; it does not decrypt HTTPS traffic.
- HTTP, DNS and TLS inspection are limited to the implemented parsing paths and available packet data.
- QUIC inspection is limited and does not implement complete QUIC decryption or stream reassembly.
- Application classification uses heuristics and domain matching, so classifications may not always be definitive.
- TCP stream reassembly and comprehensive support for all protocol variants are not implemented.

## Disclaimer

Use this project only with packet captures and network traffic that you own or are authorized to inspect. The project is intended for network-protocol analysis, learning and experimentation.
