# Nexa IoT System

[![Version](https://img.shields.io/badge/version-1.0.0--beta-blue.svg)](https://github.com/xiaobocm/nexa-iot)
[![Release](https://img.shields.io/badge/release-2027.08-orange.svg)](https://github.com/xiaobocm/nexa-iot/releases)
[![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?logo=php&logoColor=white)](https://php.net)
[![Go](https://img.shields.io/badge/Go-1.21+-00ADD8?logo=go&logoColor=white)](https://golang.org)
[![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?logo=mysql&logoColor=white)](https://mysql.com)
[![Discord](https://img.shields.io/badge/Discord-xiaobocm-5865F2?logo=discord&logoColor=white)](https://discord.gg/)
[![License](https://img.shields.io/badge/license-Proprietary-red.svg)]()

> **Next-Generation IoT Management Platform** — Seamless device control across Mesh, LoRa, and Wi-Fi networks.

---

## 🚀 Overview

**Nexa IoT System** is a modern, high-performance IoT management solution built for scalability and ease of use. Whether you're managing a smart home, industrial sensors, or a city-wide deployment, Nexa provides a unified interface to monitor and control your devices in real time.

---

## ✨ Features

- 🌐 **Multi-Protocol Support** — Mesh, LoRa, Wi-Fi, and more
- 📱 **Cross-Platform** — Web dashboard + Mobile App (iOS/Android)
- 🌍 **Multi-Language** — English, 中文, 日本語, 한국어
- 🎨 **Graphical Interface** — Intuitive drag-and-drop dashboard
- ⚡ **High Performance** — Go backend for high-concurrency command processing
- 🗄️ **Reliable Storage** — MySQL database for structured data

---

## 🛠 Tech Stack

| Layer        | Technology                       |
|--------------|----------------------------------|
| **Frontend** | PHP 8.2+                         |
| **Backend**  | Go 1.21+                         |
| **Database** | MySQL 8.0+                       |
| **Protocols**| Mesh, LoRa, Wi-Fi                |
| **Platforms**| Web, iOS, Android                |

---

## 👨‍💻 Team

| Role               | Name      |
|--------------------|-----------|
| Lead Developer     | Xiaobocm  |
| UI/UX Designer     | HASU      |
| UI/UX Designer     | yoyo      |

---

## 📅 Release Timeline

- **Expected Release**: August 2027
- **Status**: 🚧 In Development

---

## 📦 Distribution

### 🇨🇳 China Mainland
- **Distributor**: Xiaobocm (Individual)
- **Discord**: `xiaobocm`
- **Email**: `xiaobocm@88.com`

### 🌍 Global
- **Distributor**: None at this time
- **Interested?** Contact Xiaobocm to become a global distributor.

---

## 🧩 Getting Started

```bash
# Clone the repository
git clone https://github.com/xiaobocm/nexa-iot.git

# Backend (Go)
cd nexa-iot/backend
go mod download
go run main.go

# Frontend (PHP)
cd ../frontend
# Configure your web server (Apache/Nginx) to serve this directory
# Update database credentials in config.php
