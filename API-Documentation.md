# API Endpoints Documentation

## Authentication Endpoints

### Token Obtain Pair
- **URL**: `/api/token/`
- **Method**: POST
- **Description**: Obtain a JSON Web Token pair (access and refresh tokens) for authentication.
- **Parameters**:
  - `username`: string
  - `password`: string

### Token Refresh
- **URL**: `/api/token/refresh/`
- **Method**: POST
- **Description**: Refresh an expired access token using a valid refresh token.
- **Parameters**:
  - `refresh`: string (valid refresh token)

## User Management Endpoints

### Users
- **URL**: `/api/users/`
- **Methods**: GET, POST, PUT, PATCH, DELETE
- **Description**: CRUD operations for user management.

### Groups
- **URL**: `/api/groups/`
- **Methods**: GET, POST, PUT, PATCH, DELETE
- **Description**: CRUD operations for group management.

## Profile Endpoints

### Profile Detail
- **URL**: `/api/profile/`
- **Method**: GET
- **Description**: Retrieve user profile details.

### Profile Image Upload
- **URL**: `/api/profile/image-upload/`
- **Method**: POST
- **Description**: Upload a profile image.
- **Parameters**:
  - `profile_image`: file (image file)

## Fast-related Endpoints

### Fast List
- **URL**: `/api/fasts/`
- **Method**: GET
- **Description**: Retrieve a list of all fasts.

### Fast Detail
- **URL**: `/api/fasts/<int:pk>/`
- **Method**: GET
- **Description**: Retrieve details of a specific fast.
- **Parameters**:
  - `pk`: integer (Fast ID)

### Join Fast
- **URL**: `/api/fasts/join/`
- **Method**: POST
- **Description**: Join a fast.
- **Parameters**:
  - `fast_id`: integer (Fast ID)

### Leave Fast
- **URL**: `/api/fasts/leave/`
- **Method**: POST
- **Description**: Leave a fast.
- **Parameters**:
  - `fast_id`: integer (Fast ID)

### Fast by Date
- **URL**: `/api/fasts/by-date/`
- **Method**: GET
- **Description**: Retrieve fasts by date.
- **Parameters**:
  - `date`: string (format: YYYY-MM-DD)

### Fast Participants
- **URL**: `/api/fasts/<int:fast_id>/participants/`
- **Method**: GET
- **Description**: Retrieve participants of a specific fast.
- **Parameters**:
  - `fast_id`: integer (Fast ID)

## Day Endpoints

### Fast Days List
- **URL**: `/api/fasts/<int:fast_id>/days/`
- **Method**: GET
- **Description**: Retrieve a list of days for a specific fast.
- **Parameters**:
  - `fast_id`: integer (Fast ID)

### User Days
- **URL**: `/api/user/days/`
- **Method**: GET
- **Description**: Retrieve days associated with the user's fasts.

## Web Interface Endpoints

### Web Home
- **URL**: `/hub/web/`
- **Method**: GET
- **Description**: Render the home page for the web interface.

### Add Fast to Profile
- **URL**: `/hub/add_fast_to_profile/<int:fast_id>/`
- **Method**: POST
- **Description**: Add a fast to the user's profile.
- **Parameters**:
  - `fast_id`: integer (Fast ID)

### Remove Fast from Profile
- **URL**: `/hub/remove_fast_from_profile/<int:fast_id>/`
- **Method**: POST
- **Description**: Remove a fast from the user's profile.
- **Parameters**:
  - `fast_id`: integer (Fast ID)

### Register
- **URL**: `/hub/create_user/web/`
- **Method**: GET, POST
- **Description**: Register a new user.
- **POST Parameters**:
  - `username`: string
  - `email`: string
  - `password1`: string
  - `password2`: string
  - `church`: string

### Join Fasts
- **URL**: `/hub/join_fasts/web/`
- **Method**: GET
- **Description**: Display available fasts for joining.

### Edit Profile
- **URL**: `/hub/edit_profile/web/`
- **Method**: GET, POST
- **Description**: Edit user profile.
- **POST Parameters**:
  - `church`: string
  - `profile_image`: file (optional)
  - `location`: string (optional)
  - `receive_upcoming_fast_reminders`: boolean

### Changelog
- **URL**: `/hub/changelog/web/`
- **Method**: GET
- **Description**: Display changelog information.

## Miscellaneous Endpoints

### Test Email
- **URL**: `/hub/test_email/`
- **Method**: GET
- **Description**: Test email functionality.

## API Authentication

The API uses JSON Web Tokens (JWT) for authentication. To access protected endpoints, include the access token in the Authorization header of your requests:

```
Authorization: Bearer <access_token>
```

To obtain a token, use the Token Obtain Pair endpoint. To refresh an expired token, use the Token Refresh endpoint.

## Notes

1. The API uses Django Rest Framework's default router for automatic URL routing of ViewSets (Users and Groups).
2. Endpoints intended for client usage (fast, day, and profile) are mapped to the '/api/' root URL.
3. Some endpoints may require authentication. Ensure you have the necessary permissions to access protected endpoints.
4. For detailed information on request/response formats and available actions, refer to the individual view implementations in the views directory.
5. All date parameters should be in the format YYYY-MM-DD unless otherwise specified.
6. File uploads (such as profile images) should be sent as multipart/form-data.

This documentation provides an overview of your API endpoints based on the current codebase, with emphasis on the client-facing endpoints mapped to '/api/'. You may want to expand on each endpoint with more detailed information about response formats and example usage as needed.