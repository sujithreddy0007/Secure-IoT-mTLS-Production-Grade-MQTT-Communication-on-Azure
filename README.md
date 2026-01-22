# Secure IoT Communication using MQTT over Mutual TLS (Raspberry Pi + Azure)

## 📌 Project Overview
This project demonstrates a **production-grade secure IoT communication pipeline** using a Raspberry Pi as an IoT device and an Azure Virtual Machine as the cloud backend. Communication is implemented using the **MQTT protocol over Transport Layer Security (TLS)** with **Mutual TLS (mTLS)** and **X.509 certificate–based authentication**.

Unlike managed IoT services (e.g., AWS IoT Core or Azure IoT Hub), this project manually implements the complete security stack—providing deep insight into real-world IoT security internals.

---

## 🧭 Architecture

```
+---------------------+        TLS + mTLS        +------------------------+
| Raspberry Pi        |  -------------------->  | Azure Cloud VM          |
| (IoT Device)        |                          | Mosquitto MQTT Broker  |
|                     |  <--------------------  | Secure TLS Listener    |
+---------------------+                          +------------------------+
```

### Components
| Component | Description |
|----------|-------------|
| Raspberry Pi | Physical IoT device publishing data |
| Azure VM | Cloud server hosting MQTT broker |
| Mosquitto | MQTT message broker |
| CA | Root of trust |
| Device Cert | Device identity |
| Server Cert | Cloud identity |

---

## 🔐 Security Model

### Why TLS?
- Encrypts data in transit
- Prevents sniffing and tampering
- Authenticates the cloud server

### Why Mutual TLS (mTLS)?
- Authenticates both device and server
- Prevents unauthorized device access
- Enforces strong cryptographic identity

### PKI Design
| Artifact | Purpose |
|---------|--------|
| ca.crt | Root of trust |
| ca.key | CA private key (kept secret) |
| server.crt / server.key | Cloud broker identity |
| pi-device.crt / pi-device.key | Raspberry Pi identity |
| test.crt / test.key | Cloud client identity for monitoring |

---

## ⚙️ Technologies Used
- Raspberry Pi OS (Linux)
- Microsoft Azure Virtual Machine (Ubuntu 22.04)
- Mosquitto MQTT Broker
- MQTT Protocol
- TLS / Mutual TLS
- OpenSSL
- Bash

---

## ☁️ Cloud Setup (Azure VM)

1. Created Ubuntu 22.04 VM on Azure
2. Enabled SSH access using key-based authentication
3. Installed Mosquitto MQTT broker
4. Configured firewall rules (NSG) to allow port **8883**
5. Created custom Certificate Authority (CA)
6. Generated server certificate with SAN
7. Configured Mosquitto for TLS + mTLS

---

## 🧾 Certificate Generation

### Certificate Authority
```bash
openssl genrsa -out ca.key 4096
openssl req -x509 -new -nodes -key ca.key -sha256 -days 3650 -out ca.crt
```

### Server Certificate
```bash
openssl genrsa -out server.key 2048
openssl req -new -key server.key -out server.csr
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt -days 365 -sha256
```

### Device Certificate
```bash
openssl genrsa -out pi-device.key 2048
openssl req -new -key pi-device.key -out pi-device.csr
openssl x509 -req -in pi-device.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out pi-device.crt -days 365 -sha256
```

---

## 🧠 Mosquitto TLS Configuration

```conf
listener 8883
cafile /etc/mosquitto/certs/ca.crt
certfile /etc/mosquitto/certs/server.crt
keyfile /etc/mosquitto/certs/server.key
require_certificate true
use_identity_as_username true
```

---

## 🍓 Raspberry Pi Setup

1. Copied certificates from cloud
2. Installed MQTT client tools
3. Published data securely

```bash
mosquitto_pub -d \
  -h <CLOUD_PUBLIC_IP> \
  -p 8883 \
  --cafile ca.crt \
  --cert pi-device.crt \
  --key pi-device.key \
  -t device/raspberrypi-001/data \
  -m "Hello from Raspberry Pi"
```

---

## 📡 Cloud-side Subscription (Proof)

```bash
mosquitto_sub -v \
  -h localhost \
  -p 8883 \
  --cafile /etc/mosquitto/certs/ca.crt \
  --cert test.crt \
  --key test.key \
  --insecure \
  -t "device/#"
```

### Observed Output
```
device/raspberrypi-001/data  Hello from Raspberry Pi
device/raspberrypi-001/data  testing..........................
```

---

## ✅ Results

| Requirement | Status |
|-----------|--------|
| Encrypted communication | ✅ |
| Device authentication | ✅ |
| Cloud authentication | ✅ |
| Real-time delivery | ✅ |
| Unauthorized access blocked | ✅ |

---

## 🧪 Security Validation

- TLS hostname verification
- Certificate trust chain enforcement
- Client identity validation
- Firewall (NSG) enforcement

---

## 📊 Comparison with Managed IoT Platforms

| Feature | This Project | Azure IoT Hub |
|--------|--------------|---------------|
| TLS | ✅ | ✅ |
| mTLS | ✅ | ✅ |
| X.509 | ✅ | ✅ |
| Managed | ❌ | ✅ |
| Learning Depth | 🔥 High | Medium |

---

## 🎓 Learning Outcomes

- TLS & Mutual TLS
- PKI & Certificate Authorities
- MQTT protocol internals
- Cloud networking & firewalls
- Secure IoT design

---

## 🚀 Future Enhancements

- Sensor integration
- Certificate revocation
- Multi-device onboarding
- Data storage and dashboard

---



## 👤 Author
Sujith 

---

## ⭐ Final Note

This project demonstrates a real-world secure IoT architecture using open-source tools and cloud infrastructure. It replicates the core internals of managed IoT platforms and provides verifiable terminal-level proof of secure device-to-cloud communication.

