[Türkçe](README.md) | English

# Online Billing for a Natural Gas Utility

<p align="center">
  <img src="docs/casio-it-9000.png" alt="Casio IT-9000 handheld terminal with a thermal printer at the top" width="240"><br>
  <sub>Casio IT-9000 with its built-in thermal printer at the top. Product image: Casio.</sub>
</p>

**Case study, 2012.** A gas distribution company moved its field billing from offline to online. Meter readers could
scan a gas meter, get the invoice calculated by the back office over the mobile network, and print it at the
customer's door.

| | |
|---|---|
| **Scale** | Tens of thousands of invoices a month |
| **Device** | Casio IT-9000 rugged handheld: barcode imager, built-in printer, GPS, camera, mobile data |
| **Client** | C#, .NET Compact Framework 3.5, Windows Mobile, native calls through P/Invoke |
| **Back end** | SOAP web services, MS SQL Server and Oracle 11g |
| **My role** | Purchased the terminals; designed and built the client and the server software |

The original handheld client is in [`legacy/`](legacy/), with sensitive values masked. The server side is not part of
this repository.

## The problem

With offline billing, the handheld and the billing system only agree after synchronisation. Until then, a printed
invoice can be based on old data, and the office cannot see what is happening in the field.

Going online fixes that, but moves the difficulty to the device. It has to depend on a mobile connection, talk to
several kinds of hardware, last on a battery, and stay usable for someone standing at a gas meter.

## How it works

```mermaid
flowchart LR
    subgraph T["Casio IT-9000 terminal"]
        UI["Billing client<br/>C# / .NET CF 3.5"]
        HW["Barcode imager, printer,<br/>GPS, camera, GSM module"]
        UI <--> HW
    end
    UI -->|"SOAP over mobile data<br/>or local network"| WS["Billing web service"]
    UI -->|"device licence check"| LS["Licence service"]
    WS --> DB[("Billing system")]
    SUP["Supervisor's phone"] -.->|"SMS commands"| UI
```

### Issuing an invoice

```mermaid
sequenceDiagram
    actor R as Meter reader
    participant T as Terminal
    participant S as Billing service
    R->>T: Pull trigger, scan the meter barcode
    R->>T: Enter the meter index
    T->>T: Check signal strength and input
    T->>S: Meter no, index, terminal and staff IDs
    S->>S: Calculate and record the invoice
    S-->>T: Invoice lines, unpaid invoices, messages to print
    T->>R: Print the invoice on the spot
```

The terminal sends the reading and prints the answer. **All billing calculation stays on the server**, so tariffs and
tax rules live in one place and a price change needs no update in the field.

## What the client does

- **Invoicing:** issue an invoice, reprint the last one, or list and print copies of earlier invoices. If the meter is
  the one just billed, it asks before issuing again.
- **Customer lookup:** by meter or subscriber number, including unpaid invoices.
- **Field notices:** print a notice chosen from a list that the server maintains.
- **Location tracking:** sends the GPS position together with the cell tower ID, every five minutes by default once
  tracking is on.
- **Remote control by SMS:** an authorised phone can start or stop tracking, change its interval, reprint the last
  invoice or restart the terminal. Every incoming message is logged, authorised or not.
- **Photos:** take a picture on site and attach a written note.
- **Access control:** both the device's hardware IDs and the user's login must be accepted. Sign-ins are logged.

## The system around the terminal

- **Field tracking:** terminal GPS positions were followed on Google Maps.
- **Image server:** photos taken with the terminal camera were transferred to a server.
- **Bank integration:** I built the web services for integration with banks and simultaneous bill transfer.

## Design decisions

| Decision | Why | Cost |
|---|---|---|
| Thin client, calculation on the server | One source of truth for prices and tax | No connection, no invoice |
| Configurable trigger buttons | Scan only, look up, or invoice directly, with one hand | More states to handle |
| SMS as a control channel | Does not depend on the data connection or the web service | Trust rests on the sender's number |
| Cell tower ID sent next to GPS | Gives a rough position when GPS has no fix | Low accuracy |
| Mobile module switched on and off by the application, reduced screen backlight | Longer battery life in the field | Extra start-up time |

## What I would do differently today

- **Offline first.** Queue readings on the device and sync them with an idempotency key, instead of requiring a
  connection for every invoice.
- **Real transport security.** HTTPS and a short-lived token per device. The 2012 client used plain HTTP and one
  shared service account.
- **Signed remote commands.** A sender's phone number can be spoofed, so it should not be the only check.
- **Smaller parts.** The main form is over 3,000 lines. Hardware, billing and screens belong in separate layers behind
  interfaces, so the billing flow can be tested without a terminal.
- **Asynchronous calls.** The interface waits while the service responds.

I still work where hardware meets software. For my current approach to device security and testing, see
[MCPWatch](https://github.com/suleymangunel/MCPWatch).

## Firsts in Turkey

- I was the first developer in Turkey to use the Casio IT-9000 in a commercial application.
- I embedded the Turkish lira symbol (₺) in the terminal, on screen and on printouts. We were the first company to do
  it, and others followed the solution. On the invoice, the symbol is character `0xA8` of the `AbakuTLSymSans` font,
  printed for the daily spend and the invoice total: [`AnaFRM.cs`](legacy/OFMC/AnaFRM.cs#L1165-L1166).

  ```csharp
  g.DrawString(((char)0xA8).ToString(), new Font("AbakuTLSymSans", 13 - 1, FontStyle.Regular), ...); // invoice total
  ```

## Repository layout

| Path | Content |
|---|---|
| [`legacy/OFMC`](legacy/OFMC) | The handheld client |
| [`legacy/OFMC/AnaFRM.cs`](legacy/OFMC/AnaFRM.cs) | Main screen: invoicing, printing, GPS, SMS, camera |
| [`legacy/OFMC/LoginFRM.cs`](legacy/OFMC/LoginFRM.cs) | Device and user sign-in |
| [`legacy/OFMC/Program.cs`](legacy/OFMC/Program.cs) | Start-up, mobile module, keys and keyboard light |
| [`legacy/OFMC/Web References`](legacy/OFMC/Web%20References) | Service contracts (WSDL) |
| [`legacy/OFMCSetup`](legacy/OFMCSetup) | Installer project |

The code is published for reference and carries no open-source licence. See [`legacy/README.en.md`](legacy/README.en.md) for
what was changed before publishing.

## Author

**Süleyman Günel** has been writing software since the 1990s. In February 1994, TÜBİTAK (the Scientific and
Technological Research Council of Turkey) named him Teenage Programmer of the Month.
[suleymangunel.com](https://suleymangunel.com) · [LinkedIn](https://www.linkedin.com/in/suleymangunel) ·
[GitHub](https://github.com/suleymangunel)
