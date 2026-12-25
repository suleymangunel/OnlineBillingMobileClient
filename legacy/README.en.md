[Türkçe](README.md) | English

# Legacy source (2012)

The original handheld client, kept as it was written, apart from the changes below. Identifiers, comments and screen
texts are in Turkish.

**Changed before publishing**

- Service user name and password, server addresses, a phone number and the company name are replaced with placeholders.
- The company logo and the invoice template are replaced with grey images.
- Compiled files and build output are removed.

**Building it.** This is not expected to build or run as it is. It needs Visual Studio 2008 with the Windows Mobile
SDK, Casio's device libraries, an IT-9000 terminal, and the server side, which is not published.

**Third-party code.** `RIL.cs` is based on code by [Dale Lane](http://dalelane.co.uk/blog/?p=241), and `GMM.cs` on code
by Neil Young, as credited in the files.

**A few Turkish names**

| In the code | Meaning |
|---|---|
| `FaturaKes` | Issue an invoice |
| `FaturaYaz` | Print an invoice |
| `Suret` | Copy of an issued invoice |
| `Abone`, `Sayaç`, `Endeks` | Subscriber, meter, meter index |
| `Bildirim` | Notice |
| `BilgiAl` | Look up a customer |
