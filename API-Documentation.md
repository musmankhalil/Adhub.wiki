# API Documentation

This document provides an overview of the AdScale Portal API, including authentication, endpoints, request/response formats, and error handling.

## API Overview

The AdScale Portal API is a RESTful API built with NestJS and TypeScript. It provides endpoints for managing organizations, users, ad platform connections, campaigns, creatives, and analytics.

### Base URL

- **Development**: `http://localhost:3000/api`
- **Staging**: `https://staging-api.adscale-example.com/api`
- **Production**: `https://api.adscale-example.com/api`

### API Versioning

All API endpoints are versioned to ensure backward compatibility:

```
/api/v1/resources
```

## Authentication

### JWT Authentication

The API uses JWT (JSON Web Token) for authentication:

1. Client authenticates with email/password to receive a JWT and refresh token
2. JWT token is included in all subsequent requests in the Authorization header
3. When the JWT expires, the refresh token can be used to obtain a new JWT

### Authentication Headers

```
Authorization: Bearer <jwt_token>
```

### Authentication Endpoints

#### Login

```
POST /api/v1/auth/login
```

Request body:
```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

Response:
```json
{
  "accessToken": "eyJhbGci...",
  "refreshToken": "eyJhbGci...",
  "expiresIn": 3600,
  "user": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "role": "admin"
  }
}
```

#### Refresh Token

```
POST /api/v1/auth/refresh
```

Request body:
```json
{
  "refreshToken": "eyJhbGci..."
}
```

Response:
```json
{
  "accessToken": "eyJhbGci...",
  "expiresIn": 3600
}
```

#### Logout

```
POST /api/v1/auth/logout
```

Request body:
```json
{
  "refreshToken": "eyJhbGci..."
}
```

Response:
```json
{
  "success": true
}
```

## API Standard Response Format

All API responses follow a standard format to ensure consistency:

```json
{
  "data": {},          // The response data (can be an object or array)
  "meta": {},          // Metadata about the response (pagination, etc.)
  "error": {           // Only present if there's an error
    "code": "string",  // Error code
    "message": "string" // Human-readable error message
  }
}
```

### Pagination Format

For endpoints that return collections of resources, pagination is supported:

Request:
```
GET /api/v1/campaigns?page=1&limit=10
```

Response:
```json
{
  "data": [
    // Array of campaign objects
  ],
  "meta": {
    "page": 1,
    "limit": 10,
    "totalItems": 45,
    "totalPages": 5
  }
}
```

## Core API Endpoints

### Organizations

#### Get Organization

```
GET /api/v1/organizations/:id
```

Response:
```json
{
  "data": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "name": "Acme Inc",
    "timezone": "America/New_York",
    "currency": "USD",
    "logoUrl": "https://assets.adscale-example.com/logos/acme.png",
    "subscriptionPlan": "premium",
    "subscriptionStatus": "active",
    "createdAt": "2023-01-15T10:30:00Z",
    "updatedAt": "2023-01-15T10:30:00Z"
  }
}
```

#### Update Organization

```
PATCH /api/v1/organizations/:id
```

Request body:
```json
{
  "name": "Acme Corporation",
  "timezone": "America/Los_Angeles"
}
```

### Users

#### List Users

```
GET /api/v1/users
```

Query parameters:
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 20)
- `role`: Filter by role
- `search`: Search by name or email

Response:
```json
{
  "data": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "role": {
        "id": "123e4567-e89b-12d3-a456-426614174000",
        "name": "admin"
      },
      "lastLoginAt": "2023-01-15T10:30:00Z",
      "createdAt": "2023-01-15T10:30:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "totalItems": 1,
    "totalPages": 1
  }
}
```

#### Create User

```
POST /api/v1/users
```

Request body:
```json
{
  "email": "newuser@example.com",
  "firstName": "Jane",
  "lastName": "Smith",
  "password": "securepassword",
  "roleId": "123e4567-e89b-12d3-a456-426614174000"
}
```

#### Update User

```
PATCH /api/v1/users/:id
```

Request body:
```json
{
  "firstName": "Jane",
  "lastName": "Doe",
  "roleId": "223e4567-e89b-12d3-a456-426614174000"
}
```

### Ad Platform Accounts

#### List Ad Platform Accounts

```
GET /api/v1/ad-platform-accounts
```

Query parameters:
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 20)
- `platform`: Filter by platform (google, meta, tiktok, etc.)
- `status`: Filter by status (active, inactive, etc.)

Response:
```json
{
  "data": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "platform": "google",
      "platformAccountId": "123456789",
      "name": "Google Ads Account",
      "status": "active",
      "lastSyncAt": "2023-01-15T10:30:00Z",
      "syncStatus": "completed",
      "createdAt": "2023-01-15T10:30:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "totalItems": 1,
    "totalPages": 1
  }
}
```

#### Connect Ad Platform Account

```
POST /api/v1/ad-platform-accounts/connect/:platform
```

Request body:
```json
{
  "authCode": "4/0AX4XfWgCj1vD...",
  "redirectUri": "https://app.adscale-example.com/callback"
}
```

Response:
```json
{
  "data": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "platform": "google",
    "platformAccountId": "123456789",
    "name": "Google Ads Account",
    "status": "active",
    "createdAt": "2023-01-15T10:30:00Z"
  }
}
```

#### Disconnect Ad Platform Account

```
POST /api/v1/ad-platform-accounts/:id/disconnect
```

Response:
```json
{
  "success": true
}
```

### Campaigns

#### List Campaigns

```
GET /api/v1/campaigns
```

Query parameters:
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 20)
- `status`: Filter by status (draft, active, paused, completed)
- `platform`: Filter by platform (google, meta, tiktok, etc.)
- `search`: Search by name
- `startDate`: Filter by start date (ISO format)
- `endDate`: Filter by end date (ISO format)

Response:
```json
{
  "data": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "name": "Summer Sale 2023",
      "objective": "conversions",
      "status": "active",
      "startDate": "2023-06-01",
      "endDate": "2023-06-30",
      "budgetType": "daily",
      "budgetAmount": 100.00,
      "platforms": ["google", "meta"],
      "createdAt": "2023-01-15T10:30:00Z",
      "createdBy": {
        "id": "123e4567-e89b-12d3-a456-426614174000",
        "firstName": "John",
        "lastName": "Doe"
      }
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "totalItems": 1,
    "totalPages": 1
  }
}
```

#### Get Campaign Details

```
GET /api/v1/campaigns/:id
```

Response:
```json
{
  "data": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "name": "Summer Sale 2023",
    "objective": "conversions",
    "status": "active",
    "startDate": "2023-06-01",
    "endDate": "2023-06-30",
    "budgetType": "daily",
    "budgetAmount": 100.00,
    "platforms": [
      {
        "platform": "google",
        "accountId": "123e4567-e89b-12d3-a456-426614174000",
        "accountName": "Google Ads Account",
        "platformCampaignId": "123456789",
        "status": "active",
        "budgetAmount": 50.00
      },
      {
        "platform": "meta",
        "accountId": "223e4567-e89b-12d3-a456-426614174000",
        "accountName": "Meta Ads Account",
        "platformCampaignId": "987654321",
        "status": "active",
        "budgetAmount": 50.00
      }
    ],
    "adGroups": [
      {
        "id": "123e4567-e89b-12d3-a456-426614174000",
        "name": "Desktop Users",
        "status": "active",
        "platform": "google",
        "platformAdGroupId": "123456789",
        "targeting": {
          "devices": ["desktop"],
          "locations": ["US"]
        }
      }
    ],
    "createdAt": "2023-01-15T10:30:00Z",
    "createdBy": {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "firstName": "John",
      "lastName": "Doe"
    }
  }
}
```

#### Create Campaign

```
POST /api/v1/campaigns
```

Request body:
```json
{
  "name": "Summer Sale 2023",
  "objective": "conversions",
  "startDate": "2023-06-01",
  "endDate": "2023-06-30",
  "budgetType": "daily",
  "budgetAmount": 100.00,
  "platforms": [
    {
      "platform": "google",
      "accountId": "123e4567-e89b-12d3-a456-426614174000",
      "budgetAmount": 50.00
    },
    {
      "platform": "meta",
      "accountId": "223e4567-e89b-12d3-a456-426614174000",
      "budgetAmount": 50.00
    }
  ]
}
```

#### Update Campaign

```
PATCH /api/v1/campaigns/:id
```

Request body:
```json
{
  "name": "Updated Summer Sale 2023",
  "budgetAmount": 150.00,
  "status": "paused"
}
```

#### Delete Campaign

```
DELETE /api/v1/campaigns/:id
```

Response:
```json
{
  "success": true
}
```

### Ad Creatives

#### List Creatives

```
GET /api/v1/creatives
```

Query parameters:
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 20)
- `type`: Filter by type (image, video, carousel, etc.)
- `search`: Search by name
- `tags`: Filter by tags (comma-separated)

Response:
```json
{
  "data": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "name": "Summer Sale Banner",
      "type": "image",
      "status": "active",
      "content": {
        "headline": "Summer Sale - Up to 50% Off",
        "description": "Shop now for the best deals of the season!",
        "imageUrl": "https://assets.adscale-example.com/creatives/summer-sale.jpg"
      },
      "createdAt": "2023-01-15T10:30:00Z",
      "createdBy": {
        "id": "123e4567-e89b-12d3-a456-426614174000",
        "firstName": "John",
        "lastName": "Doe"
      }
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "totalItems": 1,
    "totalPages": 1
  }
}
```

#### Create Creative

```
POST /api/v1/creatives
```

Request body:
```json
{
  "name": "Summer Sale Banner",
  "type": "image",
  "content": {
    "headline": "Summer Sale - Up to 50% Off",
    "description": "Shop now for the best deals of the season!",
    "imageId": "123e4567-e89b-12d3-a456-426614174000"
  }
}
```

### Analytics

#### Get Campaign Performance

```
GET /api/v1/analytics/campaigns/:id/performance
```

Query parameters:
- `startDate`: Start date (ISO format)
- `endDate`: End date (ISO format)
- `metrics`: Comma-separated list of metrics (impressions, clicks, conversions, etc.)
- `dimensions`: Comma-separated list of dimensions (date, platform, device, etc.)
- `granularity`: Data granularity (day, week, month)

Response:
```json
{
  "data": {
    "summary": {
      "impressions": 10000,
      "clicks": 500,
      "conversions": 50,
      "spend": 1000.00,
      "ctr": 5.0,
      "cpc": 2.00,
      "conversionRate": 10.0,
      "cpa": 20.00
    },
    "trends": [
      {
        "date": "2023-06-01",
        "impressions": 1000,
        "clicks": 50,
        "conversions": 5,
        "spend": 100.00
      },
      {
        "date": "2023-06-02",
        "impressions": 1200,
        "clicks": 60,
        "conversions": 6,
        "spend": 120.00
      }
    ],
    "platforms": [
      {
        "platform": "google",
        "impressions": 6000,
        "clicks": 300,
        "conversions": 30,
        "spend": 600.00
      },
      {
        "platform": "meta",
        "impressions": 4000,
        "clicks": 200,
        "conversions": 20,
        "spend": 400.00
      }
    ]
  }
}
```

#### Get Custom Report

```
POST /api/v1/analytics/reports
```

Request body:
```json
{
  "name": "Campaign Performance by Device",
  "dateRange": {
    "startDate": "2023-06-01",
    "endDate": "2023-06-30"
  },
  "metrics": ["impressions", "clicks", "conversions", "spend"],
  "dimensions": ["campaign", "device"],
  "filters": [
    {
      "field": "platform",
      "operator": "in",
      "value": ["google", "meta"]
    }
  ],
  "sort": [
    {
      "field": "conversions",
      "direction": "desc"
    }
  ]
}
```

Response:
```json
{
  "data": {
    "rows": [
      {
        "campaign": "Summer Sale 2023",
        "device": "mobile",
        "impressions": 5000,
        "clicks": 300,
        "conversions": 30,
        "spend": 600.00
      },
      {
        "campaign": "Summer Sale 2023",
        "device": "desktop",
        "impressions": 3000,
        "clicks": 150,
        "conversions": 15,
        "spend": 300.00
      },
      {
        "campaign": "Winter Promotion",
        "device": "mobile",
        "impressions": 4000,
        "clicks": 200,
        "conversions": 20,
        "spend": 400.00
      }
    ],
    "totals": {
      "impressions": 12000,
      "clicks": 650,
      "conversions": 65,
      "spend": 1300.00
    }
  }
}
```

### Assets

#### List Assets

```
GET /api/v1/assets
```

Query parameters:
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 20)
- `type`: Filter by type (image, video, etc.)
- `search`: Search by name
- `tags`: Filter by tags (comma-separated)

Response:
```json
{
  "data": [
    {
      "id": "123e4567-e89b-12d3-a456-426614174000",
      "name": "Summer Sale Banner Image",
      "type": "image",
      "fileUrl": "https://assets.adscale-example.com/assets/summer-sale.jpg",
      "fileSize": 204800,
      "fileType": "image/jpeg",
      "width": 1200,
      "height": 628,
      "tags": ["summer", "sale", "banner"],
      "createdAt": "2023-01-15T10:30:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "totalItems": 1,
    "totalPages": 1
  }
}
```

#### Upload Asset

```
POST /api/v1/assets
Content-Type: multipart/form-data
```

Form data:
- `file`: The file to upload
- `name`: Asset name
- `type`: Asset type (image, video, etc.)
- `tags`: Comma-separated list of tags

Response:
```json
{
  "data": {
    "id": "123e4567-e89b-12d3-a456-426614174000",
    "name": "Summer Sale Banner Image",
    "type": "image",
    "fileUrl": "https://assets.adscale-example.com/assets/summer-sale.jpg",
    "fileSize": 204800,
    "fileType": "image/jpeg",
    "width": 1200,
    "height": 628,
    "tags": ["summer", "sale", "banner"],
    "createdAt": "2023-01-15T10:30:00Z"
  }
}
```

## Error Handling

The API uses standard HTTP status codes and provides detailed error information:

### Error Response Format

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": [] // Optional additional details
  }
}
```

### Common Error Codes

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 400 | INVALID_REQUEST | The request is malformed or contains invalid parameters |
| 401 | UNAUTHORIZED | Authentication is required |
| 403 | FORBIDDEN | The authenticated user doesn't have permission |
| 404 | NOT_FOUND | The requested resource doesn't exist |
| 409 | CONFLICT | The request conflicts with the current state |
| 422 | VALIDATION_ERROR | The request failed validation |
| 429 | RATE_LIMITED | Too many requests |
| 500 | SERVER_ERROR | An unexpected server error occurred |

### Validation Error Example

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [
      {
        "field": "name",
        "message": "Name is required"
      },
      {
        "field": "budgetAmount",
        "message": "Budget must be a positive number"
      }
    ]
  }
}
```

## Rate Limiting

The API implements rate limiting to protect against abuse:

- Rate limits are applied on a per-user and per-IP basis
- The rate limit headers are included in all responses

### Rate Limit Headers

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1620000000
```

## API Versioning Strategy

The API follows a versioning strategy to ensure backward compatibility:

1. **URL Versioning**: `/api/v1/resources`
2. **New Features**: Added to the latest version
3. **Breaking Changes**: Trigger a new version
4. **Deprecation**: Old versions are deprecated with notice

When a new version is released, the previous version is supported for at least 6 months.

## Related Documentation
- [System Architecture](System-Architecture)
- [Database Schema](Database-Schema)
- [Development Guidelines](Development-Guidelines)