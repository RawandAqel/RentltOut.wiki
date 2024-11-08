# Log Activity API

### Log User Activity API

The `LogActivity` API allows users to log activities such as viewing, renting, or interacting with an item on the platform. This data is stored in the database to track user behavior and can later be used for generating recommendations.

#### Endpoint
- **URL:** `/LogActivity`
- **Method:** `POST`

#### Request Headers
- **Content-Type:** `application/json`

#### Request Body

```json
{
  "user_id": "<user_id>",
  "item_id": "<item_id>",
  "activity_type": "<activity_type>"
}
```

***

## Trending Items API

### Get Trending Items API

The `Get Trending Items` API allows users to retrieve a list of the top 10 trending items based on a calculated "trending score". The score is determined by the number of views, likes, and rents an item has received.

#### Endpoint
- **URL:** `/api/items/trending`
- **Method:** `GET`

#### Request Headers
- **Content-Type:** `application/json`

#### Request Parameters
- **None**

#### Response

##### Success Response (200 OK)
On successful retrieval of the trending items, the server responds with the list of top 10 trending items based on the `trending_score`.

###### Response Example

```json
[
  {
    "id": 1,
    "title": "Camera",
    "description": "High-resolution camera for photography",
    "price_per_day": 15.00,
    "is_available": true,
    "user_name": "JohnDoe",
    "user_email": "johndoe@example.com",
    "city": "New York",
    "state": "NY",
    "country": "USA",
    "views": 100,
    "likes": 50,
    "rents": 20,
    "trending_score": 270
  },
  // More trending items...
]
```

***

## User Activity API

### Get User Activity API

The `Get User Activity` API allows users to retrieve a list of activities performed by a specific user. If no `user_id` is provided, it returns all recorded activities.

#### Endpoint
- **URL:** `/api/user/Getactivity`
- **Method:** `GET`

#### Request Headers
- **Content-Type:** `application/json`

#### Query Parameters

| Parameter | Type   | Description                                           | Required |
|-----------|--------|-------------------------------------------------------|----------|
| user_id   | string | Unique identifier for the user whose activity is requested | No       |

#### Request Example

To retrieve activities for a specific user:
```http
GET /api/user/Getactivity?user_id=12345
```
***

## Feedback API

### Get All Feedback API

The `Get All Feedback` API retrieves all user feedback entries from the platform, along with details about the user who submitted each piece of feedback.

#### Endpoint
- **URL:** `/api/feedback/GetFeedback`
- **Method:** `GET`

#### Request Headers
- **Content-Type:** `application/json`

#### Request Parameters
- **None**

#### Response

##### Success Response (200 OK)
On successful retrieval, the server responds with a list of feedback entries, including information about the feedback content and the user who provided it.

###### Response Example

```json
{
  "message": "Feedback retrieved successfully.",
  "feedback": [
    {
      "feedback_id": 1,
      "feedback_text": "Great platform! Easy to use.",
      "created_at": "2023-11-05T10:30:00Z",
      "username": "JohnDoe",
      "email": "johndoe@example.com"
    },
    {
      "feedback_id": 2,
      "feedback_text": "Had some issues with item rentals, but support helped quickly.",
      "created_at": "2023-11-04T15:45:00Z",
      "username": "JaneSmith",
      "email": "janesmith@example.com"
    }
    // More feedback entries...
  ]
}
```

***

## Recommendations API

### Get All Recommendations API

The `Get All Recommendations` API retrieves all recommendation entries submitted by users, including details about the user who provided each recommendation.

#### Endpoint
- **URL:** `/api/recommendations/Getrecommendations`
- **Method:** `GET`

#### Request Headers
- **Content-Type:** `application/json`

#### Request Parameters
- **None**

#### Response

##### Success Response (200 OK)
On successful retrieval, the server responds with a list of recommendation entries, including the recommendation content and information about the user who provided it.

###### Response Example

```json
{
  "message": "Recommendations retrieved successfully.",
  "recommendations": [
    {
      "recommendation_id": 1,
      "recommendation_text": "I recommend the DSLR Camera for photography enthusiasts.",
      "created_at": "2023-11-07T12:00:00Z",
      "username": "AliceW",
      "email": "alicew@example.com"
    },
    {
      "recommendation_id": 2,
      "recommendation_text": "Great platform! Very user-friendly and helpful.",
      "created_at": "2023-11-06T08:30:00Z",
      "username": "BobJ",
      "email": "bobj@example.com"
    }
    // More recommendations...
  ]
}
```

***

## Recommendations API

### Get All Recommendations API

The `Get All Recommendations` API retrieves all recommendation entries submitted by users, including details about the user who provided each recommendation.

#### Endpoint
- **URL:** `/api/recommendations/Getrecommendations`
- **Method:** `GET`

#### Request Headers
- **Content-Type:** `application/json`

#### Request Parameters
- **None**

#### Response

##### Success Response (200 OK)
On successful retrieval, the server responds with a list of recommendation entries, including the recommendation content and information about the user who provided it.

###### Response Example

```json
{
  "message": "Recommendations retrieved successfully.",
  "recommendations": [
    {
      "recommendation_id": 1,
      "recommendation_text": "I recommend the DSLR Camera for photography enthusiasts.",
      "created_at": "2023-11-07T12:00:00Z",
      "username": "AliceW",
      "email": "alicew@example.com"
    },
    {
      "recommendation_id": 2,
      "recommendation_text": "Great platform! Very user-friendly and helpful.",
      "created_at": "2023-11-06T08:30:00Z",
      "username": "BobJ",
      "email": "bobj@example.com"
    }
    // More recommendations...
  ]
}
```

***
# API Documentation

## Recommendation API

### Submit Recommendation API

The `Submit Recommendation` API allows users to submit recommendations, providing their user ID and recommendation text. This API helps gather user suggestions to improve platform offerings and services.

#### Endpoint
- **URL:** `/api/recommendation`
- **Method:** `POST`

#### Request Headers
- **Content-Type:** `application/json`

#### Request Body Parameters
| Parameter             | Type     | Description                                   | Required |
|-----------------------|----------|-----------------------------------------------|----------|
| user_id               | Integer  | The unique identifier for the user            | Yes      |
| recommendation_text   | String   | The text content of the recommendation        | Yes      |

#### Request Example

```json
{
  "user_id": 123,
  "recommendation_text": "It would be great to have more filtering options on the search page."
}
```