# go-vcard Wiki

Welcome to the comprehensive documentation for **go-vcard**, a powerful and framework-agnostic Go module for generating vCard files (.vcf) compatible with all major contact managers.

[![CI](https://github.com/rumendamyanov/go-vcard/actions/workflows/ci.yml/badge.svg)](https://github.com/rumendamyanov/go-vcard/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/rumendamyanov/go-vcard/branch/master/graph/badge.svg)](https://codecov.io/gh/rumendamyanov/go-vcard)
[![Go Report Card](https://goreportcard.com/badge/github.com/rumendamyanov/go-vcard)](https://goreportcard.com/report/github.com/rumendamyanov/go-vcard)
[![Go Reference](https://pkg.go.dev/badge/github.com/rumendamyanov/go-vcard.svg)](https://pkg.go.dev/github.com/rumendamyanov/go-vcard)

## 🚀 Getting Started

| Guide | Description | Perfect For |
|-------|-------------|-------------|
| **[Quick Start](Quick-Start)** | Get up and running in 5 minutes | First-time users |
| **[Basic Usage](Basic-Usage)** | Core features and common patterns | Learning the fundamentals |
| **[Framework Integration](Framework-Integration)** | Web framework adapters and examples | Building web applications |
| **[Troubleshooting](Troubleshooting)** | Common issues and solutions | When you need help |

## 📚 Documentation Sections

### Core Documentation

- **[Quick Start Guide](Quick-Start)** - Installation and your first vCard
- **[Basic Usage](Basic-Usage)** - Complete guide to core functionality
- **[Advanced Usage](Advanced-Usage)** - Custom properties, versioning, and advanced features
- **[Best Practices](Best-Practices)** - Performance, security, and production guidelines
- **[Troubleshooting](Troubleshooting)** - Common issues, solutions, and FAQ

### Framework Integration

- **[Framework Integration](Framework-Integration)** - Complete guide to web framework adapters
  - Standard net/http handlers
  - Gin middleware and examples
  - Echo framework integration
  - Fiber framework support
  - Chi router compatibility

## 🌟 Key Features

### ✅ Framework Support

- **Gin** - Popular HTTP web framework
- **Echo** - High performance, extensible web framework
- **Fiber** - Express-inspired web framework built on Fasthttp
- **Chi** - Lightweight, idiomatic router for Go HTTP services
- **Standard net/http** - Built-in Go HTTP package

### ✅ vCard Standards

- **vCard 3.0** - Widely supported standard (default)
- **vCard 4.0** - Modern standard with enhanced features
- **Full compatibility** - Works with iOS, Android, Gmail, Outlook, iCloud

### ✅ Rich Content Support

- **Names** - First, last, middle, prefix, suffix
- **Contact Info** - Multiple emails, phones with types
- **Addresses** - Work, home with full geographic data
- **Organizations** - Company, department, title, role
- **Media** - Photos from URLs or files
- **Metadata** - Birthdays, anniversaries, notes, custom properties

## 📖 Quick Examples

### Simple vCard Generation

```go
card := vcard.New()
card.AddName("John", "Doe")
card.AddEmail("john@example.com")
card.AddPhone("+1234567890")

content, _ := card.String()
// Save to file or return as HTTP response
```

### Web Framework Integration

```go
// Gin
app.GET("/contact", gin_adapter.VCard(func(c *gin.Context) *vcard.VCard {
    return createContactCard(c.Param("id"))
}))

// Echo
e.GET("/contact", echo_adapter.VCard(func(c echo.Context) *vcard.VCard {
    return createContactCard(c.Param("id"))
}))
```

## 🎯 Choose Your Path

### 👤 **New to go-vcard?**

Start with **[Quick Start](Quick-Start)** → **[Basic Usage](Basic-Usage)**

### 🌐 **Building a web application?**

Go to **[Framework Integration](Framework-Integration)**

### ⚡ **Need advanced features?**

Check **[Advanced Usage](Advanced-Usage)** → **[Best Practices](Best-Practices)**

### 🔧 **Contributing or development?**

See our [Contributing Guide](https://github.com/RumenDamyanov/go-vcard/blob/master/CONTRIBUTING.md)

## 📦 Installation

```bash
go get github.com/rumendamyanov/go-vcard
```

### Framework Adapters (Optional)

```bash
# For specific frameworks
go get github.com/rumendamyanov/go-vcard/adapters/gin
go get github.com/rumendamyanov/go-vcard/adapters/echo
go get github.com/rumendamyanov/go-vcard/adapters/fiber
go get github.com/rumendamyanov/go-vcard/adapters/chi
```

## 🏗️ Project Structure

```text
go-vcard/
├── 📁 adapters/          # Framework-specific adapters
│   ├── gin/             # Gin framework adapter
│   ├── echo/            # Echo framework adapter
│   ├── fiber/           # Fiber framework adapter
│   └── chi/             # Chi framework adapter
├── 📁 examples/          # Working example applications
│   ├── gin-adapter/     # Complete Gin app example
│   ├── echo-adapter/    # Complete Echo app example
│   ├── fiber-adapter/   # Complete Fiber app example
│   └── chi-adapter/     # Complete Chi app example
├── 📁 wiki/             # This documentation
└── 📄 Core files        # Main vCard generation logic
```

## 🧪 Quality & Testing

- **92.8% Test Coverage** - Comprehensive test suite
- **CI/CD Pipeline** - Automated testing and quality checks
- **Production Ready** - Used in real-world applications
- **Go 1.22+** - Modern Go version support
- **Type Safe** - Full type safety with no runtime surprises

## 💡 Need Help?

- 📖 **Documentation**: Start with the guides above
- � **Troubleshooting**: [Common issues and solutions](Troubleshooting)
- �🐛 **Issues**: [GitHub Issues](https://github.com/RumenDamyanov/go-vcard/issues)
- 💬 **Discussions**: [GitHub Discussions](https://github.com/RumenDamyanov/go-vcard/discussions)
- 📧 **Contact**: See [CONTRIBUTING.md](https://github.com/RumenDamyanov/go-vcard/blob/master/CONTRIBUTING.md)

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](https://github.com/RumenDamyanov/go-vcard/blob/master/CONTRIBUTING.md) for details.

---

**Ready to get started?** Begin with the **[Quick Start Guide](Quick-Start)** 🚀

