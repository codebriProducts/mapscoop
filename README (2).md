# MapScoop

**Extract Google Maps business listings into Excel — in one click.**

MapScoop is a Chrome extension that collects business details from Google Maps search results and exports them to an `.xlsx` spreadsheet. It is built for lead generation, local market research, and outreach lists.

## What it extracts

| Field | Description |
|---|---|
| Name | Business name |
| Category | Business type (e.g. Restaurant, Dentist) |
| Phone | Phone number |
| Address | Full address |
| Website | Business website |
| Price Range | If shown on Maps |
| Rating | Star rating |
| Reviews | Number of reviews |
| Google Maps Link | Direct link to the listing |

## How to use

1. Install MapScoop from the Chrome Web Store.
2. Open [Google Maps](https://www.google.com/maps) and search for something, e.g. `dentists in Lucknow`.
3. Click the MapScoop icon in the Chrome toolbar.
4. Set the maximum number of results and click **Start Extract**.
5. Stay on the Maps tab while it runs. Progress is shown in the popup and in a box at the bottom-left of the page.
6. Click **Download Excel (.xlsx)** to save `maps_data.xlsx`.

You can press **Stop** at any time and still download what was collected so far.

## Plans

| | Free | Pro |
|---|---|---|
| Extractions | 3 total | Unlimited |
| Results per extraction | Up to 20 | Up to 500 |
| Price | $0 | $3 / month, cancel anytime |

Pro is a monthly subscription. After purchase you receive a license key by email; paste it into the extension and click **Activate License**. Payments are processed by [Dodo Payments](https://dodopayments.com).

## Privacy

MapScoop runs in your browser. Extracted data stays on your device and is never sent to the developer. See the full [Privacy Policy](MapScoopPrivacy.md).

## Permissions

| Permission | Why it is needed |
|---|---|
| `storage` | Saves extracted rows, your free-run counter, and your license status locally |
| `activeTab` | Lets the popup talk to the Google Maps tab you are on |
| `https://live.dodopayments.com/*` | Verifies Pro license keys |
| Google Maps pages | The content script runs only on Google Maps to read listings |

## Troubleshooting

- **"Reload the Maps page (F5) and try again"** — refresh the Maps tab after installing or updating the extension.
- **"Search for something on Google Maps first"** — run a search so the results list appears on the left side.
- **"No data could be read"** — Google Maps may have changed its layout. Reload and retry, or contact support.
- **License issues** — see [SUPPORT.md](SUPPORT.md).

## Support

Questions, bugs, or billing help: see [SUPPORT.md](SUPPORT.md) or open an [issue](../../issues) on this repository.

## Disclaimer

MapScoop is an independent tool and is not affiliated with, endorsed by, or sponsored by Google. "Google Maps" is a trademark of Google LLC. You are responsible for using extracted data in compliance with Google's Terms of Service and all applicable laws, including data-protection and anti-spam regulations.

## License

Copyright © 2026 MapScoop. All rights reserved.
