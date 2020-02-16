## Compute the xc score of the flight and check for airspace infractions

```
igclib xc --flight example_flight.igc -- airspace example_openair.txt --output flight.json
```

This command generates the file `flight.json`.

```
$ cat flight.json
{
    "pilot": "Téo Bouvard",
    "xc_info": {
        "distance": 265.878,
        "score": 372.2292,
        "style": "FAI Triangle"
    },
    "infractions": {
        "COEUR PARC ECRINS": [
            {
                "agl": 0,
                "alt": 2977,
                "lat": 44.63385,
                "lon": 6.900733333333333
            },
            ...
        ]
    }
}
```