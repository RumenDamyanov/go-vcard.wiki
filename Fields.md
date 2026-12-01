# 📝 Fields

`AddName` takes the given name and the family name. `AddMiddleName`, `AddPrefix`, and `AddSuffix` set the other name parts.

`AddEmail`, `AddPhone`, and `AddURL` append a value. Pass a type when you need one:

```go
card.AddEmail("jane@company.com", vcard.EmailWork)
card.AddPhone("+1-555-123-4567", vcard.PhoneWork)
card.AddURL("https://example.com", vcard.URLWork)
```

An address with an extended street uses `AddAddressExtended`. `AddAddress` is street, city, state, postal code, country, then an optional type.

`AddOrganization`, `AddDepartment`, `AddTitle`, and `AddRole` fill the organization. `AddPhoto` stores a URL or a data string. `AddPhotoFromFile` reads a file and returns an error. `AddNote`, `AddBirthday`, and `AddAnniversary` set those properties. `AddCustomProperty` adds an `X-` field.
