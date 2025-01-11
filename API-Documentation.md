# API Documentation v1.2

## Authentication Endpoints

### Token Obtain Pair
- **URL**: `/api/token/`
- **Method**: POST
- **Authentication**: Not required
- **Description**: Obtain a JSON Web Token pair (access and refresh tokens) for authentication.
// ... existing code ...

### Token Refresh
- **URL**: `/api/token/refresh/`
- **Method**: POST
- **Authentication**: Not required
- **Description**: Refresh an expired access token using a valid refresh token.
// ... existing code ...

### Register
- **URL**: `/api/register/`
- **Method**: POST
- **Authentication**: Not required
- **Description**: Register a new user account.
// ... existing code ...

### Password Reset
- **URL**: `/api/password/reset/`
- **Method**: POST
- **Authentication**: Not required
- **Description**: Request a password reset email.
// ... existing code ...

### Password Reset Confirm
- **URL**: `/api/password/reset/confirm/`
- **Method**: POST
- **Authentication**: Not required
- **Description**: Confirm password reset with token.
// ... existing code ...

## Profile Endpoints

### Profile Detail
- **URL**: `/api/profile/`
- **Methods**: GET, PUT, PATCH
- **Authentication**: Required
- **Description**: Retrieve and update user profile details.
// ... existing code ...

### Profile Image Upload
- **URL**: `/api/profile/image-upload/`
- **Method**: POST
- **Authentication**: Required
- **Description**: Upload a profile image.
// ... existing code ...

## Fast Endpoints

### Fast List
- **URL**: `/api/fasts/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Retrieve a list of all fasts.
// ... existing code ...

### Fast Detail
- **URL**: `/api/fasts/<int:pk>/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Retrieve details of a specific fast.
// ... existing code ...

### Fast by Date
- **URL**: `/api/fasts/by-date/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Retrieve fasts by date. If no date parameter is provided, returns today's fast.
// ... existing code ...

### Join Fast
- **URL**: `/api/fasts/join/`
- **Method**: PATCH
- **Authentication**: Required
- **Description**: Join a fast.
// ... existing code ...

### Leave Fast
- **URL**: `/api/fasts/leave/`
- **Method**: PATCH
- **Authentication**: Required
- **Description**: Leave a fast.
// ... existing code ...

### Fast Participants
- **URL**: `/api/fasts/<int:fast_id>/participants/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Retrieve participants of a specific fast.
// ... existing code ...

### Fast Stats
- **URL**: `/api/fasts/stats/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Get statistics about fasts.
// ... existing code ...

### Fast Days List
- **URL**: `/api/fasts/<int:fast_id>/days/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Retrieve a list of days for a specific fast.
// ... existing code ...

### User Days
- **URL**: `/api/user/days/`
- **Method**: GET
- **Authentication**: Required
- **Description**: Retrieve days associated with the user's fasts.
// ... existing code ...

## Church Endpoints

### Church List
- **URL**: `/api/churches/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Retrieve a list of all churches.
// ... existing code ...

### Church Detail
- **URL**: `/api/churches/<int:pk>/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Retrieve details of a specific church.
// ... existing code ...

## Learning Resources Endpoints

### Videos List
- **URL**: `/api/learning-resources/videos/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Retrieve a list of learning resource videos.
// ... existing code ...

### Articles List
- **URL**: `/api/learning-resources/articles/`
- **Method**: GET
- **Authentication**: Not required
- **Description**: Retrieve a list of learning resource articles.
// ... existing code ...

## Notification Endpoints

### Register Device Token
- **URL**: `/api/notifications/register-device-token/`
- **Method**: POST
- **Authentication**: Required
- **Description**: Register a device token for push notifications.
// ... existing code ...

### Test Push Notification
- **URL**: `/api/notifications/test-push/`
- **Method**: POST
- **Authentication**: Required
- **Description**: Send a test push notification (development only).
// ... existing code ...

## Notes

1. For endpoints requiring authentication, include the access token in the Authorization header: `Authorization: Bearer <token>`.
2. All responses are in JSON format.
3. Dates should be provided in ISO 8601 format (YYYY-MM-DD).
4. Error responses will include appropriate HTTP status codes and error messages.
5. File uploads (like profile images) should be sent as multipart/form-data.
6. Unauthenticated requests to protected endpoints will receive a 401 Unauthorized response.