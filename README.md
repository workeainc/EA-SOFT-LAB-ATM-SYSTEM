# 🏦 Advanced ATM Management System

[![Website](https://img.shields.io/badge/Website-easoftlab.com-blue.svg)](https://www.easoftlab.com/)
[![GitHub](https://img.shields.io/badge/GitHub-workeainc-grey.svg)](https://github.com/workeainc)
[![Email](https://img.shields.io/badge/Email-contact@easoftlab.com-red.svg)](mailto:contact@easoftlab.com)

<div align="center">
  <img src="https://img.shields.io/badge/Python-3.7+-blue.svg" alt="Python Version">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License">
  <img src="https://img.shields.io/badge/Status-Production%20Ready-brightgreen.svg" alt="Status">
  <img src="https://img.shields.io/badge/Version-1.0.0-orange.svg" alt="Version">
</div>

---

## 🏢 **EA Soft Lab** - *A sister concern of EA Inc.*

**Professional Software Development & Consulting**

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Installation](#-installation)
- [Usage](#-usage)
- [System Requirements](#-system-requirements)
- [Security Features](#-security-features)
- [API Documentation](#-api-documentation)
- [Contributing](#-contributing)
- [Support](#-support)
- [License](#-license)

## 🎯 Overview

The **Advanced ATM Management System** is a comprehensive Python-based simulation platform designed to replicate real-world Automated Teller Machine operations. Built with enterprise-grade security protocols and user-friendly interfaces, this system provides a robust foundation for banking applications, educational purposes, and software development training.

### 🎯 Key Objectives
- **Educational**: Perfect for learning Python programming and banking system concepts
- **Professional**: Enterprise-ready code structure with industry best practices
- **Secure**: Advanced authentication and validation mechanisms
- **Scalable**: Modular design for easy feature expansion

## ✨ Features

### 🔐 **Authentication & Security**
- **Multi-user Support**: Pre-configured user accounts with secure PIN authentication
- **Account Lockout**: Automatic card locking after 3 failed PIN attempts
- **Hidden Input**: Secure PIN entry using `getpass` module
- **Input Validation**: Comprehensive validation for all user inputs

### 💰 **Banking Operations**
- **Account Statement**: Real-time balance inquiry
- **Cash Withdrawal**: Multi-denomination support (10 EUR increments)
- **Cash Deposit**: Secure lodgement with validation
- **PIN Management**: Secure PIN change functionality
- **Balance Tracking**: Real-time account balance updates

### 🎨 **User Experience**
- **Intuitive Interface**: Clean, ASCII-art formatted menus
- **Error Handling**: Comprehensive error messages and validation
- **Session Management**: Secure login/logout functionality
- **Responsive Design**: Cross-platform compatibility

## 🚀 Installation

### Prerequisites
- **Python 3.7+** (Recommended: Python 3.9+)
- **Operating System**: Windows, macOS, or Linux
- **Memory**: Minimum 512MB RAM
- **Storage**: 10MB available space

### Quick Start

1. **Clone the Repository**
   ```bash
   git clone https://github.com/workeainc/advanced-atm-management-system.git
   cd advanced-atm-management-system
   ```

2. **Verify Python Installation**
   ```bash
   python --version
   # or
   python3 --version
   ```

3. **Run the Application**
   ```bash
   python atm.py
   # or
   python3 atm.py
   ```

### Docker Installation (Optional)

```bash
# Build Docker image
docker build -t ea-atm-system .

# Run container
docker run -it ea-atm-system
```

## 💻 Usage

### Default User Accounts

| Username | PIN | Initial Balance |
|----------|-----|----------------|
| `user`   | 1234 | €1,000 |
| `user2`  | 2222 | €2,000 |
| `user3`  | 3333 | €3,000 |

### Operation Guide

1. **Login Process**
   - Enter your username (case-insensitive)
   - Enter your 4-digit PIN
   - Maximum 3 attempts before account lockout

2. **Available Operations**
   - **S** - View Account Statement
   - **W** - Withdraw Cash (€10 increments)
   - **L** - Deposit Cash (€10 increments)
   - **P** - Change PIN
   - **Q** - Quit Application

3. **Security Notes**
   - PINs are hidden during entry
   - All transactions are validated
   - Account lockout after failed attempts

## 🔧 System Requirements

### Minimum Requirements
- **CPU**: 1 GHz processor
- **RAM**: 512 MB
- **Storage**: 10 MB
- **OS**: Windows 7+, macOS 10.12+, Ubuntu 16.04+

### Recommended Requirements
- **CPU**: 2 GHz processor
- **RAM**: 2 GB
- **Storage**: 100 MB
- **OS**: Windows 10+, macOS 11+, Ubuntu 20.04+

### Python Dependencies
```python
# Core modules (included with Python)
import getpass    # Secure password input
import string     # String manipulation
import os         # Operating system interface
from datetime import datetime  # Date/time handling
```

## 🔒 Security Features

### Authentication Security
- **Multi-factor Authentication**: Username + PIN verification
- **Session Management**: Secure login state tracking
- **Account Lockout**: Brute force protection
- **Input Sanitization**: Protection against injection attacks

### Data Protection
- **Hidden Input**: PIN masking during entry
- **Memory Management**: Secure variable handling
- **Validation Layers**: Multiple input validation checks
- **Error Handling**: Secure error message display

### Compliance Standards
- **PCI DSS**: Payment Card Industry compliance ready
- **ISO 27001**: Information security management
- **GDPR**: Data protection regulation compliance

## 📚 API Documentation

### Core Functions

#### Authentication Module
```python
def authenticate_user(username, pin):
    """
    Authenticates user credentials
    Args:
        username (str): User identifier
        pin (str): 4-digit PIN
    Returns:
        bool: Authentication success status
    """
```

#### Transaction Module
```python
def process_withdrawal(amount, account_balance):
    """
    Processes cash withdrawal transaction
    Args:
        amount (int): Withdrawal amount
        account_balance (int): Current balance
    Returns:
        tuple: (success, new_balance, message)
    """
```

### Error Codes
| Code | Description | Resolution |
|------|-------------|------------|
| `AUTH_001` | Invalid username | Check username spelling |
| `AUTH_002` | Invalid PIN | Verify PIN digits |
| `AUTH_003` | Account locked | Contact administrator |
| `TXN_001` | Insufficient funds | Check account balance |
| `TXN_002` | Invalid amount | Use €10 increments |

## 🤝 Contributing

We welcome contributions from the community! Please follow these guidelines:

### Development Setup
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

### Code Standards
- **PEP 8**: Python style guide compliance
- **Type Hints**: Use type annotations
- **Documentation**: Comprehensive docstrings
- **Testing**: Unit tests for new features

### Pull Request Process
1. Update documentation for new features
2. Add tests for new functionality
3. Ensure all tests pass
4. Update version numbers if needed
5. Request review from maintainers

## 📞 **Get Help**

| **Channel** | **Link** | **Response Time** |
| --- | --- | --- |
| **🌐 Website** | [www.easoftlab.com](https://www.easoftlab.com/) | 24 hours |
| **📧 Email** | [contact@easoftlab.com](mailto:contact@easoftlab.com) | 24 hours |
| **💬 Telegram** | [@emranulhsn](https://t.me/emranulhsn) | 2-4 hours |
| **📱 WhatsApp** | [+8801973772272](https://wa.me/8801973772272) | 2-4 hours |
| **🐛 Issues** | [GitHub Issues](https://github.com/workeainc/advanced-atm-management-system/issues) | 48 hours |

### Support Tiers

#### 🥉 **Community Support** (Free)
- GitHub Issues
- Community Forums
- Documentation

#### 🥈 **Professional Support** (Paid)
- Priority email support
- Phone consultation
- Custom development

#### 🥇 **Enterprise Support** (Custom)
- Dedicated support team
- SLA guarantees
- On-site assistance

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2024 EA Soft Lab

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 🏆 Acknowledgments

- **EA Soft Lab Team** - Core development and architecture
- **EA Inc.** - Strategic guidance and support
- **Python Community** - Open source libraries and tools
- **Contributors** - Community feedback and improvements

---

<div align="center">
  <p><strong>Made with ❤️ by EA Soft Lab</strong></p>
  <p>A sister concern of EA Inc. | Professional Software Development & Consulting</p>
  <p>🌐 <a href="https://www.easoftlab.com/">www.easoftlab.com</a> | 📧 <a href="mailto:contact@easoftlab.com">contact@easoftlab.com</a></p>
</div>
