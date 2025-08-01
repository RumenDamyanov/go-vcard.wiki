# Advanced Usage

This guide covers advanced features and customization options for go-vcard.

## Custom Properties

### Adding Custom vCard Properties

```go
card := vcard.New()
card.AddName("John", "Doe")

// Add custom X- properties
card.AddCustomProperty("X-DEPARTMENT", "Engineering")
card.AddCustomProperty("X-EMPLOYEE-ID", "EMP001")
card.AddCustomProperty("X-SLACK-ID", "@johndoe")

// Custom properties with parameters
card.AddCustomPropertyWithParams("X-SOCIAL-LINKEDIN",
    "https://linkedin.com/in/johndoe",
    map[string]string{
        "TYPE": "SOCIAL",
        "PREF": "1",
    })
```

### Accessing Custom Properties

```go
// Get custom property value
value := card.GetCustomProperty("X-DEPARTMENT")

// Get all custom properties
customProps := card.GetCustomProperties()
for key, value := range customProps {
    fmt.Printf("%s: %s\n", key, value)
}
```

## vCard Versions and Compatibility

### Version-Specific Features

```go
// vCard 3.0 (default)
card30 := vcard.NewWithVersion(vcard.Version30)

// vCard 4.0 with enhanced features
card40 := vcard.NewWithVersion(vcard.Version40)
card40.AddGender("M")              // Gender (4.0 only)
card40.AddLanguage("en-US")        // Language preference (4.0 only)
card40.AddClientPidMap("1", "urn:uuid:12345") // Client PID mapping (4.0 only)
```

### Version Compatibility Check

```go
if card.GetVersion() == vcard.Version40 {
    // Use 4.0 specific features
    card.AddGender("F")
} else {
    // Fallback for 3.0
    card.AddNote("Gender: Female")
}
```

## Structured Data Input

### Using Contact Structures

```go
// Define contact with structured data
contact := vcard.Contact{
    Name: vcard.Name{
        First:  "Jane",
        Last:   "Smith",
        Middle: "Elizabeth",
        Prefix: "Dr.",
        Suffix: "PhD",
    },
    Emails: []vcard.Email{
        {Address: "jane.smith@university.edu", Type: vcard.EmailWork},
        {Address: "jane.personal@gmail.com", Type: vcard.EmailHome},
    },
    Phones: []vcard.Phone{
        {Number: "+1-555-123-4567", Type: vcard.PhoneWork},
        {Number: "+1-555-987-6543", Type: vcard.PhoneMobile},
    },
    Addresses: []vcard.Address{
        {
            Street:     "123 University Ave",
            City:       "College Town",
            State:      "CA",
            PostalCode: "90210",
            Country:    "USA",
            Type:       vcard.AddressWork,
        },
    },
    Organization: vcard.Organization{
        Name:       "University of Technology",
        Department: "Computer Science",
        Title:      "Professor",
        Role:       "Research Lead",
    },
    URLs: []vcard.URL{
        {Address: "https://university.edu/~jane", Type: vcard.URLWork},
        {Address: "https://janesmith.dev", Type: vcard.URLHome},
    },
}

// Add to vCard
card := vcard.New()
card.AddContact(contact)
```

### Batch Operations

```go
// Add multiple items at once
emails := []vcard.Email{
    {Address: "work1@company.com", Type: vcard.EmailWork},
    {Address: "work2@company.com", Type: vcard.EmailWork},
    {Address: "personal@gmail.com", Type: vcard.EmailHome},
}
card.AddEmails(emails)

phones := []vcard.Phone{
    {Number: "+1234567890", Type: vcard.PhoneWork},
    {Number: "+1987654321", Type: vcard.PhoneMobile},
}
card.AddPhones(phones)
```

## Photo and Media Handling

### Adding Photos

```go
card := vcard.New()
card.AddName("John", "Doe")

// Photo from URL
card.AddPhoto("https://example.com/photos/johndoe.jpg")

// Photo from local file (base64 encoded automatically)
err := card.AddPhotoFromFile("./photos/johndoe.jpg")
if err != nil {
    log.Printf("Failed to add photo: %v", err)
}

// Photo with base64 data directly
photoData := "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEAAAAAAAD..."
card.AddPhoto(photoData)
```

### Photo Best Practices

```go
// Check if file exists before adding
func addPhotoSafely(card *vcard.VCard, photoPath string) error {
    if _, err := os.Stat(photoPath); os.IsNotExist(err) {
        return fmt.Errorf("photo file does not exist: %s", photoPath)
    }

    // Check file size (recommend < 1MB for vCards)
    fileInfo, err := os.Stat(photoPath)
    if err != nil {
        return err
    }

    if fileInfo.Size() > 1024*1024 { // 1MB
        return fmt.Errorf("photo file too large: %d bytes", fileInfo.Size())
    }

    return card.AddPhotoFromFile(photoPath)
}

// Usage
if err := addPhotoSafely(card, "./photos/contact.jpg"); err != nil {
    log.Printf("Warning: Could not add photo: %v", err)
    // Continue without photo
}
```

### Supported Photo Formats

```go
// Supported image formats for AddPhotoFromFile:
// - JPEG (.jpg, .jpeg)
// - PNG (.png)
// - GIF (.gif)
// - BMP (.bmp)
// - WebP (.webp)

// The function automatically detects the MIME type and creates
// appropriate data URI with base64 encoding
```

## Advanced Formatting and Encoding

### Custom Encoding Options

```go
card := vcard.New()
card.AddName("José", "García")
card.AddNote("Café meeting at 3pm")

// Configure encoding
options := vcard.GenerateOptions{
    Encoding:     vcard.EncodingUTF8,
    LineWrap:     75,  // Wrap lines at 75 characters
    SortFields:   true, // Sort properties alphabetically
    Validate:     true, // Validate before generating
    StrictMode:   false, // Allow non-standard properties
}

content, err := card.StringWithOptions(options)
```

### Property Parameters

```go
// Add properties with custom parameters
card.AddEmailWithParams("john@company.com", map[string]string{
    "TYPE": "WORK,INTERNET",
    "PREF": "1",
})

card.AddPhoneWithParams("+1234567890", map[string]string{
    "TYPE": "WORK,VOICE",
    "PREF": "1",
})

card.AddAddressWithParams(
    "123 Main St", "City", "State", "12345", "Country",
    map[string]string{
        "TYPE": "WORK,POSTAL",
        "LABEL": "Main Office",
    })
```

## International Support

### Multi-language Content

```go
card := vcard.New()

// Names in different languages
card.AddName("John", "Doe")
card.AddPropertyWithParams("FN", "John Doe", map[string]string{
    "LANGUAGE": "en",
})
card.AddPropertyWithParams("FN", "Jean Doe", map[string]string{
    "LANGUAGE": "fr",
})

// Addresses with local formatting
card.AddAddressWithParams(
    "123 Main Street", "Anytown", "CA", "12345", "USA",
    map[string]string{
        "TYPE": "WORK",
        "LANGUAGE": "en-US",
    })
```

### Character Encoding

```go
// Handle special characters correctly
card := vcard.New()
card.AddName("François", "Müller")
card.AddNote("Café meeting at naïve résumé discussion")
card.AddOrganization("Zürich Universität")

// Output will be properly UTF-8 encoded
content, _ := card.String()
```

## Complex Data Types

### Structured Names

```go
// Complex name with all components
name := vcard.Name{
    Family:     "van der Berg",
    Given:      "Maria Christina",
    Additional: "Elisabeth",
    Prefixes:   "Dr.",
    Suffixes:   "Jr., PhD",
}
card.SetName(name)
```

### Geographic Information

```go
// Add geographic coordinates (vCard 4.0)
if card.GetVersion() == vcard.Version40 {
    card.AddGeo(37.7749, -122.4194) // San Francisco coordinates
}

// Time zone information
card.AddTimezone("America/Los_Angeles")
```

### Instant Messaging

```go
// IM addresses with different services
card.AddIM("johndoe", "SKYPE")
card.AddIM("john.doe@gmail.com", "XMPP")
card.AddIM("@johndoe", "TWITTER")
```

## Performance Optimization

### Efficient Batch Creation

```go
// For creating many vCards, reuse the builder
builder := vcard.NewBuilder()

for _, contact := range contacts {
    card := builder.Reset().
        AddName(contact.FirstName, contact.LastName).
        AddEmail(contact.Email).
        AddPhone(contact.Phone).
        Build()

    // Process card
    content, _ := card.String()
    saveToFile(fmt.Sprintf("%s_%s.vcf", contact.FirstName, contact.LastName), content)
}
```

### Memory Management

```go
// For large batches, clear intermediate data
card := vcard.New()
// ... add properties ...

content, _ := card.String()
// Process content immediately

card.Clear() // Free memory if processing many cards
```

## Validation and Quality Control

### Comprehensive Validation

```go
card := vcard.New()
// ... add properties ...

// Detailed validation
validator := vcard.NewValidator()
validator.SetStrictMode(true)
validator.RequireEmail(true)
validator.RequirePhone(true)

if errors := validator.Validate(card); len(errors) > 0 {
    for _, err := range errors {
        fmt.Printf("Validation error: %v\n", err)
    }
}
```

### Data Quality Checks

```go
// Check for common issues
issues := card.QualityCheck()
for _, issue := range issues {
    fmt.Printf("Quality issue: %s\n", issue.Message)
    if issue.Severity == vcard.SeverityWarning {
        fmt.Println("  This is a warning")
    }
}
```

## Extending Functionality

### Custom Property Types

```go
// Define custom property handler
type CustomProperty struct {
    Name  string
    Value string
    Params map[string]string
}

func (cp CustomProperty) String() string {
    // Custom formatting logic
    return fmt.Sprintf("%s:%s", cp.Name, cp.Value)
}

// Register custom property
card.RegisterCustomProperty("X-DEPARTMENT", CustomProperty{})
```

### Middleware and Hooks

```go
// Add generation hooks
card.AddPreGenerateHook(func(c *vcard.VCard) error {
    // Validate or modify before generation
    if c.GetEmail() == "" {
        return errors.New("email is required")
    }
    return nil
})

card.AddPostGenerateHook(func(content string) string {
    // Modify output after generation
    return strings.ToUpper(content)
})
```

## Integration with Databases

### Loading from Database

```go
func createVCardFromDB(userID int) (*vcard.VCard, error) {
    user, err := db.GetUser(userID)
    if err != nil {
        return nil, err
    }

    card := vcard.New()
    card.AddName(user.FirstName, user.LastName)

    if user.Email != "" {
        card.AddEmail(user.Email)
    }

    if user.Phone != "" {
        card.AddPhone(user.Phone)
    }

    // Add business info if available
    if user.Company != "" {
        card.AddOrganization(user.Company)
    }

    return card, nil
}
```

### Saving Metadata

```go
// Add creation metadata
card.AddCustomProperty("X-CREATED-BY", "MyApp v1.0")
card.AddCustomProperty("X-CREATED-DATE", time.Now().Format(time.RFC3339))
card.AddCustomProperty("X-USER-ID", strconv.Itoa(userID))
```

## Next Steps

- [Framework Integration](Framework-Integration) - Web framework adapters
- [Best Practices](Best-Practices) - Performance and security tips
- [API Reference](https://pkg.go.dev/github.com/rumendamyanov/go-vcard) - Complete API documentation
