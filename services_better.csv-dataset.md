### Interesting columns in `services_better.csv`

| Column name | Info |
|:--|:--|
| `address_zip` | ZIP code (no leading zeroes, for example `100` should really be `00100`) |
| `location` | Place coordinates inside a JSON object. Example:`{'type': 'Point', 'coordinates': [24.942287, 60.16777]}` |
| `services` | Service type (restaurant, shopping, venues etc.)- Inside a JSON object. Example: `[{'clarification': None, 'name': {'fi': 'ravintolat', 'sv': 'restauranger', 'en': 'restaurants'}, 'period': None, 'id': 577}]` |
| `street_address` | Street address. Inside a JSON object. In Finnish and Swedish, if available. Example: `{'fi': 'Kallvikinniementie 6', 'sv': 'Kallviksuddsvägen 6'}` |
