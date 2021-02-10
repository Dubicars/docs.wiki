## Base URL
Stage: http://staging.dubicars.com/api/

Production: https://www.dubicars.com/api/

## Authentication

Consumers of the APIs can authorize themselves with a JWT token as a Bearer authorization header. This token has to be provided when sending a request to an API

`X-Authorization: Bearer ..............................`

To get a token use the manger email and password to get the token 
e.g http://staging.dubicars.com/api/auth?email=email&password=password

## Car form configs
This endpoint returns all the form fields and the meta data.

`GET http://staging.dubicars.com/api/dealers/{dealer_id}/configs`


## Add new item
`POST http://staging.dubicars.com/api/dealers/dealer_id/items`

Request body fields:

| Field                | Type    | Opt/Req | Note                                   |Example   |
|----------------------|---------|---------|----------------------------------------|----------|
| action               | string  | req     | set to `approve` always                |          |
| body_type            | integer | req     | body_type id                           |          |
| year                 | integer | req     |                                        |
| rear_wheel           | integer | opt     |                                        |
| mode                 | string  | req     | `add` when adding new car              |
| make                 | integer | req     | make_id                                |
| model                | integer | req     | model_id                               |
| location             | integer | req     | this is the showroom id in configs     |
| doors                | integer | req     | door_id in the config                  |
| interior_color       | integer | req     |                                        |
| seats                | integer | req     | seats id in the config                 |
| price                | integer | req     |                                        |
| spec                 | string  | req     | `gcc`\| `imported`                     |
| mechanical_condition | integer | req     | mechanical_condition id in the configs |
| gearbox              | integer | req     | gearbox id in the configs              |
| color                | integer | req     | color id                               |
| km                   | integer | req     |                                        |
| body_condition       | integer | req     | body_condition id                      |
| front_wheel          | integer | req     | front_wheel id                         |
| cylinders            | integer | req     | cylinders id                           |
| fuel                 | integer | req     | fuel id                                |
| dealer_identifier    | string  | req     | unique id by dealer e.g Vin number     |
| export_status        | string  | req     | Please see the values in config        |                                      
| import_images        | boolean | opt     | true if the car has images             |
| images               | array   | opt     | [{url: image_url1},{url: image_url2}]  |
| additional_info      | string  | opt     | additional model info                  | pass here the trim text  |
| features             | object  | opt     | {"feature_group_id": {"feature_id":"1", "feature_id":"1"}, "feature_group_id": {"feature_id":"1"}}  | {"1": {"2":"1", "3":"1"}, "2": {"100":"1"}} |

Response: 
```
{
    "status": 201,
    "code": "CREATED",
    "data": {
        "id": 108869
    }
}
```

Error Response: 
```
{
    "message": "Validation Failed",
    "status": 422,
    "code": "UNPROCESSABLE ENTITY",
    "errors": {
        "cylinders": [
            "The cylinders field is required."
        ]
    }
}
```

## Update an item
`PUT http://staging.dubicars.com/api/dealers/:dealer_id/items/:item_id`

Request body fields:

| Field                | Type    | Opt/Req | Note                                   |Example|
|----------------------|---------|---------|----------------------------------------|-------|
| action               | string  | req     | 23505                                  |
| item_id              | integer | req     | set to `approve` always                |
| body_type            | integer | req     | body_type id                           |
| year                 | integer | req     |                                        |
| rear_wheel           | integer | opt     |                                        |
| mode                 | string  | req     | `edit`                                 |
| make                 | integer | req     | make_id                                |
| model                | integer | req     | model_id                               |
| location             | integer | req     | this is the showroom id in configs     |
| doors                | integer | req     | door_id in the config                  |
| interior_color       | integer | req     |                                        |
| seats                | integer | req     | seats id in the config                 |
| price                | integer | req     |                                        |
| spec                 | string  | req     | `gcc` | `imported`                     |
| mechanical_condition | integer | req     | mechanical_condition id in the configs |
| gearbox              | integer | req     | gearbox id in the configs              |
| color                | integer | req     | color id                               |
| km                   | integer | req     |                                        |
| body_condition       | integer | req     | body_condition id                      |
| front_wheel          | integer | req     | front_wheel id                         |
| cylinders            | integer | req     | cylinders id                           |
| fuel                 | integer | req     | fuel id                                |
| dealer_identifier    | string  | req     | unique id by dealer e.g Vin number     |
| export_status        | string  | req     | Please see the values in config        |
| import_images        | boolean | opt     | true if the car has images             |
| images               | array   | opt     | [{url: image_url1},{url: image_url2}]  |
| additional_info      | string  | opt     | additional model info                  | pass here the trim text  |
| features             | object  | opt     | {"feature_group_id": {"feature_id":"1", "feature_id":"1"}, "feature_group_id": {"feature_id":"1"}}  | {"1": {"2":"1", "3":"1"}, "2": {"100":"1"}} |

## Update an item status
`PATCH http://staging.dubicars.com/api/dealers/:dealer_id/items/:item_id`

Request body fields:

| Field                | Type    | Opt/Req | Note                                   |
|----------------------|---------|---------|----------------------------------------|
| action               | string  | req     | (activate/pause/unpause/sold/unsold)   |



## Get inventory. 
`GET http://staging.dubicars.com/api/dealers/dealer_id/items`





