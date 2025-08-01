# Quick Start Guide

This guide will help you get up and running with go-vcard in just a few minutes.

## Installation

```bash
go get github.com/rumendamyanov/go-vcard
```

## Basic Usage

### Create Your First vCard

```go
package main

import (
    "fmt"
    "github.com/rumendamyanov/go-vcard"
)

func main() {
    // Create a new vCard
    card := vcard.New()

    // Add basic information
    card.AddName("John", "Doe")
    card.AddEmail("john.doe@example.com")
    card.AddPhone("+1234567890")

    // Generate vCard content
    content, err := card.String()
    if err != nil {
        panic(err)
    }

    fmt.Println(content)
}
```

### Save to File

```go
card := vcard.New()
card.AddName("Jane", "Smith")
card.AddEmail("jane@example.com")

// Save directly to file
err := card.SaveToFile("contact.vcf")
if err != nil {
    panic(err)
}
```

### HTTP Response Example

```go
func vcardHandler(w http.ResponseWriter, r *http.Request) {
    card := vcard.New()
    card.AddName("Contact", "Person")
    card.AddEmail("contact@company.com")

    content, _ := card.String()

    w.Header().Set("Content-Type", "text/vcard")
    w.Header().Set("Content-Disposition", "attachment; filename=\"contact.vcf\"")
    w.Write([]byte(content))
}
```

## Common Properties

### Essential Contact Information

```go
card := vcard.New()

// Name (required)
card.AddName("First", "Last")

// Email addresses
card.AddEmail("work@company.com")
card.AddEmail("personal@gmail.com", vcard.EmailHome)

// Phone numbers
card.AddPhone("+1-555-123-4567", vcard.PhoneWork)
card.AddPhone("+1-555-987-6543", vcard.PhoneHome)

// Address
card.AddAddress(
    "123 Main Street",  // Street
    "",                 // Extended address
    "Anytown",         // City
    "CA",              // State/Province
    "12345",           // Postal code
    "USA",             // Country
)

// Organization
card.AddOrganization("Company Name")
card.AddTitle("Job Title")
```

## vCard Versions

```go
// Default is vCard 3.0
card := vcard.New()

// Or explicitly set version
card.SetVersion(vcard.Version30) // vCard 3.0
card.SetVersion(vcard.Version40) // vCard 4.0
```

## Next Steps

- [Basic Usage](Basic-Usage) - Learn all the core features
- [Advanced Usage](Advanced-Usage) - Explore advanced functionality
- [Framework Integration](Framework-Integration) - Use with web frameworks
- [Best Practices](Best-Practices) - Tips for production use

## Need Help?

- Check the [README](../blob/master/README.md) for more examples
- Browse the [API documentation](https://pkg.go.dev/github.com/rumendamyanov/go-vcard)
- Open an [issue](https://github.com/rumendamyanov/go-vcard/issues) if you find a bug
