# 🏷️ Versions

`New()` creates a vCard 3.0 document. `SetVersion(vcard.Version40)` or `NewWithVersion(vcard.Version40)` switches to 4.0.

```go
card := vcard.NewWithVersion(vcard.Version40)
```

`Validate()` requires a first name or a last name, and it rejects an empty email address or an empty phone number. `IsValid` is the boolean form. `Clone` copies the card. `Reset` clears it.
