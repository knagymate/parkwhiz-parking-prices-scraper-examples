# ParkWhiz Parking Prices Scraper: Python & JavaScript examples

Download parking prices and availability on ParkWhiz for any address, venue or airport in the US and Canada as JSON, CSV or Excel. Works for hourly, airport and monthly parking.

ParkWhiz is a parking marketplace where drivers reserve a space in advance.

These examples use the [ParkWhiz Parking Prices Scraper](https://apify.com/knagymate/parkwhiz-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by ParkWhiz.

## What you get

- **Total price** for your parking window, with the base price and every fee listed separately (`totalPrice`, `basePrice`, `fees`)
- **Availability**, spaces left when they are limited, and a sold-out flag (`availability`, `spacesRemaining`, `isSoldOut`)
- **Distance** from the searched place in meters and feet (`distanceMeters`, `distanceFeet`)
- **Free cancellation**, cancellation policy and amenities such as covered, valet or EV charging (`freeCancellation`, `cancellationPolicy`, `amenities`)
- **Driver rating** and number of ratings (`rating`, `reviewCount`)
- **Address, coordinates**, photo links and a booking link (`address`, `location`, `images`, `bookingUrl`)
- **Hourly, airport and monthly parking** (`parkingType`)
- **Filters and sorting** by price, distance, amenities and free cancellation (`maxPrice`, `maxDistanceMeters`, `amenities`, `sortBy`)

[FIELDS.md](FIELDS.md) describes every input and output field, with types, defaults and allowed values. [sample/sample.csv](sample/sample.csv) has 57 real rows.

## Who it is for

- **Parking operators:** compare your rates and fees with the garages around you
- **Event venues and organizers:** see what parking costs near the venue on an event day and how much is sold out
- **Travel and mobility apps:** add airport and city parking prices to trip planners
- **Offices and commuters:** compare day rates with monthly passes near one address

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

Needs Python 3.10 or newer: `apify-client` 3 doesn't install on older versions, such as the Python 3.9 that comes with macOS.

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "location": "233 S Wacker Dr, Chicago",
    "maxItems": 20
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/parkwhiz-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("name"), item.get("totalPrice"), item.get("priceCurrency"), item.get("distanceMeters"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  location: "233 S Wacker Dr, Chicago",
  maxItems: 20
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/parkwhiz-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.name, item.totalPrice, item.priceCurrency, item.distanceMeters);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own. Every example stops at 50 parking listings or fewer.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Find cheap parking near an office | A 10-hour workday around one Chicago address: cheapest first, at most 25 dollars with fees and at most 700 meters away. | [cheap-parking-near-office.json](examples/cheap-parking-near-office.json) | [Run it](https://apify.com/knagymate/parkwhiz-scraper) |
| Check event parking around an arena | Saturday evening around Madison Square Garden, closest first. Sold-out garages stay in the list, so you also see demand. | [event-parking.json](examples/event-parking.json) | [Run it](https://apify.com/knagymate/parkwhiz-scraper) |
| Compare airport parking for a trip | Lots, garages and hotel parking near LAX for a trip of five days and ten hours, cheapest first. The price covers the whole trip. | [airport-parking.json](examples/airport-parking.json) | [Run it](https://apify.com/knagymate/parkwhiz-scraper) |
| Compare monthly parking passes | Monthly passes near Times Square with the pass name, the price per month and the other passes of the same garage. | [monthly-passes.json](examples/monthly-passes.json) | [Run it](https://apify.com/knagymate/parkwhiz-scraper) |
| Find garages with EV charging | Only parking with electric car charging and free cancellation near the Chicago Theatre, for a workday. | [ev-charging.json](examples/ev-charging.json) | [Run it](https://apify.com/knagymate/parkwhiz-scraper) |
| Monitor prices and sold-out parking | No dates, so every run looks at 10:00 to 14:00 seven days ahead. Schedule it daily to build a history around TD Garden in Boston. | [availability-monitoring.json](examples/availability-monitoring.json) | [Run it](https://apify.com/knagymate/parkwhiz-scraper) |

## Integrations

- **Make, Zapier and n8n**: send new parking prices to Google Sheets, Slack or Airtable.
- **Webhooks**: update your own app when a run finishes.
- **Apify API**: start one run per venue from your own code, as in the scripts above.
- **AI agents**: let an assistant look for parking through the [Apify MCP server](https://mcp.apify.com).

## FAQ

**What are the limits?** One location in the US or Canada per run. The Actor returns up to 100 parking listings by default; `maxItems` changes that. A search can return fewer: in the example runs, hourly and monthly results were within about 800 meters of the searched place.

**Are fees included?** Yes. `totalPrice` includes the fees for the whole parking window, and `basePrice`, `feesTotal` and `fees` show the parts. For monthly parking it is the price per month. Prices are in US or Canadian dollars, see `priceCurrency`.

**How do I search an airport?** Set `parkingType` to `airport` and use the airport code, for example `LAX` or `ORD`. A longer name can match another place, so check `searchedLocation` in the results.

**Does `isCheapest` mark the lowest price?** Not always. It is ParkWhiz's own cheapest pick of the search, and no row has it when your filters or `maxItems` leave that pick out. For the lowest total price, set `sortBy` to `price_low_to_high`.

**Why do some rows have no price?** They are sold out for your window: `isSoldOut` is true and the price fields are empty. Set `minPrice` or `maxPrice` to leave them out.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of ParkWhiz and with the privacy laws that apply to you.

## Related Actors by the same author

- [Turo Vehicle Listings Scraper](https://apify.com/knagymate/apify-turo-scraper): rental car listings on Turo, with daily prices, location and host details.
- [Hotwire Hotel Scraper](https://apify.com/knagymate/hotwire-scraper): hotel prices, Hot Rate deals and availability on Hotwire for any travel dates.
- [Agoda Hotel Scraper](https://apify.com/knagymate/fast-agoda-scraper): hotel prices, discounts and availability on Agoda for any city and travel dates.

## Support

Found a bug or need another field? Open an issue on the [Issues tab of the Actor](https://apify.com/knagymate/parkwhiz-scraper/issues). The [Store page](https://apify.com/knagymate/parkwhiz-scraper) also shows the current price.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
