# Troubleshooting & FAQ

Common issues, solutions, and frequently asked questions about go-vcard.

## 🔧 Common Issues

### Installation Problems

#### Q: `go get` fails with "module not found"

**A:** Ensure you're using Go 1.22 or later and have proper module initialization:

```bash
# Initialize module if needed
go mod init your-project

# Get the latest version
go get github.com/rumendamyanov/go-vcard@latest

# For framework adapters
go get github.com/rumendamyanov/go-vcard/adapters/gin@latest
```

#### Q: Import errors with framework adapters

**A:** Framework adapters are separate modules. Use the correct import path:

```go
// Correct imports
import "github.com/rumendamyanov/go-vcard"
import ginadapter "github.com/rumendamyanov/go-vcard/adapters/gin"
import echoadapter "github.com/rumendamyanov/go-vcard/adapters/echo"
```

### Generation Issues

#### Q: Empty or invalid vCard output

**A:** Ensure you have at least a name added:

```go
// Minimum required for valid vCard
card := vcard.New()
card.AddName("John", "Doe") // At least first OR last name required

// Check validity
if !card.IsValid() {
    log.Println("vCard is not valid")
}
```

#### Q: Special characters not displaying correctly

**A:** Use proper UTF-8 encoding and escape special characters:

```go
// UTF-8 characters work automatically
card.AddName("José", "García")
card.AddNote("Meeting at café")

// For problematic characters, check encoding
content, err := card.String()
if err != nil {
    log.Printf("Encoding error: %v", err)
}
```

#### Q: Photo not appearing in contacts app

**A:** Check photo format and size:

```go
// Supported formats: JPEG, PNG, GIF, BMP, WebP
err := card.AddPhotoFromFile("photo.jpg")
if err != nil {
    log.Printf("Photo error: %v", err)
    // Fallback to URL
    card.AddPhoto("https://example.com/photo.jpg")
}

// Keep photos under 1MB for best compatibility
```

### Framework Integration Issues

#### Q: Gin middleware not working

**A:** Check middleware order and handler signature:

```go
// Correct usage
router := gin.Default()

// Middleware should come before routes
router.Use(ginadapter.VCard(func(c *gin.Context) *vcard.VCard {
    // Your vCard generation logic
    return card
}))

// Or use as route handler
router.GET("/contact", ginadapter.VCard(handlerFunc))
```

#### Q: Echo returns JSON instead of vCard

**A:** Use the correct adapter method:

```go
// For vCard file download
e.GET("/contact.vcf", echoadapter.VCard(handler))

// For JSON response
e.GET("/contact.json", echoadapter.VCardJSON(handler))
```

#### Q: Chi adapter compilation errors

**A:** Chi adapter uses standard http handlers:

```go
r.Get("/contact", chiadapter.VCard(func(w http.ResponseWriter, r *http.Request) *vcard.VCard {
    // Note: two parameters (w, r)
    return createCard()
}))
```

### Performance Issues

#### Q: Slow vCard generation with many contacts

**A:** Use object pooling and batch processing:

```go
// Use sync.Pool for high-throughput scenarios
var vcardPool = sync.Pool{
    New: func() interface{} {
        return vcard.New()
    },
}

func generateFast(contact Contact) string {
    card := vcardPool.Get().(*vcard.VCard)
    defer func() {
        card.Reset()
        vcardPool.Put(card)
    }()

    // Generate vCard
    card.AddName(contact.First, contact.Last)
    content, _ := card.String()
    return content
}
```

#### Q: Memory usage grows with large batches

**A:** Process in smaller batches and use Reset():

```go
func processBatch(contacts []Contact) {
    card := vcard.New()

    for i, contact := range contacts {
        if i > 0 {
            card.Reset() // Clear previous data
        }

        card.AddName(contact.First, contact.Last)
        // Process card...
    }
}
```

## 🤔 Frequently Asked Questions

### General Questions

#### Q: What vCard version should I use?

**A:** Use vCard 3.0 (default) for maximum compatibility:

```go
// vCard 3.0 - maximum compatibility (default)
card := vcard.New()

// vCard 4.0 - modern features but less support
card := vcard.NewWithVersion(vcard.Version40)
```

#### Q: Can I generate multiple vCards in one file?

**A:** Each vCard should be in a separate file, but you can create archives:

```go
// Create multiple separate files
for _, contact := range contacts {
    card := createVCard(contact)
    filename := fmt.Sprintf("%s_%s.vcf", contact.First, contact.Last)
    card.SaveToFile(filename)
}

// Or use framework bulk download features
// See Framework Integration guide for examples
```

#### Q: How do I validate vCard compliance?

**A:** Use the built-in validation:

```go
card := vcard.New()
card.AddName("John", "Doe")

// Check validity
if !card.IsValid() {
    log.Println("vCard is missing required fields")
}

// Check for specific requirements
if card.GetFormattedName() == "" {
    log.Println("No formatted name set")
}
```

### Framework Specific

#### Q: Which framework adapter should I choose?

**A:** Choose based on your existing stack:

- **Gin**: Most popular, extensive ecosystem
- **Echo**: High performance, good middleware support
- **Fiber**: Fastest, Express-like API
- **Chi**: Lightweight, stdlib-compatible
- **Standard net/http**: Maximum control, no dependencies

#### Q: Can I use multiple framework adapters?

**A:** Framework adapters are separate modules, but you can use the core library with any framework:

```go
// Use core library with any framework
func universalHandler(contact Contact) ([]byte, error) {
    card := vcard.New()
    card.AddName(contact.First, contact.Last)
    return card.Bytes()
}

// Then adapt to your framework's response pattern
```

#### Q: How do I add custom headers in framework adapters?

**A:** Use adapter options or framework middleware:

```go
// Gin with custom options
router.GET("/contact", ginadapter.VCardWithOptions(handler, ginadapter.Options{
    ContentType: "text/vcard; charset=utf-8",
    Headers: map[string]string{
        "X-Generator": "MyApp",
    },
}))
```

### Testing and Development

#### Q: How do I test vCard generation?

**A:** Use the testing patterns from [Best Practices](Best-Practices.md):

```go
func TestVCardGeneration(t *testing.T) {
    card := vcard.New()
    card.AddName("Test", "User")

    content, err := card.String()
    assert.NoError(t, err)
    assert.Contains(t, content, "FN:Test User")
}
```

#### Q: How do I test framework handlers?

**A:** Use httptest with framework test utilities:

```go
// Gin testing
func TestGinHandler(t *testing.T) {
    gin.SetMode(gin.TestMode)
    router := gin.New()
    router.GET("/test", ginadapter.VCard(testHandler))

    w := httptest.NewRecorder()
    req, _ := http.NewRequest("GET", "/test", nil)
    router.ServeHTTP(w, req)

    assert.Equal(t, 200, w.Code)
}
```

## 🐛 Debugging Tips

### Enable Debug Logging

```go
// Add debug information to vCards
card.AddCustomProperty("X-DEBUG-TIMESTAMP", time.Now().Format(time.RFC3339))
card.AddCustomProperty("X-DEBUG-VERSION", "1.0.0")
```

### Inspect Generated Content

```go
content, err := card.String()
if err != nil {
    log.Printf("Generation error: %v", err)
}

// Print for debugging
fmt.Println("Generated vCard:")
fmt.Println(strings.ReplaceAll(content, "\r\n", "\\r\\n\n"))
```

### Check File Output

```bash
# Validate vCard files
file contact.vcf  # Should show "vCard"

# Check content
cat contact.vcf | head -10

# Test with contact applications
# Import into Apple Contacts, Google Contacts, etc.
```

## 📞 Getting Help

- **Documentation**: [Wiki Home](/)
- **Examples**: [examples/](../blob/master/examples/) directory
- **Issues**: [GitHub Issues](https://github.com/RumenDamyanov/go-vcard/issues)
- **Discussions**: [GitHub Discussions](https://github.com/RumenDamyanov/go-vcard/discussions)
- **API Reference**: [pkg.go.dev](https://pkg.go.dev/github.com/rumendamyanov/go-vcard)

### Before Opening an Issue

1. Check this troubleshooting guide
2. Review [examples/](../blob/master/examples/) for similar use cases
3. Search existing [issues](https://github.com/RumenDamyanov/go-vcard/issues)
4. Test with minimal reproduction case
5. Include Go version, OS, and code snippet

---

**Still having issues?** [Open an issue](https://github.com/RumenDamyanov/go-vcard/issues/new) with your specific problem and code example.
