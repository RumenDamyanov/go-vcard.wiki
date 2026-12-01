# ⚡ Quick Start

```go
card := vcard.New()
card.AddName("John", "Doe")
card.AddEmail("john.doe@example.com")
card.AddPhone("+1234567890")
card.AddAddress("123 Main St", "Anytown", "CA", "12345", "USA")

content, err := card.String()
if err != nil {
    log.Fatal(err)
}

err = card.SaveToFile("john_doe.vcf")
```

`String` returns the vCard text and an error. `SaveToFile` writes that text and returns an error. `New()` uses vCard 3.0.
