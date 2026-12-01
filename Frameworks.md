# 🧩 Frameworks

The Gin, Echo, Fiber, and Chi adapters expose `VCard` and `VCardJSON`. `VCard` writes `text/vcard`. The handler function returns the card.

```go
import ginadapter "go.rumenx.com/vcard/adapters/gin"

r.GET("/contact.vcf", ginadapter.VCard(func(c *gin.Context) *vcard.VCard {
    card := vcard.New()
    card.AddName("John", "Doe")
    return card
}))
```

`CreateFromParams` on Echo and Fiber, and `FromParams` on Gin, build a card from request parameters. Check the adapter you import. The parameter names are the ones that adapter reads.

Runnable servers are in `examples/gin-adapter`, `examples/echo-adapter`, `examples/fiber-adapter`, and `examples/chi-adapter`.
