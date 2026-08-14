# MikroBill

### Free MikroTik HotSpot Billing System

**MikroBill** is a free, lightweight Wi-Fi HotSpot billing solution built for **MikroTik RouterOS**.

It is designed for small ISPs, Wi-Fi businesses, hostels, apartments, cyber cafés, schools, campuses, community networks, and anyone who wants to provide paid Internet access using a MikroTik router.

MikroBill combines a **MikroTik HotSpot captive portal**, Internet packages, customer authentication, and payment integration into a simple billing experience.

---

## 🌐 Official Website & Complete Documentation

> ### **All setup instructions are available on the MikroBill website.**

**Website:**
https://mikrobill.netlify.app/

The website contains the complete installation guide, including:

* Step-by-step MikroTik configuration
* Router preparation
* Internet configuration
* DHCP configuration
* DNS configuration
* NAT configuration
* MikroTik HotSpot setup
* MikroBill captive portal installation
* Internet package configuration
* Payment configuration
* Walled Garden configuration
* Testing
* Troubleshooting
* Screenshots
* Copy-and-paste RouterOS commands
* Video tutorials

### 🚀 Start Here

**https://mikrobill.netlify.app/**

---

## 📺 Video Tutorials

MikroBill provides **YouTube video tutorials directly inside the documentation website**.

Each major installation stage can be accompanied by a video showing the actual configuration process.

The videos cover topics such as:

* Preparing a MikroTik router
* Configuring the HotSpot
* Installing the MikroBill portal
* Creating Internet packages
* Configuring payment integration
* Testing customer login
* Troubleshooting common problems

**Watch the tutorials through the official website:**

https://mikrobill.netlify.app/

---

# What Is MikroBill?

MikroBill turns a MikroTik HotSpot network into a simple Internet billing platform.

A typical customer experience looks like this:

```text
                    CUSTOMER
                        │
                        ▼
                 Connect to Wi-Fi
                        │
                        ▼
                MikroTik HotSpot
                        │
                        ▼
              MikroBill Captive Portal
                        │
                        ▼
                View Internet Packages
                        │
                        ▼
                 Select a Package
                        │
                        ▼
                      Payment
                        │
                        ▼
               Payment Confirmation
                        │
                        ▼
             HotSpot Account Activated
                        │
                        ▼
                      Login
                        │
                        ▼
                  Internet Access
```

The MikroTik router remains responsible for HotSpot authentication and controlling access to the network, while MikroBill provides the user-facing billing experience.

---

# ✨ Features

## MikroTik HotSpot

* Custom captive portal
* MikroTik HotSpot authentication
* Custom login interface
* Internet packages
* User profiles
* Session time limits
* Bandwidth limits
* Walled Garden support
* RouterOS integration

## 💳 Billing

MikroBill supports time-based Internet packages.

Package duration and pricing can be customized according to your network.

Examples:

* 1 hour
* 2 hours
* 5 hours
* 7 hours
* 12 hours
* 24 hours
* 2 days
* 3 days
* Weekly
* Monthly

## 💰 Payment Integration

MikroBill is designed to support payment gateway integration.

Supported or planned integrations may include:

* **PayHero**
* **Paystack**
* **Flutterwave**

Payment availability and API requirements depend on the payment provider.

For automatic payment processing, private API credentials should be handled securely through an appropriate backend or serverless environment.

---

# 📦 Example Packages

The following are example packages and are **not fixed MikroBill prices**.

| Package  | Duration | Example Price |
| -------- | -------: | ------------: |
| 1 Hour   |   1 hour |        KSh 10 |
| 2 Hours  |  2 hours |        KSh 15 |
| 5 Hours  |  5 hours |        KSh 20 |
| 7 Hours  |  7 hours |        KSh 30 |
| 12 Hours | 12 hours |        KSh 45 |
| 24 Hours | 24 hours |        KSh 30 |
| 2 Days   |   2 days |        KSh 90 |
| 3 Days   |   3 days |       KSh 125 |
| Weekly   |   7 days |       KSh 210 |
| Monthly  |  30 days |       KSh 750 |

You can configure your own pricing and package durations.

---

# 🛠️ Requirements

Before installing MikroBill, you should have:

* A MikroTik router
* RouterOS
* A working Internet connection
* A Wi-Fi access point or MikroTik wireless interface
* Basic knowledge of MikroTik RouterOS
* WinBox, WebFig, or another RouterOS management method
* A computer or smartphone for configuration

For automated payments, you will also need an account with the payment provider you choose.

---

# 🚀 Installation

MikroBill is designed to be easy to install.

The complete installation is **not duplicated inside this repository**.

Instead, the official website provides the complete guided installation.

The general process is:

```text
01  Backup MikroTik
        ↓
02  Configure Internet
        ↓
03  Configure LAN / Bridge
        ↓
04  Configure DHCP
        ↓
05  Configure DNS
        ↓
06  Configure NAT
        ↓
07  Configure MikroTik HotSpot
        ↓
08  Install MikroBill Captive Portal
        ↓
09  Configure Internet Packages
        ↓
10  Configure Payment Integration
        ↓
11  Configure Walled Garden
        ↓
12  Test Customer Connection
```

### Start the Installation

👉 **https://mikrobill.netlify.app/**

The website provides the instructions for each step together with the required commands, explanations, screenshots, and video tutorials.

---

# 🏗️ Architecture

MikroBill is built around the MikroTik HotSpot architecture.

```text
                         INTERNET
                            │
                            ▼
                   ┌─────────────────┐
                   │     MikroTik    │
                   │      Router     │
                   └────────┬────────┘
                            │
                            ▼
                     MikroTik HotSpot
                            │
                            ▼
                  ┌───────────────────┐
                  │ MikroBill Portal  │
                  └─────────┬─────────┘
                            │
                            ▼
                     Customer selects
                        a package
                            │
                            ▼
                         Payment
                            │
                            ▼
                    Payment Provider
                            │
                            ▼
                    Payment Verified
                            │
                            ▼
                    HotSpot Account
                            │
                            ▼
                       Customer
                            │
                            ▼
                       INTERNET
```

MikroTik handles the network access and HotSpot authentication, while MikroBill provides the billing and customer-facing experience.

---

# 🔐 Security

Security is important when deploying any billing system.

**Never publish sensitive credentials.**

Do not expose or commit:

```text
RouterOS passwords
RouterOS API credentials
Payment API secret keys
Database credentials
Private keys
JWT secrets
Environment variables containing secrets
```

Router management services and APIs should not be unnecessarily exposed to the public Internet.

Payment credentials should be handled by a secure backend or serverless environment rather than being placed inside public browser JavaScript.

Always create a backup of your MikroTik configuration before making major changes.

---

# 🎯 Who Is MikroBill For?

MikroBill is intended for:

* Small ISPs
* Community Wi-Fi networks
* Hostels
* Apartments
* Cyber cafés
* Schools
* Campuses
* Shops
* Restaurants
* Offices
* Events
* Public Wi-Fi operators
* Home-based Internet businesses

---

# 🗺️ Roadmap

## Current

* [x] MikroTik HotSpot support
* [x] Captive portal
* [x] Internet packages
* [x] Customer authentication
* [x] Custom HotSpot interface
* [x] Walled Garden support
* [x] Online documentation
* [x] Video tutorials

## Planned

* [ ] More payment integrations
* [ ] Automated payment verification
* [ ] Customer dashboard
* [ ] Transaction history
* [ ] Revenue analytics
* [ ] SMS notifications
* [ ] Multi-router management
* [ ] Remote router monitoring
* [ ] Advanced administrator dashboard

---

# 🤝 Contributions

MikroBill is intended to grow through community feedback and contributions.

Ideas, bug reports, improvements, tutorials, integrations, and feature requests are welcome.

If you find a problem, please provide:

* MikroTik model
* RouterOS version
* MikroBill version
* Description of the problem
* Steps to reproduce the issue
* Relevant error messages
* Screenshots where useful

**Never include passwords, API keys, or other sensitive credentials in an issue.**

---

# 📄 License

MikroBill is released under the **MIT License**.

You are free to use, modify, and distribute the project according to the terms of the license.

---

# ⚠️ Disclaimer

MikroBill is provided as an open-source project.

You are responsible for:

* Your MikroTik configuration
* Your Internet service
* Your payment provider account
* Customer data
* Network security
* Router security
* Payment configuration
* Compliance with applicable laws and regulations

Always back up your MikroTik router before making configuration changes.

---

# MikroBill

### Free MikroTik HotSpot Billing

**Website & Complete Setup Guide**

🌐 **https://mikrobill.netlify.app/**

Built to make MikroTik Wi-Fi billing **simple, accessible, and affordable.**

⭐ Star the repository if MikroBill is useful to you.

🐛 Report issues through GitHub.

💡 Suggest improvements and new features.

🤝 Contributions are welcome.
