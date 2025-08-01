# Basic Usage

This guide covers the core functionality of go-vcard and how to use all the basic features.

## Creating vCards

### Initialize a New vCard

```go
import "github.com/rumendamyanov/go-vcard"

// Create a new vCard instance
card := vcard.New()

// Or with a specific version
card := vcard.NewWithVersion(vcard.Version40)
```

## Adding Contact Information

### Names

```go
// Basic name
card.AddName("John", "Doe")

// Full name with all components
card.AddName("John", "Doe").
    AddMiddleName("William").
    AddPrefix("Dr.").
    AddSuffix("Jr.")

// Or using the name structure
card.SetName(vcard.Name{
    First:  "John",
    Last:   "Doe",
    Middle: "William",
    Prefix: "Dr.",
    Suffix: "Jr.",
})
```

### Email Addresses

```go
// Simple email
card.AddEmail("john@example.com")

// Email with type
card.AddEmail("work@company.com", vcard.EmailWork)
card.AddEmail("personal@gmail.com", vcard.EmailHome)

// Multiple emails
card.AddEmail("john@work.com", vcard.EmailWork).
    AddEmail("john@personal.com", vcard.EmailHome).
    AddEmail("john@mobile.com", vcard.EmailMobile)
```

Available email types:
- `vcard.EmailWork` - Work email
- `vcard.EmailHome` - Personal email
- `vcard.EmailMobile` - Mobile email
- `vcard.EmailInternet` - Internet email (default)

### Phone Numbers

```go
// Simple phone
card.AddPhone("+1234567890")

// Phone with type
card.AddPhone("+1-555-123-4567", vcard.PhoneWork)
card.AddPhone("+1-555-987-6543", vcard.PhoneHome)
card.AddPhone("+1-555-555-5555", vcard.PhoneMobile)

// International format
card.AddPhone("+44 20 7946 0958", vcard.PhoneWork)
```

Available phone types:
- `vcard.PhoneWork` - Work phone
- `vcard.PhoneHome` - Home phone
- `vcard.PhoneMobile` - Mobile phone
- `vcard.PhoneFax` - Fax number
- `vcard.PhoneVoice` - Voice phone (default)

### Addresses

```go
// Simple address
card.AddAddress("123 Main St", "Anytown", "CA", "12345", "USA")

// Address with extended information
card.AddAddress(
    "123 Business Avenue",  // Street address
    "Suite 200",           // Extended address (apartment, suite, etc.)
    "Business City",       // City
    "California",          // State/Province
    "90210",              // Postal code
    "United States",       // Country
    vcard.AddressWork,     // Type
)

// Multiple addresses
card.AddAddress("123 Work St", "Work City", "CA", "12345", "USA", vcard.AddressWork).
    AddAddress("456 Home Ave", "Home City", "NY", "67890", "USA", vcard.AddressHome)
```

Available address types:
- `vcard.AddressWork` - Work address
- `vcard.AddressHome` - Home address
- `vcard.AddressPostal` - Postal address

### Organization Information

```go
// Organization name
card.AddOrganization("Acme Corporation")

// Job title
card.AddTitle("Senior Software Engineer")

// Role/position
card.AddRole("Backend Developer")

// Department
card.AddDepartment("Engineering")

// All together
card.AddOrganization("Tech Corp Inc.").
    AddTitle("Lead Developer").
    AddRole("Team Lead").
    AddDepartment("Product Engineering")
```

### URLs and Social Media

```go
// Website
card.AddURL("https://johndoe.dev")

// Work website
card.AddURL("https://company.com", vcard.URLWork)

// Social media
card.AddURL("https://linkedin.com/in/johndoe", vcard.URLSocial)
card.AddURL("https://twitter.com/johndoe", vcard.URLSocial)
card.AddURL("https://github.com/johndoe", vcard.URLSocial)
```

Available URL types:
- `vcard.URLWork` - Work-related URL
- `vcard.URLHome` - Personal URL
- `vcard.URLSocial` - Social media URL

### Photos

```go
// Photo from URL
card.AddPhoto("https://example.com/profile.jpg")

// Base64 encoded photo
photoData := "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEAYABgAAD..."
card.AddPhoto(photoData)

// Local file path (will be base64 encoded)
card.AddPhotoFromFile("path/to/photo.jpg")
```

### Notes and Additional Information

```go
// Add a note
card.AddNote("Met at tech conference 2024")

// Birthday
birthday := time.Date(1990, 5, 15, 0, 0, 0, 0, time.UTC)
card.AddBirthday(birthday)

// Anniversary
anniversary := time.Date(2020, 6, 1, 0, 0, 0, 0, time.UTC)
card.AddAnniversary(anniversary)
```

## Output Formats

### Generate vCard String

```go
content, err := card.String()
if err != nil {
    // Handle error
}
fmt.Println(content)
```

### Save to File

```go
// Save with automatic .vcf extension
err := card.SaveToFile("contact.vcf")

// Save with custom filename
err := card.SaveToFile("john_doe_contact.vcf")
```

### Get Raw Bytes

```go
data, err := card.Bytes()
if err != nil {
    // Handle error
}
// Use data as []byte
```

## Validation

```go
// Validate vCard before generating
if err := card.Validate(); err != nil {
    fmt.Printf("vCard validation failed: %v\n", err)
}

// Check if vCard has required fields
if !card.IsValid() {
    fmt.Println("vCard is missing required fields")
}
```

## Method Chaining

Most methods support chaining for fluent API usage:

```go
card := vcard.New().
    AddName("John", "Doe").
    AddEmail("john@work.com", vcard.EmailWork).
    AddEmail("john@home.com", vcard.EmailHome).
    AddPhone("+1234567890", vcard.PhoneWork).
    AddAddress("123 Main St", "City", "State", "12345", "Country").
    AddOrganization("Company").
    AddTitle("Developer").
    AddURL("https://johndoe.dev")
```

## Error Handling

```go
card := vcard.New()
card.AddName("John", "Doe")

// Always check for errors when generating output
content, err := card.String()
if err != nil {
    log.Printf("Failed to generate vCard: %v", err)
    return
}

// Save with error handling
if err := card.SaveToFile("contact.vcf"); err != nil {
    log.Printf("Failed to save vCard: %v", err)
    return
}
```

## Next Steps

- [Advanced Usage](Advanced-Usage) - Learn about advanced features
- [Framework Integration](Framework-Integration) - Use with web frameworks
- [Best Practices](Best-Practices) - Performance and security tips
