# API Documentation

## Items API

### Get All Items API

The `get_all_items` API allows users to retrieve a list of all items on the platform, along with detailed information about each item, including the publisher's information, item location, and category.

#### Endpoint
- **URL:** `/api/items/get_all_items`
- **Method:** `GET`

#### Request Headers
- **Content-Type:** `application/json`

#### Request Parameters
- **None**

#### Response

##### Success Response (200)
On successful retrieval, the server responds with a list of all items and their details.

###### Response Example

```json
{
    "message": "Items retrieved successfully",
    "items": [
        {
            "item_id": 1,
            "title": "Camera",
            "description": "High-resolution camera for photography",
            "price_per_day": 15.00,
            "is_available": true,
            "item_created_at": "2023-01-15T10:45:00Z",
            "publisher_name": "JohnDoe",
            "publisher_email": "johndoe@example.com",
            "location_city": "New York",
            "location_state": "NY",
            "location_country": "USA",
            "location_postal_code": "10001",
            "category_name": "Electronics"
        },
        // More items...
    ]
}
```

##### Error Responses

| Status Code | Message                | Description                              |
|-------------|------------------------|------------------------------------------|
| 404         | No items found         | No items were found in the database.     |
| 500         | Internal server error  | Database or server-related error.        |

#### Process Flow
1. **Retrieve Data:** Fetches all items, including the details from associated tables (users, location, category).
2. **Response:** Returns a list of items or an error if the retrieval fails.


---

### Filter Items API

The `items/filter` API allows users to filter items based on various criteria such as item name, publisher name, email, location, city, country, and availability status.

#### Endpoint
- **URL:** `/api/items/filter`
- **Method:** `GET`

#### Request Headers
- **Content-Type:** `application/json`

#### Query Parameters
| Parameter | Type   | Description                                 | Required |
|-----------|--------|---------------------------------------------|----------|
| flag      | string | Filter criterion (e.g., `item_name`, `user_name`, `location`, etc.) | Yes      |
| value     | string | Filter value (e.g., search term or boolean for `available`) | Yes      |

#### Query Parameter Options for `flag`

- `item_name`: Filter items by their name/title.
- `user_name`: Filter by the publisher's username.
- `user_email`: Filter by the publisher's email.
- `location`: Filter by any part of the location (city, state, country).
- `city`: Filter by city.
- `country`: Filter by country.
- `available`: Filter by availability (expects `true` or `false`).

#### Request Example

```json
GET /api/items/filter?flag=item_name&value=camera
```

#### Response

##### Success Response (200)
Upon successfully filtering, the server responds with a list of items matching the criteria.

###### Response Example

```json
{
    "message": "Filtered items retrieved successfully",
    "items": [
        {
            "item_id": 1,
            "title": "Camera",
            "description": "High-resolution camera for photography",
            "price_per_day": 15.00,
            "is_available": true,
            "item_created_at": "2023-01-15T10:45:00Z",
            "publisher_name": "JohnDoe",
            "publisher_email": "johndoe@example.com",
            "location_city": "New York",
            "location_state": "NY",
            "location_country": "USA",
            "location_postal_code": "10001",
            "category_name": "Electronics"
        }
        // More filtered items...
    ]
}
```

##### Error Responses

| Status Code | Message                                  | Description                                         |
|-------------|------------------------------------------|-----------------------------------------------------|
| 400         | Both filter flag and value are required  | Missing or invalid query parameters.                |
| 400         | Invalid filter flag                      | Specified filter flag is not supported.             |
| 404         | No items found matching the criteria     | No items found for the given filter criteria.       |
| 500         | Internal server error                    | Database or server-related error.                   |

#### Process Flow
1. **Input Validation:** Validates the presence of `flag` and `value` parameters.
2. **Query Construction:** Adds appropriate conditions based on the `flag`.
3. **Retrieve Data:** Fetches filtered items from the database.
4. **Response:** Returns a list of filtered items or an error message if no items are found or there’s an internal error.

---

#### Notes
- The `available` filter expects a boolean-like string: `true` or `false`.
- Filtering by `location` allows partial matches across city, state, and country fields.
  
#### Dependencies
- **MySQL2:** For database connection and querying.

