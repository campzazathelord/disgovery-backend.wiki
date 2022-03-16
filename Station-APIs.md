# **Station APIs**

Station APIs are involved with calling, searching, or fetching the data from the bus or train stations or stops.

> Each API is assigned with its own API code which is not shown here.

---

## **Get Nearby Stations**

The API returns nearby stations and lines which are in service at that time.

### Endpoint

```
GET /station/nearby
```

### Example

```
/station/nearby?lat=13.7638944&lng=100.4709853&radius=3000
```

### Required Query Parameter

| Key      | Data type | Required | Description                                    |
| -------- | --------- | -------- | ---------------------------------------------- |
| `lat`    | `number`  | yes      | Latitude at the centre of the queried radius.  |
| `lng`    | `number`  | yes      | Longitude at the centre of the queried radius. |
| `radius` | `number`  | yes      | The radius to search for nearby stations.      |

### Response

The response is the type of `NearbyStation[]`.

### Type `NearbyStation`

| Key           | Data type                                        | Required | Description                                                            |
| ------------- | ------------------------------------------------ | -------- | ---------------------------------------------------------------------- |
| `name`        | [`Name`](#type-name)                             | yes      | Name of the nearby station                                             |
| `id`          | `string`                                         | yes      | Stop ID of the nearby station                                          |
| `code`        | `string`                                         | yes      | Stop code of the nearby station                                        |
| `coordinates` | [`Coordinates`](#type-coordinates)               | yes      | Coordinates of the nearby station                                      |
| `lines`       | [`NearbyStationLine[]`](#type-nearbystationline) | yes      | Coordinates of the nearby station                                      |
| `distance`    | `number`                                         | yes      | Distance in metres from the supplied coordinates to the nearby station |

### Type `Name`

| Key  | Data type | Required | Description              |
| ---- | --------- | -------- | ------------------------ |
| `en` | `string`  | yes      | English name of the stop |
| `th` | `string`  | yes      | Thai name of the stop    |

### Type `Coordinates`

| Key   | Data type | Required | Description |
| ----- | --------- | -------- | ----------- |
| `lat` | `number`  | yes      | Latitude    |
| `lng` | `number`  | yes      | Longitude   |

### Type `NearbyStationLine`

| Key           | Data type                                                            | Required | Description                                                                                       |
| ------------- | -------------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------- |
| `route_id`    | `string`                                                             | yes      | Route ID of the line                                                                              |
| `trip_id`     | `string`                                                             | yes      | Trip ID of the line                                                                               |
| `route_name`  | [`RouteName`](#type-routename)                                       | yes      | The name of the route                                                                             |
| `route_type`  | `enum('0', '1', '2', '3', '4', '5', '6', '7', '11', '12')`           | yes      | The type of the route. See `routes.route_type` in the database documentation for more information |
| `route_color` | `string`                                                             | yes      | Hexadecimal code of the colour of the route                                                       |
| `headsign`    | `string`                                                             | yes      | The headsign of the trip                                                                          |
| `destination` | [`NearbyStationLineDestination`](#type-nearbystationlinedestination) | yes      | The destination of the trip                                                                       |
| `arriving_in` | `number`                                                             | yes      | The duration, in seconds, that the next train or bus will arrive                                  |

### Type `RouteName`

| Key          | Data type | Required | Description             |
| ------------ | --------- | -------- | ----------------------- |
| `short_name` | `string`  | yes      | Short name of the route |
| `long_name`  | `string`  | yes      | Long name of the route  |

### Type `NearbyStationLineDestination`

| Key    | Data type            | Required | Description                          |
| ------ | -------------------- | -------- | ------------------------------------ |
| `name` | [`Name`](#type-name) | yes      | Name of the destination station      |
| `id`   | `string`             | yes      | Stop ID of the destination station   |
| `code` | `string`             | yes      | Stop code of the destination station |

### Example Response

```json
{
    "status": {
        "status": 200,
        "message": "OK"
    },
    "data": [
        {
            "name": {
                "en": "Bang Khun Non",
                "th": "บางขุนนนท์"
            },
            "id": "MRT_BL04",
            "code": "BL04",
            "coordinates": {
                "lat": "13.763332594247400",
                "lng": "100.473351986650000"
            },
            "lines": [
                {
                    "route_id": "MRT_BLUE",
                    "trip_id": "MRT_BLUE_WD_BL02_BL38",
                    "route_name": {
                        "short_name": "Blue",
                        "long_name": "MRT Blue Line"
                    },
                    "route_type": "1",
                    "headsign": "To Lak Song",
                    "route_color": "1E4F6F",
                    "destination": {
                        "id": "MRT_BL38",
                        "name": {
                            "en": "Lak Song",
                            "th": "หลักสอง"
                        },
                        "code": "BL38"
                    },
                    "arriving_in": 121
                },
                ...
            ],
            "distance": 263.1300265381042
        },
        ...
    ]
}
```
-------