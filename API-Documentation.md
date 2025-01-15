# API Documentation v1.3

## Authentication Endpoints

### Token Obtain Pair
- **URL**: `/api/token/`
- **Method**: POST
- **Authentication**: Not required
- **Description**: Obtain a JSON Web Token pair (access and refresh tokens) for authentication.
- **Parameters**:
  - `username`: string
  - `password`: string
- **Response**:
  ```json
  {
    "access": "string",
    "refresh": "string"
  }
  ```

### Token Refresh
- **URL**: `/api/token/refresh/`
- **Method**: POST
- **Authentication**: Not required
- **Description**: Refresh an expired access token using a valid refresh token.
- **Parameters**:
  - `refresh`: string (valid refresh token)
- **Response**:
  ```json
  {
    "access": "string"
  }
  ```

### Register
- **URL**: `/api/register/`
- **Method**: POST
- **Authentication**: Not required
- **Description**: Register a new user account.
- **Parameters**:
  - `username`: string
  - `email`: string
  - `password`: string
  - `password2`: string (confirmation)
  - `profile`: object (optional)
    - `location`: string
    - `church`: string
    - `receive_upcoming_fast_reminders`: boolean
- **Response**:
  ```json
  {
    "username": "string",
    "email": "string",
    "profile": {
      "location": "string",
      "church": "string",
      "receive_upcoming_fast_reminders": boolean
    }
  }
  ```

### Password Reset
- **URL**: `/api/password/reset/`
- **Method**: POST
- **Authentication**: Not required
- **Description**: Request a password reset email.
- **Parameters**:
  - `email`: string
- **Response**:
  ```json
  {
    "detail": "Password reset email has been sent."
  }
  ```

### Password Reset Confirm
- **URL**: `/api/password/reset/confirm/`
- **Method**: POST
- **Authentication**: Not required
- **Description**: Confirm password reset with token.
- **Parameters**:
  - `token`: string
  - `password`: string
- **Response**:
  ```json
  {
    "detail": "Password has been reset."
  }
  ```

### Delete Account
- **URL**: `/api/account/delete/`
- **Method**: DELETE
- **Authentication**: Required
- **Description**: Permanently delete the authenticated user's account.
- **Parameters**: None
- **Response**:
  ```json
  {
    "detail": "Account successfully deleted."
  }
  ```
  - Status: 204 No Content
  - Error Response (400 Bad Request):
    ```json
    {
      "detail": "Failed to delete account."
    }
    ```
    

## Profile Endpoints

### Profile Detail
- **URL**: `/api/profile/`
- **Methods**: GET, PUT, PATCH
- **Authentication**: Required
- **Description**: Retrieve and update user profile details.
- **Response**:
  ```json
  {
    "user_id": "integer",
    "username": "string",
    "email": "string",
    "profile_image": "string",
    "location": "string",
    "church": "string",
    "receive_upcoming_fast_reminders": boolean
  }
  ```

### Profile Image Upload
- **URL**: `/api/profile/image-upload/`
- **Method**: POST
- **Authentication**: Required
- **Description**: Upload a profile image.
- **Parameters**:
  - `profile_image`: file (image file)
- **Response**:
  ```json
  {
    "profile_image": "string"
  }
  ```

## Fast Endpoints

### Fast List
- **URL**: `/api/fasts/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Retrieve a list of all fasts.
- **Response**:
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
      "image_thumbnail": "string",
      "url": "string",
      "participant_count": "integer",
      "description": "string",
      "countdown": "string",
      "days_to_feast": "integer",
      "start_date": "string",
      "end_date": "string",
      "joined": boolean,
      "has_passed": boolean,
      "next_fast_date": "string",
      "total_number_of_days": "integer",
      "current_day_number": "integer"
    }
  ]
  ```

### Fast Detail
- **URL**: `/api/fasts/<int:pk>/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Retrieve details of a specific fast.
- **Response**: Same as single fast object in Fast List

### Fast by Date
- **URL**: `/api/fasts/by-date/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Retrieve fasts by date. If no date parameter is provided, returns today's fast.
- **Parameters**:
  - `date`: string (optional, format: YYYY-MM-DD)
- **Response**: Same as Fast List

### Join Fast
- **URL**: `/api/fasts/join/`
- **Method**: PATCH
- **Authentication**: Required
- **Description**: Join a fast.
- **Parameters**:
  - `fast_id`: integer
- **Response**:
  ```json
  {
    "profile_image": "string",
    "location": "string",
    "church": "string",
    "receive_upcoming_fast_reminders": boolean
  }
  ```

### Leave Fast
- **URL**: `/api/fasts/leave/`
- **Method**: PATCH
- **Authentication**: Required
- **Description**: Leave a fast.
- **Parameters**:
  - `fast_id`: integer
- **Response**:
  ```json
  {
    "detail": "Successfully left the fast"
  }
  ```

### Fast Participants
- **URL**: `/api/fasts/<int:fast_id>/participants/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Retrieve participants of a specific fast.
- **Response**:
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

### Fast Stats
- **URL**: `/api/fasts/stats/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Get statistics about fasts.
- **Response**:
  ```json
  {
    "total_fasts": "integer",
    "total_participants": "integer",
    "total_days": "integer",
    "active_fasts": "integer"
  }
  ```

### Fast Days List
- **URL**: `/api/fasts/<int:fast_id>/days/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Retrieve a list of days for a specific fast.
- **Response**:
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
- **Authentication**: Required
- **Description**: Retrieve days associated with the user's fasts.
- **Response**: Same as Fast Days List

## Church Endpoints

### Church List
- **URL**: `/api/churches/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Retrieve a list of all churches.
- **Response**:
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
- **Authentication**: Not required
- **Description**: Retrieve details of a specific church.
- **Response**:
  ```json
  {
    "name": "string"
  }
  ```

## Learning Resources Endpoints

### Videos List
- **URL**: `/api/learning-resources/videos/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Retrieve a list of learning resource videos.
- **Response**:
  ```json
  [
    {
      "title": "string",
      "description": "string",
      "url": "string",
      "thumbnail_url": "string",
      "created_at": "string",
      "updated_at": "string"
    }
  ]
  ```

### Articles List
- **URL**: `/api/learning-resources/articles/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Retrieve a list of learning resource articles.
- **Response**:
  ```json
  [
    {
      "title": "string",
      "content": "string",
      "created_at": "string",
      "updated_at": "string"
    }
  ]
  ```

## Notification Endpoints

### Register Device Token
- **URL**: `/api/notifications/register-device-token/`
- **Method**: POST
- **Authentication**: Required
- **Description**: Register a device token for push notifications.
- **Parameters**:
  - `token`: string
  - `device_type`: string
- **Response**:
  ```json
  {
    "token": "string",
    "device_type": "string"
  }
  ```

### Test Push Notification
- **URL**: `/api/notifications/test-push/`
- **Method**: POST
- **Authentication**: Required
- **Description**: Send a test push notification (development only).
- **Response**:
  ```json
  {
    "message": "Test notification sent"
  }
  ```

## Notes

1. For endpoints requiring authentication, include the access token in the Authorization header: `Authorization: Bearer <token>`.
2. All responses are in JSON format.
3. Dates should be provided in ISO 8601 format (YYYY-MM-DD).
4. Error responses will include appropriate HTTP status codes and error messages.
5. File uploads (like profile images) should be sent as multipart/form-data.
6. Unauthenticated requests to protected endpoints will receive a 401 Unauthorized response. 
