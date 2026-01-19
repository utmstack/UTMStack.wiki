# Welcome to the UTMStack & EventProcessor Wiki

EventProcessor is a high-performance security event processing and parsing engine. It uses a flexible, plugin-based architecture to collect, analyze, and transform security data from diverse sources.

This wiki provides a comprehensive guide for implementing rules, filters, and custom plugins.

## 📖 Documentation Table of Contents

### 🚀 Getting Started
- [Architecture Overview](Architecture-Overview) - How the system is built and integrated.
- [System Components](Components) - Core EventProcessor and UTMStack plugins.
- [Standard Event Schema](Standard-Event-Schema) - Comprehensive guide to the standard field mapping.
- [Development Workflow](Development-Workflow) - Steps to create new rules and filters.

### 🛠️ Configuration & Implementation
- [Implementing Rules](Implementing-Rules) - Creating analysis rules for threat detection.
- [Implementing Filters](Implementing-Filters) - Building parsing pipelines for data enrichment.
- [Filter Steps Reference](Filter-Steps-Reference) - Detailed guide for all available parsing steps (JSON, Grok, etc.).
- [CEL Overloads](CEL-Overloads) - Functional overloads for advanced expression language.
- [Advanced Features](Advanced-Features) - Nested correlation and multi-stage pipelines.
- [Real-World Examples](Real-World-Examples) - Practical attack detection configurations.

### 🏗️ Operations & Integration
- [Integration Guide](Integration-Guide) - Connecting with TI platforms, Slack, JIRA, and more.
- [Performance & Troubleshooting](Performance-&-Troubleshooting) - Optimization tips and debugging common issues.
- [Scaling & Maintenance](Scaling-and-Maintenance) - How to grow the system and handle upgrades.

### 💻 Developer Resources
- [Playground](Playground) - Testing rules and filters in an isolated environment.
- [Custom Plugin Development](Custom-Plugin-Development) - Building your own Go-based plugins.
- [Best Practices](Best-Practices) - Guidelines for high-quality detection logic.
- [Community Resources](Community-Resources) - Getting help and contributing.

---
*For general end-user documentation, please visit our [Official Documentation](https://documentation.utmstack.com/)*
