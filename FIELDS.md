# Output fields of the ParkWhiz Parking Prices Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.

| Field | Type | Description | Example |
|---|---|---|---|
| `listingId` | string | ParkWhiz location ID of the garage, lot or spot | `12456` |
| `quoteId` | string | ID of the priced parking option (quote) shown for this listing | `ed86195a-bd2d-4b40-995c-f98b23b4ee21` |
| `name` | string | Parking name | `425 S. Financial Pl. Garage` |
| `url` | string | Link to the parking page on ParkWhiz | `https://www.parkwhiz.com/p/chicago-parking/415-s-financial-p…` |
| `bookingUrl` | string | Direct link to book this parking for your time window (monthly: the checkout link for the pass) | `https://www.parkwhiz.com/find_and_book/?location_id=12456&st…` |
| `parkingType` | string | `hourly`, `airport` or `monthly` | `hourly` |
| `optionName` | string | Name of the parking option, mostly for monthly passes (e.g. `24 Hours`, `Nights & Weekends`); `null` otherwise | `Self Covered` |
| `description` | string | Parking description and directions from the operator | `Affordable and secure undergound garage at One Financial…` |
| `image` | string | Main photo URL | `https://d2uqqhmijd5j2z.cloudfront.net/files/378539/original/…` |
| `images` | array | All photo URLs, full size | `https://d2uqqhmijd5j2z.cloudfront.net/files/378539/original/…` |
| `address` | object | `street`, `street2`, `city`, `state`, `postalCode`, `country` |  |
| `location` | object | `latitude` and `longitude` of the entrance |  |
| `timezone` | string | Time zone of the parking, e.g. `America/Chicago` | `America/Chicago` |
| `metroArea` | string | Metro area, e.g. `Chicago` | `Chicago` |
| `distanceMeters` | integer | Straight-line distance from the searched location, in meters | `379` |
| `distanceFeet` | integer | The same distance in feet | `1244` |
| `rating` | number | Average driver rating, 1–5; `null` while the parking has no ratings | `4.63` |
| `reviewCount` | integer | Number of driver ratings | `333` |
| `totalPrice` | number | Total price for the whole time window, fees included (monthly: price per month); `null` when sold out | `16.05` |
| `basePrice` | number | Price before fees; `null` when sold out | `15` |
| `feesTotal` | number | Sum of all fees (`0` when there are none); `null` when sold out | `1.05` |
| `fees` | array | Fee breakdown: `label` and `amount` of each fee | `{"label": "Platform Fee", "amount": 1.05}` |
| `priceCurrency` | string | Currency of all prices, `USD` or `CAD` | `USD` |
| `isCheapest` | boolean | ParkWhiz's cheapest pick of this search | `false` |
| `isClosest` | boolean | ParkWhiz's closest pick of this search | `false` |
| `otherOptions` | array | Other parking options at the same location (e.g. other monthly passes): `quoteId`, `name`, `totalPrice`, `availability` | `{"quoteId": "2691430e-7e73-4b45-b5be-210d249f91c4", "name":…` |
| `availability` | string | `available`, `limited` or `unavailable` | `limited` |
| `spacesRemaining` | integer | Spaces left when availability is `limited`; `null` otherwise | `5` |
| `isSoldOut` | boolean | `true` when the parking can't be booked for your window | `false` |
| `freeCancellation` | boolean | `true` when the booking can be cancelled for free; `null` when unknown (sold out) | `true` |
| `cancellationPolicy` | string | Cancellation policy text | `Anytime Cancellation: Cancel this booking for free up until…` |
| `amenities` | array | Amenities, e.g. `Covered`, `Attended`, `Valet`, `Electric Car Charging`, `Accessible`, `Reentry Allowed` | `Attended` |
| `requiresLicensePlate` | boolean | Whether the parking pass is validated by license plate | `false` |
| `searchedLocation` | string | The location the search was resolved to | `233 S Wacker Dr` |
| `fromDate` | string | Parking start, local time, `YYYY-MM-DDTHH:mm` | `2027-03-10T08:00` |
| `untilDate` | string | Parking end, local time; `null` for monthly parking | `2027-03-10T18:00` |
| `durationHours` | number | Length of the parking window in hours; `null` for monthly parking | `10` |
| `scrapedAt` | string | Time of scraping, ISO 8601 UTC | `2026-12-23T22:59:09Z` |
