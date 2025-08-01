# Framework Integration

This guide shows how to integrate go-vcard with popular Go web frameworks.

## Overview

go-vcard provides adapters for popular Go web frameworks to make integration seamless. Each adapter handles the framework-specific request/response patterns while providing a consistent API.

## Standard net/http

### Basic Handler

```go
package main

import (
    "net/http"
    "github.com/rumendamyanov/go-vcard"
)

func contactHandler(w http.ResponseWriter, r *http.Request) {
    card := vcard.New()
    card.AddName("John", "Doe")
    card.AddEmail("john@example.com")
    card.AddPhone("+1234567890")

    content, err := card.String()
    if err != nil {
        http.Error(w, "Failed to generate vCard", http.StatusInternalServerError)
        return
    }

    w.Header().Set("Content-Type", "text/vcard")
    w.Header().Set("Content-Disposition", "attachment; filename=\"contact.vcf\"")
    w.WriteHeader(http.StatusOK)
    w.Write([]byte(content))
}

func main() {
    http.HandleFunc("/contact", contactHandler)
    http.ListenAndServe(":8080", nil)
}
```

### Dynamic Contact Handler

```go
func dynamicContactHandler(w http.ResponseWriter, r *http.Request) {
    // Extract parameters from query string
    firstName := r.URL.Query().Get("first")
    lastName := r.URL.Query().Get("last")
    email := r.URL.Query().Get("email")

    if firstName == "" || lastName == "" {
        http.Error(w, "First name and last name are required", http.StatusBadRequest)
        return
    }

    card := vcard.New()
    card.AddName(firstName, lastName)

    if email != "" {
        card.AddEmail(email)
    }

    content, _ := card.String()

    filename := fmt.Sprintf("%s_%s.vcf", firstName, lastName)
    w.Header().Set("Content-Type", "text/vcard")
    w.Header().Set("Content-Disposition", fmt.Sprintf("attachment; filename=\"%s\"", filename))
    w.Write([]byte(content))
}
```

## Gin Framework

### Installation

```bash
go get github.com/gin-gonic/gin
go get github.com/rumendamyanov/go-vcard/adapters/gin
```

### Basic Usage

```go
package main

import (
    "github.com/gin-gonic/gin"
    "github.com/rumendamyanov/go-vcard"
    ginadapter "github.com/rumendamyanov/go-vcard/adapters/gin"
)

func main() {
    r := gin.Default()

    // Simple contact endpoint
    r.GET("/contact/:name", ginadapter.VCard(func(c *gin.Context) *vcard.VCard {
        name := c.Param("name")

        card := vcard.New()
        card.AddName(name, "Doe")
        card.AddEmail(name + "@example.com")

        return card
    }))

    // Contact with query parameters
    r.GET("/contact", ginadapter.VCard(func(c *gin.Context) *vcard.VCard {
        card := vcard.New()
        card.AddName(c.Query("first"), c.Query("last"))

        if email := c.Query("email"); email != "" {
            card.AddEmail(email)
        }

        if phone := c.Query("phone"); phone != "" {
            card.AddPhone(phone)
        }

        return card
    }))

    r.Run(":8080")
}
```

### Advanced Gin Example

```go
func setupGinRoutes(r *gin.Engine) {
    v1 := r.Group("/api/v1")

    // User contact by ID
    v1.GET("/users/:id/vcard", ginadapter.VCardWithOptions(
        func(c *gin.Context) *vcard.VCard {
            userID := c.Param("id")
            user := getUserFromDB(userID) // Your DB function

            card := vcard.New()
            card.AddName(user.FirstName, user.LastName)
            card.AddEmail(user.Email)
            card.AddPhone(user.Phone)
            card.AddOrganization(user.Company)

            return card
        },
        ginadapter.Options{
            Filename: func(c *gin.Context) string {
                userID := c.Param("id")
                return fmt.Sprintf("user_%s.vcf", userID)
            },
            ContentType: "text/vcard; charset=utf-8",
        },
    ))

    // Bulk vCard download
    v1.GET("/organizations/:id/contacts", func(c *gin.Context) {
        orgID := c.Param("id")
        users := getUsersByOrganization(orgID)

        // Create ZIP file with multiple vCards
        ginadapter.VCardArchive(c, users, func(user User) *vcard.VCard {
            card := vcard.New()
            card.AddName(user.FirstName, user.LastName)
            card.AddEmail(user.Email)
            return card
        })
    })
}
```

## Fiber Framework

### Installation

```bash
go get github.com/gofiber/fiber/v2
go get github.com/rumendamyanov/go-vcard/adapters/fiber
```

### Basic Usage

```go
package main

import (
    "github.com/gofiber/fiber/v2"
    "github.com/rumendamyanov/go-vcard"
    fiberadapter "github.com/rumendamyanov/go-vcard/adapters/fiber"
)

func main() {
    app := fiber.New()

    // Simple contact endpoint
    app.Get("/contact/:name", fiberadapter.VCard(func(c *fiber.Ctx) *vcard.VCard {
        name := c.Params("name")

        card := vcard.New()
        card.AddName(name, "Smith")
        card.AddEmail(name + "@company.com")
        card.AddPhone("+1234567890")

        return card
    }))

    // Contact form submission
    app.Post("/contact/create", fiberadapter.VCard(func(c *fiber.Ctx) *vcard.VCard {
        var form struct {
            FirstName string `form:"first_name"`
            LastName  string `form:"last_name"`
            Email     string `form:"email"`
            Phone     string `form:"phone"`
            Company   string `form:"company"`
        }

        if err := c.BodyParser(&form); err != nil {
            return nil // Will return error response
        }

        card := vcard.New()
        card.AddName(form.FirstName, form.LastName)
        card.AddEmail(form.Email)
        card.AddPhone(form.Phone)
        card.AddOrganization(form.Company)

        return card
    }))

    app.Listen(":3000")
}
```

### Fiber Middleware

```go
// Custom middleware for vCard generation
func VCardMiddleware() fiber.Handler {
    return func(c *fiber.Ctx) error {
        // Add common headers
        c.Set("X-VCard-Generator", "go-vcard/1.0")
        c.Set("Cache-Control", "no-cache")

        return c.Next()
    }
}

func setupFiberApp() *fiber.App {
    app := fiber.New()

    // Apply middleware
    app.Use("/vcard/*", VCardMiddleware())

    app.Get("/vcard/employee/:id", fiberadapter.VCard(func(c *fiber.Ctx) *vcard.VCard {
        employeeID := c.Params("id")
        employee := getEmployee(employeeID)

        card := vcard.New()
        card.AddName(employee.FirstName, employee.LastName)
        card.AddEmail(employee.WorkEmail)
        card.AddPhone(employee.WorkPhone)
        card.AddOrganization(employee.Department)
        card.AddTitle(employee.JobTitle)

        return card
    }))

    return app
}
```

## Echo Framework

### Installation

```bash
go get github.com/labstack/echo/v4
go get github.com/rumendamyanov/go-vcard/adapters/echo
```

### Basic Usage

```go
package main

import (
    "github.com/labstack/echo/v4"
    "github.com/rumendamyanov/go-vcard"
    echoadapter "github.com/rumendamyanov/go-vcard/adapters/echo"
)

func main() {
    e := echo.New()

    // Simple contact endpoint
    e.GET("/contact/:name", echoadapter.VCard(func(c echo.Context) *vcard.VCard {
        name := c.Param("name")

        card := vcard.New()
        card.AddName(name, "Johnson")
        card.AddEmail(name + "@company.com")

        return card
    }))

    // Contact with validation
    e.POST("/contact", echoadapter.VCard(func(c echo.Context) *vcard.VCard {
        type ContactForm struct {
            FirstName string `json:"first_name" validate:"required"`
            LastName  string `json:"last_name" validate:"required"`
            Email     string `json:"email" validate:"required,email"`
            Phone     string `json:"phone"`
        }

        form := new(ContactForm)
        if err := c.Bind(form); err != nil {
            return nil
        }

        if err := c.Validate(form); err != nil {
            return nil
        }

        card := vcard.New()
        card.AddName(form.FirstName, form.LastName)
        card.AddEmail(form.Email)

        if form.Phone != "" {
            card.AddPhone(form.Phone)
        }

        return card
    }))

    e.Start(":1323")
}
```

## Chi Router

### Installation

```bash
go get github.com/go-chi/chi/v5
go get github.com/rumendamyanov/go-vcard/adapters/chi
```

### Basic Usage

```go
package main

import (
    "github.com/go-chi/chi/v5"
    "github.com/go-chi/chi/v5/middleware"
    "github.com/rumendamyanov/go-vcard"
    chiadapter "github.com/rumendamyanov/go-vcard/adapters/chi"
)

func main() {
    r := chi.NewRouter()

    // Middleware
    r.Use(middleware.Logger)
    r.Use(middleware.Recoverer)

    // Routes
    r.Route("/contacts", func(r chi.Router) {
        r.Get("/{name}", chiadapter.VCard(func(w http.ResponseWriter, r *http.Request) *vcard.VCard {
            name := chi.URLParam(r, "name")

            card := vcard.New()
            card.AddName(name, "Wilson")
            card.AddEmail(name + "@example.com")

            return card
        }))

        r.Post("/", chiadapter.VCard(func(w http.ResponseWriter, r *http.Request) *vcard.VCard {
            // Parse form data
            r.ParseForm()

            card := vcard.New()
            card.AddName(r.FormValue("first_name"), r.FormValue("last_name"))
            card.AddEmail(r.FormValue("email"))

            return card
        }))
    })

    http.ListenAndServe(":8080", r)
}
```

## Gorilla Mux

### Installation

```bash
go get github.com/gorilla/mux
go get github.com/rumendamyanov/go-vcard/adapters/mux
```

### Basic Usage

```go
package main

import (
    "github.com/gorilla/mux"
    "github.com/rumendamyanov/go-vcard"
    muxadapter "github.com/rumendamyanov/go-vcard/adapters/mux"
)

func main() {
    r := mux.NewRouter()

    // Contact routes
    r.HandleFunc("/contact/{name}", muxadapter.VCard(func(w http.ResponseWriter, r *http.Request) *vcard.VCard {
        vars := mux.Vars(r)
        name := vars["name"]

        card := vcard.New()
        card.AddName(name, "Taylor")
        card.AddEmail(name + "@company.com")

        return card
    })).Methods("GET")

    // API subrouter
    api := r.PathPrefix("/api").Subrouter()
    api.HandleFunc("/users/{id}/vcard", muxadapter.VCard(func(w http.ResponseWriter, r *http.Request) *vcard.VCard {
        vars := mux.Vars(r)
        userID := vars["id"]

        user := getUserByID(userID) // Your function

        card := vcard.New()
        card.AddName(user.FirstName, user.LastName)
        card.AddEmail(user.Email)
        card.AddPhone(user.Phone)

        return card
    })).Methods("GET")

    http.ListenAndServe(":8080", r)
}
```

## Common Patterns

### Error Handling

```go
// Custom error handling across frameworks
func createVCardWithValidation(firstName, lastName, email string) (*vcard.VCard, error) {
    if firstName == "" || lastName == "" {
        return nil, errors.New("first name and last name are required")
    }

    if email != "" && !isValidEmail(email) {
        return nil, errors.New("invalid email format")
    }

    card := vcard.New()
    card.AddName(firstName, lastName)

    if email != "" {
        card.AddEmail(email)
    }

    return card, nil
}

// Use in any framework
func ginHandler(c *gin.Context) {
    card, err := createVCardWithValidation(
        c.Query("first"),
        c.Query("last"),
        c.Query("email"),
    )

    if err != nil {
        c.JSON(400, gin.H{"error": err.Error()})
        return
    }

    ginadapter.SendVCard(c, card)
}
```

### Custom Headers

```go
// Add custom headers in any framework
func addCustomHeaders(card *vcard.VCard) map[string]string {
    return map[string]string{
        "X-VCard-Version":   card.GetVersion(),
        "X-Generated-At":    time.Now().Format(time.RFC3339),
        "Cache-Control":     "no-cache, no-store, must-revalidate",
        "Pragma":           "no-cache",
        "Expires":          "0",
    }
}
```

### Database Integration

```go
// Common database pattern for all frameworks
type ContactService struct {
    db *sql.DB
}

func (cs *ContactService) GetVCard(contactID string) (*vcard.VCard, error) {
    query := `
        SELECT first_name, last_name, email, phone, company, title
        FROM contacts
        WHERE id = ?
    `

    var contact struct {
        FirstName string
        LastName  string
        Email     string
        Phone     string
        Company   string
        Title     string
    }

    err := cs.db.QueryRow(query, contactID).Scan(
        &contact.FirstName,
        &contact.LastName,
        &contact.Email,
        &contact.Phone,
        &contact.Company,
        &contact.Title,
    )

    if err != nil {
        return nil, err
    }

    card := vcard.New()
    card.AddName(contact.FirstName, contact.LastName)
    card.AddEmail(contact.Email)
    card.AddPhone(contact.Phone)
    card.AddOrganization(contact.Company)
    card.AddTitle(contact.Title)

    return card, nil
}
```

## Chi Framework

### Installation

```bash
go get github.com/go-chi/chi/v5
go get github.com/rumendamyanov/go-vcard/adapters/chi
```

### Basic Usage

```go
package main

import (
    "github.com/go-chi/chi/v5"
    "github.com/rumendamyanov/go-vcard"
    chiadapter "github.com/rumendamyanov/go-vcard/adapters/chi"
)

func main() {
    r := chi.NewRouter()

    // Simple contact endpoint
    r.Get("/contact/{name}", chiadapter.VCard(func(w http.ResponseWriter, r *http.Request) *vcard.VCard {
        name := chi.URLParam(r, "name")

        card := vcard.New()
        card.AddName(name, "Doe")
        card.AddEmail(name + "@example.com")

        return card
    }))

    // Contact with query parameters
    r.Get("/contact", chiadapter.VCard(func(w http.ResponseWriter, r *http.Request) *vcard.VCard {
        firstName := r.URL.Query().Get("first")
        lastName := r.URL.Query().Get("last")

        card := vcard.New()
        card.AddName(firstName, lastName)

        if email := r.URL.Query().Get("email"); email != "" {
            card.AddEmail(email)
        }

        if phone := r.URL.Query().Get("phone"); phone != "" {
            card.AddPhone(phone)
        }

        return card
    }))

    http.ListenAndServe(":8080", r)
}
```

### Advanced Chi Example

```go
func setupChiRoutes() chi.Router {
    r := chi.NewRouter()

    // Add middleware
    r.Use(middleware.Logger)
    r.Use(middleware.Recoverer)

    r.Route("/api/v1", func(r chi.Router) {
        // User contact by ID
        r.Get("/users/{id}/vcard", chiadapter.VCard(
            func(w http.ResponseWriter, r *http.Request) *vcard.VCard {
                userID := chi.URLParam(r, "id")
                user := getUserFromDB(userID) // Your DB function

                card := vcard.New()
                card.AddName(user.FirstName, user.LastName)
                card.AddEmail(user.Email)
                card.AddPhone(user.Phone)
                card.AddOrganization(user.Company)

                return card
            },
            chiadapter.Options{
                Filename: func(w http.ResponseWriter, r *http.Request) string {
                    userID := chi.URLParam(r, "id")
                    return fmt.Sprintf("user_%s.vcf", userID)
                },
                ContentDisposition: "attachment",
            },
        ))

        // JSON response endpoint
        r.Get("/users/{id}/contact-json", chiadapter.VCardJSON(
            func(w http.ResponseWriter, r *http.Request) *vcard.VCard {
                userID := chi.URLParam(r, "id")
                user := getUserFromDB(userID)

                card := vcard.New()
                card.AddName(user.FirstName, user.LastName)
                card.AddEmail(user.Email)
                card.AddPhone(user.Phone)

                return card
            },
        ))
    })

    return r
}
```

## Testing Framework Integration

### Unit Testing

```go
func TestGinVCardHandler(t *testing.T) {
    gin.SetMode(gin.TestMode)
    r := gin.Default()

    r.GET("/contact/:name", ginadapter.VCard(func(c *gin.Context) *vcard.VCard {
        name := c.Param("name")
        card := vcard.New()
        card.AddName(name, "Test")
        return card
    }))

    w := httptest.NewRecorder()
    req, _ := http.NewRequest("GET", "/contact/john", nil)
    r.ServeHTTP(w, req)

    assert.Equal(t, 200, w.Code)
    assert.Contains(t, w.Header().Get("Content-Type"), "text/vcard")
    assert.Contains(t, w.Body.String(), "FN:john Test")
}
```

## Next Steps

- [Best Practices](Best-Practices) - Performance and security recommendations
- [API Reference](https://pkg.go.dev/github.com/rumendamyanov/go-vcard) - Complete documentation
- [Examples](../blob/master/examples/) - More implementation examples
