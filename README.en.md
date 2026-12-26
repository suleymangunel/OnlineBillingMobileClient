[Türkçe](README.md) | English

# Online Billing for a Natural Gas Utility

<p align="center">
  <img src="docs/casio-it-9000.png" alt="Casio IT-9000 handheld terminal with a thermal printer at the top" width="240"><br>
  <sub>Casio IT-9000 with its built-in thermal printer at the top. Product image: Casio.</sub>
</p>

In 2012 I moved a natural gas company's field billing from offline to online. I bought the Casio IT-9000 handhelds, then
designed and wrote both the client that runs on them and the server software behind it.

In practice it worked like this: the meter reader scanned the barcode on the meter and typed in the index, the back
office calculated the invoice and sent it back over the mobile network, and it was printed at the customer's door. Tens
of thousands of invoices a month went out this way.

| | |
|---|---|
| **Device** | Casio IT-9000: barcode imager, built-in printer, GPS, camera, mobile data |
| **Client** | C#, .NET Compact Framework 3.5, Windows Mobile, native calls through P/Invoke |
| **Server** | SOAP web services, MS SQL Server and Oracle 11g |

The code that ran on the handheld is in [`legacy/`](legacy/), with the sensitive bits masked. The server side isn't in
this repository.

## Why I bothered

Before this, we ran on another company's offline system and paid them licence and support fees every month. By writing our
own, I freed the company from that cost.

It wasn't only about money, though. When we worked offline, the handheld and the billing system only agreed after a sync.
Until then a printed invoice could be based on old data, and the office couldn't see what was going on in the field.

Going online fixes that, but it puts the weight on the device. It needs a mobile connection, talks to a lot of hardware
at once and runs on a battery. And the person using it is standing in front of a gas meter. I kept all of that in mind
while writing the client.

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

### How an invoice gets issued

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

The terminal sends the reading and prints whatever comes back, that's all. **I kept all the calculation on the server on
purpose.** Tariffs and tax rules live in one place, and nobody has to touch the devices in the field when a price
changes.

## What I put in the client

- **Invoicing:** it issues invoices, reprints the last one, and lists earlier ones to print copies. I added a
  confirmation so the same meter doesn't get billed twice in a row by accident.
- **Customer lookup:** search by meter or subscriber number. Unpaid invoices come up too.
- **Field notices:** the list comes from the server, the reader picks one and prints it.
- **Location tracking:** sends the GPS position along with the cell tower ID, every five minutes by default when
  tracking is on.
- **Remote control by SMS:** from an authorised phone you can start or stop tracking, change its interval, reprint the
  last invoice or even restart the terminal. I log every incoming message, authorised or not.
- **Photos:** the reader can take a picture on site and add a note to it.
- **Access control:** I check both the device's hardware IDs and the user. Sign-ins are logged as well.

## Screens

The client I wrote in 2012, running in the Windows Mobile emulator. I replaced the Casio hardware and the server with
stand-ins, and the customer data is made up. The interface is in Turkish.

| Customer details | Looking up | Unpaid invoices | Field notices |
|:---:|:---:|:---:|:---:|
| <img src="docs/screens/customer.png" alt="Details of a sample customer looked up by meter number" width="200"> | <img src="docs/screens/searching.png" alt="The screen turns grey while waiting for the server" width="200"> | <img src="docs/screens/unpaid-invoices.png" alt="List of the customer's unpaid invoices" width="200"> | <img src="docs/screens/notices.png" alt="List for choosing the notice to print" width="200"> |

## Beyond the handheld

The work didn't end with the terminal. I made the terminals' GPS positions trackable on Google Maps and had the photos
from their cameras transferred to an image server. I also built the web services for bank integration and simultaneous
bill transfer.

## Decisions I made, and what they cost

| What I did | Why | What it cost |
|---|---|---|
| Kept the calculation on the server and the client thin | One source of truth for prices and tax | No connection, no invoice |
| Made the trigger buttons configurable | Scan, look up or invoice directly with one hand | More states for me to handle |
| Chose SMS for remote commands | I could reach a terminal even without the data connection or web service | Trust rests on the sender's number |
| Sent the cell tower ID next to GPS | At least a rough position when GPS has no fix | Low accuracy |
| Switched the mobile module on and off from the app, dimmed the backlight | Make the battery last longer in the field | A slightly longer start-up |

## What I'd do differently today

- **It would work offline first.** I wouldn't require a connection for every invoice. I'd queue readings on the device
  and sync them later with an idempotency key.
- **I'd protect the traffic properly.** HTTPS and a short-lived token per device. The 2012 client used plain HTTP and one
  shared service account.
- **I'd sign the remote commands.** A sender's number can be spoofed, so I wouldn't rely on it alone.
- **I'd split the code up.** Yes, the main form is over 3,000 lines. I'd put hardware, billing and screens in separate
  layers behind interfaces, so I could test the billing flow without a terminal in my hand.
- **I'd make the service calls asynchronous.** Right now the screen waits until the server answers.

I still love working where hardware meets software. If you're curious how I approach device security and testing these
days, have a look at [MCPWatch](https://github.com/suleymangunel/MCPWatch).

## Firsts in Turkey

There are two things in this project I'm proud of:

- I was the first in Turkey to put the Casio IT-9000 to commercial use, at the company I worked for. The device wasn't on sale in
  Turkey yet, and it hadn't even been released in its finished form. I asked Casio's Turkish distributor for a prototype,
  and that's how it started. Later, other distribution companies got in touch with us too.
- I embedded the Turkish lira symbol (₺) in the terminal, so we could use it both on screen and on printouts. We were the
  first company to do it, and others followed. On the invoice it's character `0xA8` of the `AbakuTLSymSans` font, printed
  next to the daily spend and the invoice total: [`AnaFRM.cs`](legacy/OFMC/AnaFRM.cs#L1165-L1166).

  ```csharp
  g.DrawString(((char)0xA8).ToString(), new Font("AbakuTLSymSans", 13 - 1, FontStyle.Regular), ...); // invoice total
  ```

## Where things are

| Path | What's in it |
|---|---|
| [`legacy/OFMC`](legacy/OFMC) | The handheld client |
| [`legacy/OFMC/AnaFRM.cs`](legacy/OFMC/AnaFRM.cs) | Main screen: invoicing, printing, GPS, SMS, camera |
| [`legacy/OFMC/LoginFRM.cs`](legacy/OFMC/LoginFRM.cs) | Device and user sign-in |
| [`legacy/OFMC/Program.cs`](legacy/OFMC/Program.cs) | Start-up, mobile module, keys and keyboard light |
| [`legacy/OFMC/Web References`](legacy/OFMC/Web%20References) | Service contracts (WSDL) |
| [`legacy/OFMCSetup`](legacy/OFMCSetup) | Installer project |

I'm sharing the code so you can read it; it has no open-source licence. What I changed before publishing, and the two
files that build on other people's code, are listed in [`legacy/README.en.md`](legacy/README.en.md).

## About me

I'm Süleyman Günel. I've been writing software since the 1990s. In February 1994, TÜBİTAK (the Scientific and
Technological Research Council of Turkey) named me Teenage Programmer of the Month.

[suleymangunel.com](https://suleymangunel.com) · [LinkedIn](https://www.linkedin.com/in/suleymangunel) ·
[GitHub](https://github.com/suleymangunel)
