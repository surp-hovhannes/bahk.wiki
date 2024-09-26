## API Endpoints Documentation

### Token Obtain Pair
- **URL**: `/api/token/`
- **Method**: POST
- **Description**: Obtain a JSON Web Token pair (access and refresh tokens) for authentication.
- **Parameters**:
  - `username`: string
  - `password`: string
- **Response**:
  - **HTTP 200 OK**: 
    ```json
    {
      "access": "string",
      "refresh": "string"
    }
    ```
  - **HTTP 400 Bad Request**: 
    ```json
    {
      "detail": "string"
    }
    ```

### Token Refresh
- **URL**: `/api/token/refresh/`
- **Method**: POST
- **Description**: Refresh an expired access token using a valid refresh token.
- **Parameters**:
  - `refresh`: string (valid refresh token)
- **Response**:
  - **HTTP 200 OK**: 
    ```json
    {
      "access": "string"
    }
    ```
  - **HTTP 400 Bad Request**: 
    ```json
    {
      "detail": "string"
    }
    ```

### Users
- **URL**: `/api/users/`
- **Methods**: GET, POST, PUT, PATCH, DELETE
- **Description**: CRUD operations for user management.
- **Response**:
  - **HTTP 200 OK** (GET): 
    ```json
    [
      {
        "url": "string",
        "username": "string",
        "email": "string",
        "groups": ["string"],
        "profile": {
          "profile_image": "string",
          "location": "string",
          "church": "string",
          "receive_upcoming_fast_reminders": "boolean"
        }
      }
    ]
    ```
  - **HTTP 201 Created** (POST): 
    ```json
    {
      "url": "string",
      "username": "string",
      "email": "string",
      "groups": ["string"],
      "profile": {
        "profile_image": "string",
        "location": "string",
        "church": "string",
        "receive_upcoming_fast_reminders": "boolean"
      }
    }
    ```
  - **HTTP 400 Bad Request**: 
    ```json
    {
      "detail": "string"
    }
    ```

### Groups
- **URL**: `/api/groups/`
- **Methods**: GET, POST, PUT, PATCH, DELETE
- **Description**: CRUD operations for group management.
- **Response**:
  - **HTTP 200 OK** (GET): 
    ```json
    [
      {
        "url": "string",
        "name": "string"
      }
    ]
    ```
  - **HTTP 201 Created** (POST): 
    ```json
    {
      "url": "string",
      "name": "string"
    }
    ```
  - **HTTP 400 Bad Request**: 
    ```json
    {
      "detail": "string"
    }
    ```

### Profile Detail
- **URL**: `/api/profile/`
- **Method**: GET, PUT, PATCH
- **Description**: Retrieve and update user profile details.
- **Response**:
  - **HTTP 200 OK** (GET): 
    ```json
    {
      "user_id": "integer",
      "username": "string",
      "email": "string",
      "profile_image": "string",
      "location": "string",
      "church": "string",
      "receive_upcoming_fast_reminders": "boolean"
    }
    ```
  - **HTTP 200 OK** (PUT/PATCH): 
    ```json
    {
      "user_id": "integer",
      "username": "string",
      "email": "string",
      "profile_image": "string",
      "location": "string",
      "church": "string",
      "receive_upcoming_fast_reminders": "boolean"
    }
    ```
  - **HTTP 400 Bad Request**: 
    ```json
    {
      "detail": "string"
    }
    ```

### Profile Image Upload
- **URL**: `/api/profile/image-upload/`
- **Method**: POST
- **Description**: Upload a profile image.
- **Parameters**:
  - `profile_image`: file (image file)
- **Response**:
  - **HTTP 200 OK**: 
    ```json
    {
      "profile_image": "string"
    }
    ```
  - **HTTP 400 Bad Request**: 
    ```json
    {
      "detail": "string"
    }
    ```

### Fast List
- **URL**: `/api/fasts/`
- **Method**: GET
- **Description**: Retrieve a list of all fasts.
- **Response**:
  - **HTTP 200 OK**: 
    ```json
    [
      {
        "id": "integer",
        "name": "string",
        "church": {
          "name": "string"
        },
        "culmination_feast": "string",
        "culmination_feast_date": "string",
        "image": "string",
        "image_thumbnail": "integer",
        "url": "string",
        "image": "string",
        "participant_count": "integer",
        "description": "string",
        "countdown": "string",
        "days_to_feast": "integer",
        "start_date": "string",
        "end_date": "string",
        "joined": "boolean",
        "has_passed": "boolean",
        "next_fast_date": "string",
        "total_number_of_days": "integer",
        "current_day_number": "integer"
      }
    ]
    ```

### Fast Detail
- **URL**: `/api/fasts/<int:pk>/`
- **Method**: GET
- **Description**: Retrieve details of a specific fast.
- **Parameters**:
  - `pk`: integer (Fast ID)
- **Response**:
  - **HTTP 200 OK**: 
    ```json
    {
      "id": "integer",
      "name": "string",
      "church": {
        "name": "string"
      },
      "culmination_feast": "string",
      "culmination_feast_date": "string",
      "image": "string",
      "image_thumbnail": "integer",
      "url": "string",
      "image": "string",
      "participant_count": "integer",
      "description": "string",
      "countdown": "string",
      "days_to_feast": "integer",
      "start_date": "string",
      "end_date": "string",
      "joined": "boolean",
      "has_passed": "boolean",
      "next_fast_date": "string",
      "total_number_of_days": "integer",
      "current_day_number": "integer"
    }
    ```
  - **HTTP 404 Not Found**: 
    ```json
    {
      "detail": "string"
    }
    ```

### Join Fast
- **URL**: `/api/fasts/join/`
- **Method**: PATCH
- **Description**: Join a fast.
- **Parameters**:
  - `fast_id`: integer (Fast ID)
- **Response**:
  - **HTTP 200 OK**: 
    ```json
    {
      "profile_image": "string",
      "location": "string",
      "church": "string",
      "receive_upcoming_fast_reminders": "boolean"
    }
    ```
  - **HTTP 400 Bad Request**: 
    ```json
    {
      "detail": "string"
    }
    ```

### Leave Fast
- **URL**: `/api/fasts/leave/`
- **Method**: PATCH
- **Description**: Leave a fast.
- **Parameters**:
  - `fast_id`: integer (Fast ID)
- **Response**:
  - **HTTP 200 OK**: 
    ```json
    {
      "detail": "string"
    }
    ```
  - **HTTP 400 Bad Request**: 
    ```json
    {
      "detail": "string"
    }
    ```

### Fast by Date
- **URL**: `/api/fasts/by-date/`
- **Method**: GET
- **Description**: Retrieve fasts by date. If no date parameter is provided, it returns today's fast (according to server time).
- **Parameters**:
  - `date`: string (optional, format: YYYY-MM-DD)
- **Response**:
  - **HTTP 200 OK**: 
    ```json
    [
      {
        "id": "integer",
        "name": "string",
        "church": {
          "name": "string"
        },
        "participant_count": "integer",
        "description": "string",
        "countdown": "string",
        "days_to_feast": "integer",
        "start_date": "string",
        "end_date": "string",
        "joined": "boolean",
        "has_passed": "boolean",
        "next_fast_date": "string"
      }
    ]
    ```

### Fast Participants
- **URL**: `/api/fasts/<int:fast_id>/participants/`
- **Method**: GET
- **Description**: Retrieve participants of a specific fast.
- **Parameters**:
  - `fast_id`: integer (Fast ID)
- **Response**:
  - **HTTP 200 OK**: 
    ```json
    [
      {
        "id": "integer",
        "user": "string",
        "profile_image": "string",
        "location": "string"
      }
    ]
    ```

### Fast Days List
- **URL**: `/api/fasts/<int:fast_id>/days/`
- **Method**: GET
- **Description**: Retrieve a list of days for a specific fast.
- **Parameters**:
  - `fast_id`: integer (Fast ID)
- **Response**:
  - **HTTP 200 OK**: 
    ```json
    [
      {
        "id": "integer",
        "date": "string",
        "fast": "integer",
        "church": "string"
      }
    ]
    ```

### User Days
- **URL**: `/api/user/days/`
- **Method**: GET
- **Description**: Retrieve days associated with the user's fasts.
- **Response**:
  - **HTTP 200 OK**: 
    ```json
    [
      {
        "id": "integer",
        "date": "string",
        "fast": "integer",
        "church": "string"
      }
    ]
    ```

### Church List
- **URL**: `/api/churches/`
- **Method**: GET
- **Description**: Retrieve a list of all churches.
- **Response**:
  - **HTTP 200 OK**: 
    ```json
    [
      {
        "name": "string"
      }
    ]
    ```

### Church Detail
- **URL**: `/api/churches/<int:pk>/`
- **Method**: GET
- **Description**: Retrieve details of a specific church.
- **Parameters**:
  - `pk`: integer (Church ID)
- **Response**:
  - **HTTP 200 OK**: 
    ```json
    {
      "name": "string"
    }
    ```
  - **HTTP 404 Not Found**: 
    ```json
    {
      "detail": "string"
    }
    ```

## Notes

1. All API endpoints (under `/api/`) return JSON responses unless otherwise specified.
2. Error responses will include appropriate HTTP status codes and error messages.
3. Authentication is required for most endpoints. Unauthenticated requests will receive a 401 Unauthorized response.
4. For detailed examples of response structures, refer to the serializer definitions and test cases:
