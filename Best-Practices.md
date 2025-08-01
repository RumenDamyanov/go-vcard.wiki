# Best Practices

This guide covers performance tips, security considerations, and best practices for using go-vcard in production.

## Performance Optimization

### Efficient vCard Generation

```go
// DO: Reuse vCard instances when possible
var vcardPool = sync.Pool{
    New: func() interface{} {
        return vcard.New()
    },
}

func generateVCard(contact Contact) (string, error) {
    card := vcardPool.Get().(*vcard.VCard)
    defer func() {
        card.Reset() // Clear all data
        vcardPool.Put(card)
    }()

    card.AddName(contact.FirstName, contact.LastName)
    card.AddEmail(contact.Email)

    return card.String()
}

// DON'T: Create new instances repeatedly in hot paths
func inefficientGeneration(contacts []Contact) []string {
    results := make([]string, len(contacts))
    for i, contact := range contacts {
        card := vcard.New() // Creates new instance each time
        card.AddName(contact.FirstName, contact.LastName)
        results[i], _ = card.String()
    }
    return results
}
```

### Batch Processing

```go
// Process multiple contacts efficiently
func processBatchVCards(contacts []Contact) error {
    const batchSize = 100

    for i := 0; i < len(contacts); i += batchSize {
        end := i + batchSize
        if end > len(contacts) {
            end = len(contacts)
        }

        batch := contacts[i:end]
        if err := processBatch(batch); err != nil {
            return fmt.Errorf("failed to process batch %d-%d: %w", i, end, err)
        }
    }

    return nil
}

func processBatch(contacts []Contact) error {
    // Use worker pool for concurrent processing
    const numWorkers = 4
    jobs := make(chan Contact, len(contacts))
    results := make(chan error, len(contacts))

    // Start workers
    for w := 0; w < numWorkers; w++ {
        go func() {
            for contact := range jobs {
                card := vcard.New()
                card.AddName(contact.FirstName, contact.LastName)
                card.AddEmail(contact.Email)

                if err := card.SaveToFile(contact.Filename); err != nil {
                    results <- err
                    return
                }
                results <- nil
            }
        }()
    }

    // Send jobs
    for _, contact := range contacts {
        jobs <- contact
    }
    close(jobs)

    // Collect results
    for range contacts {
        if err := <-results; err != nil {
            return err
        }
    }

    return nil
}
```

### Memory Management

```go
// Configure for memory efficiency
func createMemoryEfficientVCard() *vcard.VCard {
    card := vcard.New()

    // Set reasonable limits
    card.SetMaxFieldLength(1000)     // Limit field sizes
    card.SetMaxCustomProperties(10)  // Limit custom properties

    return card
}

// Clear large data when done
func processLargeVCard(card *vcard.VCard) error {
    defer card.ClearLargeFields() // Free photo data, etc.

    content, err := card.String()
    if err != nil {
        return err
    }

    // Process content...
    return nil
}
```

## Security Considerations

### Input Validation

```go
import (
    "regexp"
    "strings"
    "unicode/utf8"
)

var (
    emailRegex = regexp.MustCompile(`^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`)
    phoneRegex = regexp.MustCompile(`^\+?[1-9]\d{1,14}$`) // E.164 format
)

func validateAndCreateVCard(input ContactInput) (*vcard.VCard, error) {
    // Validate required fields
    if strings.TrimSpace(input.FirstName) == "" {
        return nil, errors.New("first name is required")
    }

    if strings.TrimSpace(input.LastName) == "" {
        return nil, errors.New("last name is required")
    }

    // Sanitize input
    firstName := sanitizeString(input.FirstName)
    lastName := sanitizeString(input.LastName)

    // Validate email if provided
    if input.Email != "" && !emailRegex.MatchString(input.Email) {
        return nil, errors.New("invalid email format")
    }

    // Validate phone if provided
    if input.Phone != "" && !phoneRegex.MatchString(input.Phone) {
        return nil, errors.New("invalid phone format")
    }

    card := vcard.New()
    card.AddName(firstName, lastName)

    if input.Email != "" {
        card.AddEmail(input.Email)
    }

    if input.Phone != "" {
        card.AddPhone(input.Phone)
    }

    return card, nil
}

func sanitizeString(s string) string {
    // Remove control characters
    cleaned := strings.Map(func(r rune) rune {
        if r < 32 && r != '\t' && r != '\n' && r != '\r' {
            return -1
        }
        return r
    }, s)

    // Limit length
    if len(cleaned) > 100 {
        cleaned = cleaned[:100]
    }

    // Ensure valid UTF-8
    if !utf8.ValidString(cleaned) {
        cleaned = strings.ToValidUTF8(cleaned, "")
    }

    return strings.TrimSpace(cleaned)
}
```

### Prevent Injection Attacks

```go
// Safely handle user-provided data
func createSecureVCard(userInput map[string]string) (*vcard.VCard, error) {
    card := vcard.New()

    // Whitelist allowed fields
    allowedFields := map[string]func(string) error{
        "first_name": func(value string) error {
            return card.AddName(sanitizeString(value), "")
        },
        "last_name": func(value string) error {
            // Get existing name and update last name
            name := card.GetName()
            name.Last = sanitizeString(value)
            return card.SetName(name)
        },
        "email": func(value string) error {
            if !emailRegex.MatchString(value) {
                return errors.New("invalid email")
            }
            return card.AddEmail(value)
        },
    }

    for field, value := range userInput {
        if handler, allowed := allowedFields[field]; allowed {
            if err := handler(value); err != nil {
                return nil, fmt.Errorf("invalid %s: %w", field, err)
            }
        }
        // Silently ignore unknown fields for security
    }

    return card, nil
}
```

### File Security

```go
// Secure file operations
func saveVCardSecurely(card *vcard.VCard, filename string) error {
    // Validate filename
    if !isValidFilename(filename) {
        return errors.New("invalid filename")
    }

    // Use temporary file first
    tempFile, err := ioutil.TempFile("", "vcard_*.vcf")
    if err != nil {
        return err
    }
    defer os.Remove(tempFile.Name())

    // Generate content
    content, err := card.String()
    if err != nil {
        return err
    }

    // Write to temp file
    if _, err := tempFile.WriteString(content); err != nil {
        return err
    }

    if err := tempFile.Close(); err != nil {
        return err
    }

    // Atomic move to final location
    return os.Rename(tempFile.Name(), filename)
}

func isValidFilename(filename string) bool {
    // Check for path traversal
    if strings.Contains(filename, "..") {
        return false
    }

    // Check for absolute paths
    if filepath.IsAbs(filename) {
        return false
    }

    // Check file extension
    if !strings.HasSuffix(strings.ToLower(filename), ".vcf") {
        return false
    }

    // Check for reasonable length
    if len(filename) > 255 {
        return false
    }

    return true
}
```

## Error Handling

### Comprehensive Error Handling

```go
type VCardError struct {
    Type    string
    Field   string
    Message string
    Err     error
}

func (e *VCardError) Error() string {
    if e.Err != nil {
        return fmt.Sprintf("%s error in %s: %s (%v)", e.Type, e.Field, e.Message, e.Err)
    }
    return fmt.Sprintf("%s error in %s: %s", e.Type, e.Field, e.Message)
}

func createVCardWithErrorHandling(contact Contact) (*vcard.VCard, error) {
    card := vcard.New()

    // Wrap each operation with proper error handling
    if err := addNameSafely(card, contact.FirstName, contact.LastName); err != nil {
        return nil, &VCardError{
            Type:    "validation",
            Field:   "name",
            Message: "failed to add name",
            Err:     err,
        }
    }

    if contact.Email != "" {
        if err := addEmailSafely(card, contact.Email); err != nil {
            return nil, &VCardError{
                Type:    "validation",
                Field:   "email",
                Message: "failed to add email",
                Err:     err,
            }
        }
    }

    return card, nil
}

func addNameSafely(card *vcard.VCard, first, last string) error {
    if strings.TrimSpace(first) == "" || strings.TrimSpace(last) == "" {
        return errors.New("name fields cannot be empty")
    }

    return card.AddName(first, last)
}

func addEmailSafely(card *vcard.VCard, email string) error {
    if !emailRegex.MatchString(email) {
        return errors.New("invalid email format")
    }

    return card.AddEmail(email)
}
```

### Graceful Degradation

```go
// Continue processing even if some fields fail
func createVCardWithFallbacks(contact Contact) *vcard.VCard {
    card := vcard.New()

    // Required field - fail if missing
    if contact.FirstName == "" || contact.LastName == "" {
        card.AddName("Unknown", "Contact")
        card.AddNote("Original name data was invalid")
    } else {
        card.AddName(contact.FirstName, contact.LastName)
    }

    // Optional fields - skip if invalid
    if contact.Email != "" && emailRegex.MatchString(contact.Email) {
        card.AddEmail(contact.Email)
    }

    if contact.Phone != "" && phoneRegex.MatchString(contact.Phone) {
        card.AddPhone(contact.Phone)
    }

    // Always include generation timestamp
    card.AddCustomProperty("X-GENERATED", time.Now().Format(time.RFC3339))

    return card
}
```

## Production Deployment

### Configuration Management

```go
type VCardConfig struct {
    MaxFileSize        int64         `json:"max_file_size"`
    CacheTTL          time.Duration `json:"cache_ttl"`
    EnableCompression bool          `json:"enable_compression"`
    RateLimit         int           `json:"rate_limit"`
}

func NewVCardConfig() *VCardConfig {
    return &VCardConfig{
        MaxFileSize:        1024 * 1024, // 1MB
        CacheTTL:          15 * time.Minute,
        EnableCompression: true,
        RateLimit:         100, // requests per minute
    }
}

var config = NewVCardConfig()

func generateVCardWithConfig(contact Contact) (*vcard.VCard, error) {
    card := vcard.New()

    // Apply configuration
    if config.MaxFileSize > 0 {
        card.SetMaxSize(config.MaxFileSize)
    }

    card.AddName(contact.FirstName, contact.LastName)
    card.AddEmail(contact.Email)

    return card, nil
}
```

### Logging and Monitoring

```go
import (
    "log/slog"
    "time"
)

func generateVCardWithLogging(contact Contact) (*vcard.VCard, error) {
    start := time.Now()

    slog.Info("generating vcard",
        "contact_id", contact.ID,
        "has_email", contact.Email != "",
        "has_phone", contact.Phone != "",
    )

    card, err := createVCardWithErrorHandling(contact)
    if err != nil {
        slog.Error("vcard generation failed",
            "contact_id", contact.ID,
            "error", err,
            "duration", time.Since(start),
        )
        return nil, err
    }

    slog.Info("vcard generated successfully",
        "contact_id", contact.ID,
        "duration", time.Since(start),
    )

    return card, nil
}
```

### Caching Strategies

```go
import (
    "crypto/md5"
    "fmt"
    "sync"
    "time"
)

type CacheItem struct {
    Content   string
    ExpiresAt time.Time
}

type VCardCache struct {
    items map[string]CacheItem
    mu    sync.RWMutex
}

func NewVCardCache() *VCardCache {
    cache := &VCardCache{
        items: make(map[string]CacheItem),
    }

    // Start cleanup goroutine
    go cache.cleanup()

    return cache
}

func (c *VCardCache) Get(key string) (string, bool) {
    c.mu.RLock()
    defer c.mu.RUnlock()

    item, exists := c.items[key]
    if !exists || time.Now().After(item.ExpiresAt) {
        return "", false
    }

    return item.Content, true
}

func (c *VCardCache) Set(key, content string, ttl time.Duration) {
    c.mu.Lock()
    defer c.mu.Unlock()

    c.items[key] = CacheItem{
        Content:   content,
        ExpiresAt: time.Now().Add(ttl),
    }
}

func (c *VCardCache) cleanup() {
    ticker := time.NewTicker(5 * time.Minute)
    for range ticker.C {
        c.mu.Lock()
        now := time.Now()
        for key, item := range c.items {
            if now.After(item.ExpiresAt) {
                delete(c.items, key)
            }
        }
        c.mu.Unlock()
    }
}

func generateCacheKey(contact Contact) string {
    data := fmt.Sprintf("%s:%s:%s:%s",
        contact.FirstName, contact.LastName, contact.Email, contact.Phone)
    return fmt.Sprintf("%x", md5.Sum([]byte(data)))
}

func getCachedVCard(cache *VCardCache, contact Contact) (string, error) {
    key := generateCacheKey(contact)

    if content, found := cache.Get(key); found {
        return content, nil
    }

    // Generate new vCard
    card, err := generateVCardWithLogging(contact)
    if err != nil {
        return "", err
    }

    content, err := card.String()
    if err != nil {
        return "", err
    }

    // Cache for future use
    cache.Set(key, content, config.CacheTTL)

    return content, nil
}
```

## Testing Best Practices

### Unit Testing

```go
func TestVCardGeneration(t *testing.T) {
    tests := []struct {
        name     string
        contact  Contact
        wantErr  bool
        contains []string
    }{
        {
            name: "valid contact",
            contact: Contact{
                FirstName: "John",
                LastName:  "Doe",
                Email:     "john@example.com",
            },
            wantErr:  false,
            contains: []string{"FN:John Doe", "EMAIL:john@example.com"},
        },
        {
            name: "missing name",
            contact: Contact{
                Email: "test@example.com",
            },
            wantErr: true,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            card, err := createVCardWithErrorHandling(tt.contact)

            if tt.wantErr {
                assert.Error(t, err)
                return
            }

            assert.NoError(t, err)
            content, err := card.String()
            assert.NoError(t, err)

            for _, expected := range tt.contains {
                assert.Contains(t, content, expected)
            }
        })
    }
}
```

## Testing and Quality Assurance

### Unit Testing vCard Generation

```go
func TestVCardGeneration(t *testing.T) {
    tests := []struct {
        name     string
        contact  Contact
        expected []string // Expected content in the vCard
    }{
        {
            name: "basic contact",
            contact: Contact{
                FirstName: "John",
                LastName:  "Doe",
                Email:     "john@example.com",
            },
            expected: []string{"FN:John Doe", "EMAIL:john@example.com"},
        },
        {
            name: "contact with phone",
            contact: Contact{
                FirstName: "Jane",
                LastName:  "Smith",
                Email:     "jane@example.com",
                Phone:     "+1234567890",
            },
            expected: []string{"FN:Jane Smith", "EMAIL:jane@example.com", "TEL:+1234567890"},
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            card := vcard.New()
            card.AddName(tt.contact.FirstName, tt.contact.LastName)
            if tt.contact.Email != "" {
                card.AddEmail(tt.contact.Email)
            }
            if tt.contact.Phone != "" {
                card.AddPhone(tt.contact.Phone)
            }

            content, err := card.String()
            assert.NoError(t, err)

            for _, expected := range tt.expected {
                assert.Contains(t, content, expected)
            }
        })
    }
}
```

### Testing Framework Integrations

```go
func TestGinVCardHandler(t *testing.T) {
    gin.SetMode(gin.TestMode)
    router := gin.New()

    router.GET("/contact/:name", ginadapter.VCard(func(c *gin.Context) *vcard.VCard {
        name := c.Param("name")
        card := vcard.New()
        card.AddName(name, "Test")
        return card
    }))

    w := httptest.NewRecorder()
    req, _ := http.NewRequest("GET", "/contact/john", nil)
    router.ServeHTTP(w, req)

    assert.Equal(t, 200, w.Code)
    assert.Contains(t, w.Header().Get("Content-Type"), "text/vcard")
    assert.Contains(t, w.Body.String(), "FN:john Test")
}
```

### Test Coverage Best Practices

The go-vcard library maintains **92.8% test coverage** with comprehensive test suites covering:

- Core vCard generation functionality
- All framework adapters (Gin, Echo, Fiber, Chi)
- Error handling scenarios
- Edge cases and validation
- File operations and encoding

```bash
# Run tests with coverage
go test -cover ./...

# Generate detailed coverage report
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out -o coverage.html

# Test specific packages
go test -v ./adapters/gin/
go test -v ./adapters/echo/
```

### Performance Testing

```go
func BenchmarkVCardGeneration(b *testing.B) {
    contact := Contact{
        FirstName: "John",
        LastName:  "Doe",
        Email:     "john@example.com",
        Phone:     "+1234567890",
    }

    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        _, _ = generateVCard(contact) // Uses pool
    }
}
```

### Benchmark Testing

```go
func BenchmarkVCardGeneration(b *testing.B) {
    contact := Contact{
        FirstName: "John",
        LastName:  "Doe",
        Email:     "john@example.com",
        Phone:     "+1234567890",
    }

    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        card := vcard.New()
        card.AddName(contact.FirstName, contact.LastName)
        card.AddEmail(contact.Email)
        card.AddPhone(contact.Phone)
        _, _ = card.String()
    }
}

func BenchmarkVCardGenerationWithPool(b *testing.B) {
    contact := Contact{
        FirstName: "John",
        LastName:  "Doe",
        Email:     "john@example.com",
        Phone:     "+1234567890",
    }

    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        _, _ = generateVCard(contact) // Uses pool
    }
}
```

## Monitoring and Alerting

### Metrics Collection

```go
import "github.com/prometheus/client_golang/prometheus"

var (
    vcardGenerationCounter = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: "vcard_generations_total",
            Help: "Total number of vCard generations",
        },
        []string{"status"},
    )

    vcardGenerationDuration = prometheus.NewHistogramVec(
        prometheus.HistogramOpts{
            Name: "vcard_generation_duration_seconds",
            Help: "Duration of vCard generation",
        },
        []string{"status"},
    )
)

func init() {
    prometheus.MustRegister(vcardGenerationCounter)
    prometheus.MustRegister(vcardGenerationDuration)
}

func generateVCardWithMetrics(contact Contact) (*vcard.VCard, error) {
    start := time.Now()

    card, err := generateVCardWithLogging(contact)

    status := "success"
    if err != nil {
        status = "error"
    }

    vcardGenerationCounter.WithLabelValues(status).Inc()
    vcardGenerationDuration.WithLabelValues(status).Observe(time.Since(start).Seconds())

    return card, err
}
```

This completes the comprehensive best practices guide for production use of go-vcard!
