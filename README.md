# Infrastructure Automation Testing Suite

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Terraform](https://img.shields.io/badge/Terraform-1.0+-purple.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

Comprehensive testing framework for infrastructure automation, including infrastructure validation, Terraform IaC validation, and compliance checks across multiple environments.

## 🎯 Features

- ✅ **Infrastructure Validation** - HTTP/HTTPS, SSL certificates, APIs
- ✅ **Terraform Validation** - IaC syntax and best practices
- ✅ **Multi-Environment Testing** - OpenCart, PetStore, Banking
- ✅ **Security Checks** - HTTPS, security headers, SSL certs
- ✅ **CI/CD Integration** - GitHub Actions pipeline
- ✅ **Comprehensive Logging** - Python logging

## 🏗️ Project Structure

```
infrastructure-automation-testing/
├── tests/
│   └── infrastructure_tests.py
├── terraform/
│   ├── main.tf
│   └── variables.tf
├── scripts/
├── requirements.txt
└── README.md
```

## 🚀 Quick Start

```bash
# Clone repository
git clone https://github.com/mounikapapani1201/infrastructure-automation-testing.git
cd infrastructure-automation-testing

# Install dependencies
pip install -r requirements.txt

# Run infrastructure tests
python -m pytest tests/infrastructure_tests.py -v

# Validate Terraform
terraform -chdir=terraform/ validate
terraform -chdir=terraform/ fmt -check
```

## 📊 Test Coverage

**OpenCart E-commerce Infrastructure:**
- HTTPS availability
- SSL certificate validation

**PetStore API Infrastructure:**
- API endpoint accessibility
- CORS header configuration

**Financial Services Infrastructure:**
- Security headers
- Authentication requirements

**Cross-Environment:**
- HTTPS compliance
- General infrastructure health

## 🛠️ Technologies

- Python 3.9+
- Terraform 1.0+
- AWS CLI
- curl/openssl

## 📈 Running Tests

```bash
# Run all infrastructure tests
python -m pytest tests/ -v

# Run specific test class
python -m pytest tests/infrastructure_tests.py::OpenCartInfrastructureTests -v

# Run with verbose output
python -m pytest tests/ -v -s
```

## 🔧 Terraform

```bash
# Initialize Terraform
terraform -chdir=terraform/ init

# Validate configuration
terraform -chdir=terraform/ validate

# Format check
terraform -chdir=terraform/ fmt -check

# Plan deployment
terraform -chdir=terraform/ plan
```

## 📄 License

MIT License

## 👤 Author

Mounika Papani  
Senior QA Automation Engineer | Infrastructure Testing

---

**⭐ Star this repository if helpful!**
