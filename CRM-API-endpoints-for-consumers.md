# CRM API endpoints for consumers

## Base URL

- DEV: https://dev.controlauto.net/api/cms
- STAGE: https://staging.controlauto.net/api/cms

The `/cms` route will contain every those endpoints which can be used by consumers.

## Authentication

Consumers as third-party apis can authorise themselves in the CRM API by a JWT token as Bearer authorisation header. 

`Authorization: Bearer ..............................`

Every consumer has an own, never expired api key (jwt token).

*Of course these api keys could be replaced in the future by the super admin.*

## Update company limits and account manager

`PUT /companies/:foreignCompanyId/subscriptions`

`foreignCompanyId` is the Dubicars id.

Request body fields:

| Field                   | Type      | Allow `null` | Opt/Req  | Note                                 |
|-------------------------|-----------|--------------|----------|--------------------------------------|
| `synced_items_limit`    | `Integer` | yes          | Optional | `null` means: there's no limit       |
| `featured_items_limit`  | `Integer` | yes          | Optional | `null` means: there's no limit       |
| `photo_session_limit`   | `Integer` | yes          | Optional | `null` means: there's no limit       |
| `synced_items_count`    | `Integer` | yes          | Optional | `null` means: there's no valid value |
| `featured_items_count`  | `Integer` | yes          | Optional | `null` means: there's no valid value |
| `photo_session_count`   | `Integer` | yes          | Optional | `null` means: there's no valid value |
| `account_manager_id`    | `String`  | yes          | Optional | Empty string is not allowed          |
| `account_manager_name`  | `String`  | yes          | Optional | Empty string is not allowed          |
| `account_manager_phone` | `String`  | yes          | Optional | Empty string is not allowed          |
| `account_manager_email` | `String`  | yes          | Optional | Empty string is not allowed          |

The `account_manager_id` is `String`, because we need to handle any consumer's foreign ids, not only Dubicars.

Response:

```json
{
  "foreign_item_id": "1792",
  "sync_by_default": true,
  "account_manager_id": "1",
  "account_manager_name": "amassi",
  "account_manager_phone": "+971553668832",
  "account_manager_email": "test@test.com",
  "synced_items_limit": 10,
  "featured_items_limit": 10,
  "photo_session_limit": 10,
  "synced_items_count": 10,
  "featured_items_count": 10,
  "photo_session_count": 10
}
```

### Examples

#### Setting account manager

`PUT /companies/1792/subscriptions`
```json
{
  "account_manager_id": "1",
  "account_manager_name": "amassi",
  "account_manager_phone": "+971553668832",
  "account_manager_email": "test@test.com"
}
```

## Getting all vehicles of a company

`GET /companies/:foreignCompanyId/vehicles`

`foreignCompanyId` is the Dubicars id.

### Example

`GET /companies/1792/vehicles`

```json
[
  {
    "id": 1,
    "photos": [
      "f555a0e0-70d7-11e9-80e6-3f9b41652d22",
      "f555a0e1-70d7-11e9-80e6-3f9b41652d22",
      "f555a0e2-70d7-11e9-80e6-3f9b41652d22",
      "f555a0e3-70d7-11e9-80e6-3f9b41652d22",
      "f555a0e4-70d7-11e9-80e6-3f9b41652d22",
      "f555a0e5-70d7-11e9-80e6-3f9b41652d22"
    ],
    "year": 2009,
    "mileage": 180000,
    "price": 350000,
    "export_status": "can_be_exported",
    "spec": "gcc",
    "description_eng": "",
    "description_ara": "",
    "active" : true,
    "finance": true,
    "company_id": 1,
    "showroom_id": 1,
    "make_id": 93,
    "model_id": 1470,
    "color_id": 162,
    "interior_color_id": 165,
    "gearbox_id": 9,
    "body_type_id": 104,
    "mechanical_condition_id": 16,
    "body_condition_id": 16,
    "fuel_type_id": 25,
    "cylinder_id": 17,
    "door_id": 5,
    "seat_id": 5,
    "wheel_id": 16,
    "company": {
      "id": 1,
      "name": "Demo company"
    },
    "showroom": {
      "id": 1,
      "name": "Demo showroom 1"
    },
    "make": {
      "id": 93,
      "name": "Skoda",
      "name_ar": ""
    },
    "model": {
      "id": 1470,
      "name": "Octavia",
      "name_ar": ""
    },
    "color": {
      "id": 162,
      "name": "Brown",
      "name_ar": "بني"
    },
    "interior_color": {
      "id": 165,
      "name": "Grey",
      "name_ar": "رصاصي"
    },
    "gearbox": {
      "id": 9,
      "name": "Manual",
      "name_ar": "عادي"
    },
    "body_type": {
      "id": 104,
      "name": "Other",
      "name_ar": "اخرى"
    },
    "mechanical_condition": {
      "id": 16,
      "name": "Perfect inside and out",
      "name_ar": "بحالة ممتازة"
    },
    "body_condition": {
      "id": 16,
      "name": "Perfect inside and out",
      "name_ar": "ممتازة من الداخل والخارج"
    },
    "fuel_type": {
      "id": 25,
      "name": "Gasoline",
      "name_ar": "بترول"
    },
    "cylinder": {
      "id": 17,
      "name": "Unknown",
      "name_ar": "غير معروف"
    },
    "door": {
      "id": 5,
      "name": "5",
      "name_ar": "5 ابواب"
    },
    "seat": {
      "id": 5,
      "name": "5",
      "name_ar": "5"
    },
    "wheel": {
      "id": 16,
      "name": "16´ alloy wheels",
      "name_ar": "عجلات قياس 16 انش"
    },
    "features": [
      {
        "id": 3,
        "name": "Alarm",
        "name_ar": "نظام أمان",
        "feature_group_id": 1
      }
    ],
    "sync_to": [
      {
        "id": 1,
        "name": "Dubicars",
        "vehicle_to_consumer": {
          "foreign_item_id": "101",
          "featured": false,
          "error": null,
          "syncing": false
        }
      },
      {
        "id": 3,
        "name": "Facebook",
        "vehicle_to_consumer": {
          "foreign_item_id": "603368653420974_652841055140400",
          "featured": false,
          "error": null,
          "syncing": false
        }
      }
    ]
  }
]
```

### How to resolve photos?

The `photos` array contains the photo ids.
Then you can resolve the photos and the related thumbnails in the different environments by:
- `https://dev.controlauto.net/photos/{{photoId}}.jpg`
- `https://dev.controlauto.net/photos/{{photoId}}-thumbnail.jpg`
- `https://staging.controlauto.net/photos/{{photoId}}.jpg`
- `https://staging.controlauto.net/photos/{{photoId}}-thumbnail.jpg`
- `https://controlauto.net/photos/{{photoId}}.jpg`
- `https://controlauto.net/photos/{{photoId}}-thumbnail.jpg`

## Getting a vehicle by id

`GET /companies/:foreignCompanyId/vehicles/:vehicleId`

- `foreignCompanyId` is the Dubicars id.
- `vehicleId` is the CRM id.

### Example

`GET /companies/1792/vehicles/1`

The response is very similar to the previous one, only the the requested instance will come without `[...]` brackets.

## Creating a vehicle item

`POST /companies/:foreignCompanyId/vehicles`

- `foreignCompanyId` is the Dubicars id.

Request body fields (every field is required):

| Field                   | Type                                                         |
|-------------------------|--------------------------------------------------------------|
| foreign_id              | String                                                       |
| foreign_showroom_id     | String                                                       |
| photos                  | String[]                                                     |
| year                    | Integer                                                      |
| mileage                 | Integer                                                      |
| price                   | Integer                                                      |
| description_eng         | String                                                       |
| description_ara         | String                                                       |
| export_status           | Enum("can_be_exported", "not_for_export", "only_for_export") |
| spec                    | Enum("gcc", "imported")                                      |
| finance                 | Boolean                                                      |
| active                  | Boolean                                                      |
| featured                | Boolean                                                      |
| make_id                 | Integer                                                      |
| model_id                | Integer                                                      |
| color_id                | Integer                                                      |
| interior_color_id       | Integer                                                      |
| gearbox_id              | Integer                                                      |
| body_type_id            | Integer                                                      |
| mechanical_condition_id | Integer                                                      |
| body_condition_id       | Integer                                                      |
| fuel_type_id            | Integer                                                      |
| cylinder_id             | Integer                                                      |
| door_id                 | Integer                                                      |
| seat_id                 | Integer                                                      |
| wheel_id                | Integer                                                      |
| features                | { id: Integer }[]                                            |

The response is the same as the previous one.

### Example

`POST /companies/1792/vehicles`

```json
{
  "foreign_id": "100",
  "foreign_showroom_id": "1856",
  "photos": [
    "https://example.com/image1.jpg",
    "https://example.com/image2.jpg"
  ],
  "year": 2010,
  "mileage": 180000,
  "price": 350000,
  "door_id": 5,
  "export_status": "can_be_exported",
  "spec": "gcc",
  "description_eng": "",
  "description_ara": "",
  "finance": true,
  "active": true,
  "featured": true,
  "make_id": 1,
  "model_id": 1,
  "color_id": 162,
  "interior_color_id": 165,
  "gearbox_id": 9,
  "body_type_id": 104,
  "mechanical_condition_id": 16,
  "body_condition_id": 16,
  "fuel_type_id": 25,
  "cylinder_id": 17,
  "seat_id": 5,
  "wheel_id": 16,
  "features": [
    {
      "id": 1
    },
    {
      "id": 2
    }
  ]
}
```

## Updating a vehicle

`PUT /companies/:foreignCompanyId/vehicles/:vehicleId`

- `foreignCompanyId` is the Dubicars id.
- `vehicleId` is the CRM id.

Request body fields (every field is required):

| Field                   | Type                                                         |
|-------------------------|--------------------------------------------------------------|
| foreign_showroom_id     | String                                                       |
| photos                  | String[]                                                     |
| year                    | Integer                                                      |
| mileage                 | Integer                                                      |
| price                   | Integer                                                      |
| description_eng         | String                                                       |
| description_ara         | String                                                       |
| export_status           | Enum("can_be_exported", "not_for_export", "only_for_export") |
| spec                    | Enum("gcc", "imported")                                      |
| finance                 | Boolean                                                      |
| active                  | Boolean                                                      |
| featured                | Boolean                                                      |
| make_id                 | Integer                                                      |
| model_id                | Integer                                                      |
| color_id                | Integer                                                      |
| interior_color_id       | Integer                                                      |
| gearbox_id              | Integer                                                      |
| body_type_id            | Integer                                                      |
| mechanical_condition_id | Integer                                                      |
| body_condition_id       | Integer                                                      |
| fuel_type_id            | Integer                                                      |
| cylinder_id             | Integer                                                      |
| door_id                 | Integer                                                      |
| seat_id                 | Integer                                                      |
| wheel_id                | Integer                                                      |
| features                | { id: Integer }[]                                            |

The response is the same as the previous one.

### Example

`PUT /companies/1792/vehicles/1`

```json
{
  "foreign_showroom_id": "1856",
  "photos": [
    "https://example.com/image1.jpg"
  ],
  "year": 2010,
  "mileage": 180000,
  "price": 350000,
  "door_id": 5,
  "export_status": "can_be_exported",
  "spec": "gcc",
  "description_eng": "",
  "description_ara": "",
  "finance": true,
  "active": true,
  "featured": true,
  "make_id": 1,
  "model_id": 1,
  "color_id": 162,
  "interior_color_id": 165,
  "gearbox_id": 9,
  "body_type_id": 104,
  "mechanical_condition_id": 16,
  "body_condition_id": 16,
  "fuel_type_id": 25,
  "cylinder_id": 17,
  "seat_id": 5,
  "wheel_id": 16,
  "features": [
    {
      "id": 1
    },
    {
      "id": 2
    }
  ]
}
```

## Removing a vehicle syncing

`DELETE /companies/:foreignCompanyId/vehicles/:vehicleId`

- `foreignCompanyId` is the Dubicars id.
- `vehicleId` is the CRM id.

The response is the same as the previous one.

### Example

`DELETE /companies/1792/vehicles/1`

## Posting leads

`POST /leads`

Request body fields:

| Field                 | Type                                                   | Allow `null` | Required   |
|-----------------------|--------------------------------------------------------|--------------|------------|
| `type`                | `Enum("EMAIL", "PHONE")`                               | no           | yes        |
| `lead_date`           | `String` as ISO 8601                                   | no           | yes        |
| `export_lead`         | `Boolean`                                              | no           | yes        |
| `email`               | `String`                                               | no           | if `EMAIL` |
| `name`                | `String`                                               | no           | if `EMAIL` |
| `vehicle_id`          | `Integer`                                              | no           | if `EMAIL` |
| `message`             | `String` min 20 chars                                  | no           | if `EMAIL` |
| `ip`                  | `String`                                               | yes          | if `EMAIL` |
| `browser`             | `String`                                               | yes          | if `EMAIL` |
| `phone`               | `String`                                               | if `EMAIL`   | yes        |
| `recording_url`       | `String`                                               | yes          | if `PHONE` |
| `call_status`         | `Enum("answered", "missed", "voicemail", "abandoned")` | no           | if `PHONE` |
| `call_start_time`     | `String` as ISO 8601                                   | yes          | if `PHONE` |
| `call_end_time`       | `String` as ISO 8601                                   | yes          | if `PHONE` |
| `talk_time`           | `Integer` as seconds                                   | yes          | if `PHONE` |
| `wait_time`           | `Integer` as seconds                                   | yes          | if `PHONE` |
| `foreign_company_id`  | `String`                                               | no           | if `PHONE` |
| `foreign_showroom_id` | `String`                                               | no           | if `PHONE` |

Response:

For now is `{ ok: true }`, but soon it will be the stored lead object.

### Examples

#### Posting email lead

```json
{
	"type": "EMAIL",
	"lead_date": "2019-03-26T16:11:28Z",
	"export_lead": false,
	"email": "peter.hauszknecht@guidesmiths.com",
	"name": "Péter Hauszknecht",
	"phone": "+36301234567",
	"message": "Hello! I'm interested in your BMW 523",
	"ip": "79.122.121.136",
	"browser": "chrome",
	"vehicle_id": 1
}
```

#### Posting phone lead

```json
{
	"type": "PHONE",
	"lead_date": "2019-03-26T16:11:28Z",
	"export_lead": false,
	"phone": "+36301234567",
	"recording_url": "https://www.ee.columbia.edu/~dpwe/sounds/tidigits/FDC/FDC_3A.wav",
	"call_status": "answered",
	"call_start_time": "2019-03-26T16:11:28Z",
	"call_end_time": "2019-03-26T16:12:28Z",
	"talk_time": 60,
	"wait_time": 0,
	"foreign_company_id": "1792",
	"foreign_showroom_id": "1856"
}
```