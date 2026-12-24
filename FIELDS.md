# Input and output fields of the ParkWhiz Parking Prices Scraper

The names are the same as in the Actor on Apify.

## Input

| Field | Type | Default | Description |
|---|---|---|---|
| `location` | string | required | Where you want to park: an address, a venue, a neighborhood, a city or an airport in the US or Canada, e.g. Wrigley Field, 233 S Wacker Dr Chicago or O'Hare Airport. The best ParkWhiz match is used. |
| `maxItems` | integer | `100` | Maximum number of parking listings to scrape. |
| `parkingType` | string | `hourly` | Hourly / daily parking, airport parking (the location must be an airport) or monthly parking. One of `hourly`, `airport`, `monthly`. |
| `fromDate` | string | – | Start of the parking, local time, YYYY-MM-DDTHH:mm (e.g. 2027-01-10T10:00). For monthly parking, the first day of the month pass. Leave empty for the default window. |
| `untilDate` | string | – | End of the parking, local time, YYYY-MM-DDTHH:mm, later than the start. Required with `fromDate` for hourly and airport parking; ignored for monthly parking. |
| `sortBy` | string | `recommended` | Order of the results: ParkWhiz's recommended order, the cheapest first, or the closest first. One of `recommended`, `price_low_to_high`, `distance`. |
| `minPrice` | integer | – | Lowest total price for the whole parking window, fees included, in the listing's currency (USD or CAD). Sold-out listings are dropped when a price filter is set. |
| `maxPrice` | integer | – | Highest total price for the whole parking window, fees included, in the listing's currency (USD or CAD). Sold-out listings are dropped when a price filter is set. |
| `amenities` | array | – | Only parking listings that offer all of these amenities. Any of `indoor`, `unobstructed`, `attended`, `valet`, `vehicle_charging`, `handicap`, `security`, `reentry`, `restrooms`. |
| `maxDistanceMeters` | integer | – | Only parking within this straight-line distance of the searched location, in meters (1 mile ≈ 1609 m). |
| `onlyFreeCancellation` | boolean | `false` | Only parking that can be cancelled for free. |

## Output

`a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
A value the site does not show is `null` or empty.

| Field | Type | Description | Example |
|---|---|---|---|
| `listingId` | string | ParkWhiz location ID of the garage, lot or spot. | `12456` |
| `quoteId` | string | ID of the priced parking option (quote) shown for this listing. | `ed86195a-bd2d-4b40-995c-f98b23b4ee21` |
| `name` | string | Parking name. | `425 S. Financial Pl. Garage` |
| `url` | string | Link to the parking page on ParkWhiz. | `https://www.parkwhiz.com/p/chicago-parking/415-s-financial-p…` |
| `bookingUrl` | string | Direct link to book this parking for your time window (monthly: the checkout link for the pass). | `https://www.parkwhiz.com/find_and_book/?location_id=12456&st…` |
| `parkingType` | string | hourly, airport or monthly. | `hourly` |
| `optionName` | string | Name of the parking option, mostly for monthly passes, e.g. 24 Hours; null otherwise. | `Self Covered` |
| `description` | string | Parking description and directions from the operator. | `Affordable and secure undergound garage at One Financial…` |
| `image` | string | Main photo URL. | `https://d2uqqhmijd5j2z.cloudfront.net/files/378539/original/…` |
| `images` | array | All photo URLs, full size. | `https://d2uqqhmijd5j2z.cloudfront.net/files/378539/original/…` |
| `address` | object | Address of the parking. |  |
| `address.street` | string | Street address. | `211 W. Adams St.` |
| `address.street2` | string | Second address line. |  |
| `address.city` | string | City. | `Chicago` |
| `address.state` | string | State or province code, e.g. IL. | `IL` |
| `address.postalCode` | string | ZIP or postal code. | `60606` |
| `address.country` | string | Country code, e.g. US. | `US` |
| `location` | object | GPS coordinates of the entrance. |  |
| `location.latitude` | number | Latitude. | `41.879288461939716` |
| `location.longitude` | number | Longitude. | `-87.63452435734507` |
| `timezone` | string | Time zone of the parking, e.g. America/Chicago. | `America/Chicago` |
| `metroArea` | string | Metro area, e.g. Chicago. | `Chicago` |
| `distanceMeters` | integer | Straight-line distance from the searched location, in meters. | `379` |
| `distanceFeet` | integer | Straight-line distance from the searched location, in feet. | `1244` |
| `rating` | number | Average driver rating, 1-5; null while the parking has no ratings. | `4.63` |
| `reviewCount` | integer | Number of driver ratings. | `333` |
| `totalPrice` | number | Total price for the whole time window, fees included (monthly: price per month); null when sold out. | `16.05` |
| `basePrice` | number | Price before fees; null when sold out. | `15` |
| `feesTotal` | number | Sum of all fees, 0 when there are none; null when sold out. | `1.05` |
| `fees` | array | Fee breakdown. | `{"label": "Platform Fee", "amount": 1.05}` |
| `fees[].label` | string | Name of the fee, e.g. Platform Fee. | `Platform Fee` |
| `fees[].amount` | number | Amount of the fee. | `2.1` |
| `priceCurrency` | string | Currency of all prices, USD or CAD. | `USD` |
| `isCheapest` | boolean | True for ParkWhiz's own cheapest pick of this search. It is not always the listing with the lowest totalPrice, and no listing has it when the filters or maxItems leave that pick out. | `false` |
| `isClosest` | boolean | True for ParkWhiz's own closest pick of this search. | `false` |
| `otherOptions` | array | Other parking options at the same location, e.g. other monthly passes. | `{"quoteId": "2691430e-7e73-4b45-b5be-210d249f91c4", "name":…` |
| `otherOptions[].quoteId` | string | ID of the option. |  |
| `otherOptions[].name` | string | Name of the option. |  |
| `otherOptions[].totalPrice` | number | Total price of the option, fees included; null when sold out. |  |
| `otherOptions[].availability` | string | available, limited or unavailable. |  |
| `availability` | string | available, limited or unavailable. | `limited` |
| `spacesRemaining` | integer | Spaces left when availability is limited; null otherwise. | `5` |
| `isSoldOut` | boolean | True when the parking can't be booked for your window. | `false` |
| `freeCancellation` | boolean | True when the booking can be cancelled for free; null when unknown (sold out). | `true` |
| `cancellationPolicy` | string | Cancellation policy text. | `Anytime Cancellation: Cancel this booking for free up until…` |
| `amenities` | array | Amenities, e.g. Covered, Valet, Electric Car Charging. | `Attended` |
| `requiresLicensePlate` | boolean | Whether the parking pass is validated by license plate. | `false` |
| `searchedLocation` | string | The location the search was resolved to. | `233 S Wacker Dr` |
| `fromDate` | string | Parking start, local time, YYYY-MM-DDTHH:mm. | `2027-03-10T08:00` |
| `untilDate` | string | Parking end, local time, YYYY-MM-DDTHH:mm; null for monthly parking. | `2027-03-10T18:00` |
| `durationHours` | number | Length of the parking window in hours; null for monthly parking. | `10` |
| `scrapedAt` | string | Time of scraping, ISO 8601 UTC. | `2026-12-23T22:59:09Z` |
