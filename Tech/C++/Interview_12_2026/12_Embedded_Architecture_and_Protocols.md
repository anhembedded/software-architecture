---
title: "Embedded Architecture and Communication Protocols"
tags:
  - interview
  - embedded
  - english/b2
status: review
---

# Embedded Architecture and Communication Protocols

[[00_Interview_Map|Back to interview map]]

> [!tip] Practice
> Say the spoken answer in your own words first. Open technical notes only for follow-up questions. Code snippets are illustrative unless stated otherwise.

## 1. What is an instruction set architecture (ISA)?

> [!info] Supplemented topic — the source lists instruction-set types without an answer. The RISC/CISC distinction is an interpretation of that heading.

**Spoken answer**

An instruction set architecture defines the instructions and programming model that a processor supports. It describes what machine code the CPU can execute. Two common terms are RISC and CISC. RISC architectures generally aim for simpler instruction designs, while CISC architectures may provide more complex instructions. However, modern processor performance depends on much more than this classification.

> [!note]- Technical notes
> ARM and RISC-V are commonly associated with RISC, and x86 with CISC. ISA differs from microarchitecture, which describes how a CPU implements the ISA. Instruction length, execution time and power consumption cannot be inferred from RISC/CISC alone.

## 2. What is the difference between big-endian and little-endian?

> [!info] Supplemented topic — the original note contains only the question.

**Spoken answer**

Endianness describes the byte order of a multi-byte value in memory. In big-endian format, the most significant byte is stored at the lowest address. In little-endian format, the least significant byte is stored at the lowest address. It matters when we exchange binary data between systems that use different byte orders.

| Value `0x12345678` | Low address | +1 | +2 | High address |
|---|---|---|---|---|
| Big-endian | `12` | `34` | `56` | `78` |
| Little-endian | `78` | `56` | `34` | `12` |

> [!note]- Technical notes
> Endianness is byte order, not necessarily bit transmission order. Network byte order is conventionally big-endian for standard IP-related integer fields. Serialize using the protocol's defined byte order instead of assuming the host layout.

## 3. What is SPI?

**Spoken answer**

SPI stands for Serial Peripheral Interface. 
It is a synchronous serial interface commonly used between a microcontroller and peripherals such as sensors or Flash memory. 
A controller generates the clock and selects the target device. SPI is often used when we need fast, simple communication over a short distance on a board.

| Signal | Meaning |
|---|---|
| MOSI | Controller-to-peripheral data |
| MISO | Peripheral-to-controller data |
| SCLK | Serial clock |
| CS | Chip select |

> [!note]- Technical notes
> Traditional signal names are Master Out Slave In and Master In Slave Out. Standard four-wire SPI can transfer in both directions simultaneously. CPOL and CPHA determine clock polarity and sampling phase. SPI has no universal device-addressing or acknowledgment scheme; device timing and framing must match the datasheet. Some devices use three-wire or multi-I/O variants.

## 4. What is MQTT?

**Spoken answer**

MQTT is a lightweight messaging protocol based on the publish-subscribe model. 
Clients send messages to a broker using topics, and the broker forwards them to clients that subscribe to those topics. 
It is common in IoT systems because it has relatively low protocol overhead and supports different message delivery guarantees.

```mermaid
flowchart LR
    A[Publisher] -->|Publish topic| B[Broker]
    B -->|Deliver| C[Subscriber A]
    B -->|Deliver| D[Subscriber B]
```

> [!note]- Technical notes
> MQTT commonly uses TCP and maintains a connection while communicating; clients can disconnect and reconnect. Session settings can preserve subscriptions or eligible messages, but offline delivery depends on configuration. QoS 0, 1 and 2 provide at-most-once, at-least-once and exactly-once delivery at the MQTT protocol level respectively. TLS and authentication must be configured; encryption is not automatic.

## 5. How is MQTT different from HTTP?

**Spoken answer**

MQTT normally uses a broker and a publish-subscribe model, which allows producers and consumers to communicate without knowing each other directly. 
HTTP is usually used with a request-response model. 
MQTT is a good fit for continuous telemetry and event delivery, while HTTP is useful for APIs and retrieving resources. 
I choose based on the communication pattern and system requirements.

> [!note]- Technical notes
> HTTP is not inherently inefficient, and MQTT is not always lower power. Connection management, payload size, TLS, message frequency, and QoS affect actual resource use. MQTT security can include TLS, credentials, certificates and topic access controls.

## Quick recall

- Does SPI require a clock? Yes, it is synchronous.
- What selects the target SPI device? Chip select in typical SPI.
- What connects MQTT publishers and subscribers? The broker.
- Does MQTT automatically encrypt traffic? No.
- What does endianness describe? Byte order of multi-byte values.
