
# Bugged — TryHackMe Write-up

## Overview

| Attribute | Details |
|---|---|
| Platform | TryHackMe |
| Room | Bugged |
| Category | IoT Security / Network Security |
| Target IP | `10.65.190.169` |
| Primary Service | MQTT |
| Primary Port | `1883/TCP` |
| Protocol | MQTT |
| Environment | Kali Linux |
| Status | Technical investigation documented |

### Objective

Investigate a potentially compromised IoT device by examining its MQTT communication, identifying exposed topics, analyzing configuration messages, and understanding how the device communicates with its backend infrastructure.

The investigation focuses on MQTT enumeration, information disclosure, message analysis, and identifying potential security weaknesses in the IoT communication mechanism.

---

## 1. Initial Investigation

The first phase focused on understanding the target and identifying its exposed communication services.

### 1.1 Target Information

```text
Target IP: 10.65.190.169
Service of Interest: MQTT
Port: 1883/TCP
```

MQTT (Message Queuing Telemetry Transport) is a lightweight messaging protocol commonly used in IoT environments.

It follows a publish/subscribe communication model involving:

- **Publisher:** Sends messages to a topic.
- **Subscriber:** Receives messages from subscribed topics.
- **Broker:** Handles message distribution between publishers and subscribers.
- **Topic:** Identifies the channel through which messages are exchanged.

### 1.2 Understanding MQTT Communication

The MQTT communication model can be represented as follows:

```text
                  MQTT Broker
                 10.65.190.169
                       |
             Port 1883 / TCP
                       |
          +------------+------------+
          |                         |
      Publisher                 Subscriber
          |                         |
     Sends messages          Receives messages
          |                         |
          +-------- MQTT Topic -----+
```

The objective was to inspect the messages exchanged through the MQTT broker and identify potentially sensitive information.

---

## 2. MQTT Enumeration

### 2.1 Subscribing to All Topics

The MQTT broker was investigated using the Mosquitto client.

**Command:**

```bash
mosquitto_sub -h 10.65.190.169 -p 1883 -t '#' -v
```

**Command breakdown:**

| Option | Description |
|---|---|
| `mosquitto_sub` | MQTT subscription client |
| `-h` | Specifies the MQTT broker address |
| `-p` | Specifies the broker port |
| `-t` | Specifies the topic to subscribe to |
| `#` | Wildcard matching all topic levels |
| `-v` | Displays both topic names and message contents |

**Analysis:**

The `#` wildcard allows the subscriber to receive messages from all topics accessible through the broker.

This is particularly useful during MQTT reconnaissance because it can reveal communication channels that are not documented or directly exposed by the application.

### 2.2 Discovered MQTT Topics

During enumeration, multiple IoT-related topics were observed.

One particularly interesting topic was identified:

```text
yR3gPp0r8Y/AGlaMxmHJe/qV66JF5qmH/config
```

The topic contained a configuration message with potentially important information about the device.

**Finding:**

The configuration topic became the primary focus of the investigation.

---

## 3. Configuration Message Analysis

### 3.1 Identifying Encoded Data

The configuration message contained Base64-encoded JSON data.

Base64 is an encoding mechanism that represents binary or textual data using ASCII characters.

It is important to understand that Base64 is not encryption. Encoded information can be decoded without a secret key.

### 3.2 Decoding Base64

The configuration message was analyzed to retrieve its underlying JSON structure.

**Example decoding command:**

```bash
echo '<BASE64_PAYLOAD>' | base64 -d
```

**Decoded configuration information:**

```json
{
  "id": "cdd1b1c0-1c40-4b0f-8e22-61b357548b7d",
  "commands": [
    "HELP",
    "CMD",
    "SYS"
  ],
  "pub": "U4vyqNlQtf/0vozmaZyLT/15H9TF6CHg/pub",
  "sub": "XD2rfR9Bez/GqMpRSEobh/TvLQehMg0E/sub"
}
```

### 3.3 Configuration Analysis

The decoded configuration revealed several important fields.

| Field | Description |
|---|---|
| `id` | Unique identifier associated with the device |
| `commands` | List of supported commands |
| `pub` | MQTT publishing topic |
| `sub` | MQTT subscription topic |

**Device identifier:**

```text
cdd1b1c0-1c40-4b0f-8e22-61b357548b7d
```

**Supported commands:**

```text
HELP
CMD
SYS
```

**Publishing topic:**

```text
U4vyqNlQtf/0vozmaZyLT/15H9TF6CHg/pub
```

**Subscription topic:**

```text
XD2rfR9Bez/GqMpRSEobh/TvLQehMg0E/sub
```

**Security relevance:**

The configuration message exposed internal communication details, including the device identifier, supported commands, and MQTT communication channels.

This represents potentially sensitive information disclosure.

---

## 4. MQTT Communication Architecture

Based on the discovered configuration, the device appeared to use dedicated MQTT topics for publishing and subscribing.

The communication structure can be represented as follows:

```text
                  MQTT Broker
                10.65.190.169:1883
                         |
                 IoT Device Configuration
                         |
              +----------+----------+
              |                     |
          Publish                 Subscribe
              |                     |
              v                     v
 U4vyqNlQtf/0vozmaZyLT/15H9TF6CHg/pub

 XD2rfR9Bez/GqMpRSEobh/TvLQehMg0E/sub
```

The configuration indicates that the device uses separate channels for outgoing and incoming messages.

These topics are important when investigating how the device exchanges commands and responses with the MQTT broker.

---

## 5. Security Observations

The initial investigation revealed several security considerations associated with the MQTT implementation.

### 5.1 Information Disclosure

The MQTT broker exposed configuration information through accessible topics.

The information included:

- Device identification.
- Supported command names.
- Publishing topic.
- Subscription topic.

Exposing internal device configuration can provide useful information to an attacker during reconnaissance.

### 5.2 MQTT Topic Exposure

MQTT topics can reveal details about an IoT device's internal communication architecture.

If a broker permits unauthorized subscriptions, sensitive messages may become accessible to unintended clients.

### 5.3 Base64 Is Not Encryption

The configuration message used Base64 encoding.

Base64 only changes the representation of data and does not provide confidentiality or protection against unauthorized access.

Sensitive configuration information should be protected using appropriate encryption and access-control mechanisms.

### 5.4 MQTT Authentication and Authorization

MQTT brokers should enforce authentication and topic-level authorization.

Recommended security measures include:

- Require authenticated MQTT clients.
- Restrict topic subscriptions and publishing permissions.
- Use TLS to protect communications.
- Avoid exposing sensitive configuration information.
- Monitor unexpected MQTT connections and subscriptions.

---

## 6. Key Findings

The following findings were established during the investigation.

| Finding | Description |
|---|---|
| MQTT broker | Identified at `10.65.190.169:1883` |
| Topic enumeration | Multiple IoT topics discovered |
| Configuration topic | `yR3gPp0r8Y/AGlaMxmHJe/qV66JF5qmH/config` |
| Encoding | Base64 |
| Message format | JSON |
| Device ID | UUID recovered from configuration |
| Supported commands | HELP, CMD, SYS |
| Publishing topic | Identified |
| Subscription topic | Identified |

---

## 7. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| Mosquitto | MQTT client and broker communication |
| `mosquitto_sub` | MQTT topic subscription |
| Base64 | Decoding configuration messages |
| Nmap | Network reconnaissance |

---

## 8. Lessons Learned

This investigation introduced several important concepts in IoT and network security.

### MQTT Protocol

Understanding the publish/subscribe architecture and the role of MQTT brokers, publishers, subscribers, and topics.

### MQTT Enumeration

Learning how to subscribe to accessible topics and inspect messages exchanged by IoT devices.

### Information Disclosure

Identifying how exposed configuration messages can reveal internal device information.

### Base64 Encoding

Understanding the difference between encoding and encryption and why Base64 does not provide confidentiality.

### IoT Security

Recognizing the importance of authentication, authorization, encrypted communication, and secure topic management.

---

## 9. Conclusion

The Bugged investigation demonstrated how MQTT communication can expose valuable information about an IoT device.

By subscribing to accessible MQTT topics, a configuration channel was discovered containing Base64-encoded JSON data.

Decoding this message revealed a device identifier, supported commands, and dedicated publishing and subscription topics.

These findings demonstrate the importance of securing MQTT brokers and restricting access to internal device communication channels.

Further exploitation findings and final challenge evidence should be documented alongside their actual terminal outputs.

---

## Disclaimer

This write-up documents an educational security investigation conducted within the TryHackMe platform.

All testing was performed within the authorized challenge environment.

---

**Learning Approach:** Learn. Practice. Document.
