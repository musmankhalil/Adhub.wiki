# Database Schema

This document outlines the database schema for the AdScale Portal project. The system uses PostgreSQL for structured data and MongoDB for analytics data.

## Overview

The database architecture is designed to support:
- Multi-tenant structure with organization-level isolation
- Integration with multiple ad platforms
- Campaign management across platforms
- Analytics and performance tracking
- User management and permissions

## Entity Relationship Diagram

```
┌───────────────┐       ┌───────────────┐       ┌───────────────┐
│               │       │               │       │               │
│  Organization ├───────┤     User      ├───────┤     Role      │
│               │       │               │       │               │
└───────┬───────┘       └───────┬───────┘       └───────────────┘
        │                       │
        │                       │
┌───────▼───────┐       ┌───────▼───────┐
│               │       │               │
│ AdPlatformAcc ├───────┤   Campaign    │
│               │       │               │
└───────┬───────┘       └───────┬───────┘
        │                       │
        │                       │
┌───────▼───────┐       ┌───────▼───────┐       ┌───────────────┐
│               │       │               │       │               │
│ AdAccount     │       │   AdGroup     ├───────┤  AdCreative   │
│               │       │               │       │               │
└───────────────┘       └───────┬───────┘       └───────┬───────┘
                                │                       │
                                │                       │
                        ┌───────▼───────┐       ┌───────▼───────┐
                        │               │       │               │
                        │      Ad       ├───────┤    Asset      │
                        │               │       │               │
                        └───────┬───────┘       └───────────────┘
                                │
                                │
                        ┌───────▼───────┐       ┌───────────────┐
                        │               │       │               │
                        │  Performance  ├───────┤   Targeting   │
                        │     Data      │       │               │
                        └───────────────┘       └───────────────┘
```

## PostgreSQL Schema

### Organization Table
```sql
CREATE TABLE "organizations" (
  "id" UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  "name" VARCHAR(255) NOT NULL,
  "timezone" VARCHAR(50) NOT NULL DEFAULT 'UTC',
  "currency" VARCHAR(3) NOT NULL DEFAULT 'USD',
  "logo_url" VARCHAR(512),
  "billing_email" VARCHAR(255),
  "billing_address" JSONB,
  "subscription_plan" VARCHAR(50) NOT NULL DEFAULT 'free',
  "subscription_status" VARCHAR(50) NOT NULL DEFAULT 'active',
  "created_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  "updated_at" TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX "idx_organizations_subscription" ON "organizations" ("subscription_plan", "subscription_status");
```

### User Table
```sql
CREATE TABLE "users" (
  "id" UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  "organization_id" UUID NOT NULL REFERENCES "organizations" ("id") ON DELETE CASCADE,
  "email" VARCHAR(255) NOT NULL UNIQUE,
  "password_hash" VARCHAR(255) NOT NULL,
  "first_name" VARCHAR(100),
  "last_name" VARCHAR(100),
  "phone" VARCHAR(50),
  "avatar_url" VARCHAR(512),
  "role_id" UUID NOT NULL REFERENCES "roles" ("id"),
  "is_active" BOOLEAN NOT NULL DEFAULT TRUE,
  "last_login_at" TIMESTAMP,
  "email_verified" BOOLEAN NOT NULL DEFAULT FALSE,
  "created_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  "updated_at" TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX "idx_users_organization" ON "users" ("organization_id");
CREATE INDEX "idx_users_email" ON "users" ("email");
CREATE INDEX "idx_users_role" ON "users" ("role_id");
```

### Role Table
```sql
CREATE TABLE "roles" (
  "id" UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  "organization_id" UUID REFERENCES "organizations" ("id") ON DELETE CASCADE,
  "name" VARCHAR(100) NOT NULL,
  "description" TEXT,
  "is_system" BOOLEAN NOT NULL DEFAULT FALSE,
  "permissions" JSONB NOT NULL DEFAULT '{}',
  "created_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  "updated_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  UNIQUE ("organization_id", "name")
);

CREATE INDEX "idx_roles_organization" ON "roles" ("organization_id");
```

### Ad Platform Account Table
```sql
CREATE TABLE "ad_platform_accounts" (
  "id" UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  "organization_id" UUID NOT NULL REFERENCES "organizations" ("id") ON DELETE CASCADE,
  "platform" VARCHAR(50) NOT NULL, -- 'google', 'meta', 'tiktok', etc.
  "platform_account_id" VARCHAR(255) NOT NULL,
  "name" VARCHAR(255) NOT NULL,
  "access_token" TEXT,
  "refresh_token" TEXT,
  "token_expires_at" TIMESTAMP,
  "status" VARCHAR(50) NOT NULL DEFAULT 'active',
  "last_sync_at" TIMESTAMP,
  "sync_status" VARCHAR(50) NOT NULL DEFAULT 'pending',
  "sync_error" TEXT,
  "created_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  "updated_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  UNIQUE ("organization_id", "platform", "platform_account_id")
);

CREATE INDEX "idx_ad_platform_accounts_organization" ON "ad_platform_accounts" ("organization_id");
CREATE INDEX "idx_ad_platform_accounts_platform" ON "ad_platform_accounts" ("platform");
CREATE INDEX "idx_ad_platform_accounts_status" ON "ad_platform_accounts" ("status");
```

### Ad Account Table
```sql
CREATE TABLE "ad_accounts" (
  "id" UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  "ad_platform_account_id" UUID NOT NULL REFERENCES "ad_platform_accounts" ("id") ON DELETE CASCADE,
  "platform_ad_account_id" VARCHAR(255) NOT NULL,
  "name" VARCHAR(255) NOT NULL,
  "currency" VARCHAR(3),
  "timezone" VARCHAR(50),
  "status" VARCHAR(50) NOT NULL DEFAULT 'active',
  "created_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  "updated_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  UNIQUE ("ad_platform_account_id", "platform_ad_account_id")
);

CREATE INDEX "idx_ad_accounts_platform_account" ON "ad_accounts" ("ad_platform_account_id");
CREATE INDEX "idx_ad_accounts_status" ON "ad_accounts" ("status");
```

### Campaign Table
```sql
CREATE TABLE "campaigns" (
  "id" UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  "organization_id" UUID NOT NULL REFERENCES "organizations" ("id") ON DELETE CASCADE,
  "name" VARCHAR(255) NOT NULL,
  "objective" VARCHAR(50) NOT NULL,
  "status" VARCHAR(50) NOT NULL DEFAULT 'draft',
  "start_date" DATE,
  "end_date" DATE,
  "budget_type" VARCHAR(50), -- 'daily', 'lifetime'
  "budget_amount" DECIMAL(15, 2),
  "platforms" JSONB NOT NULL DEFAULT '[]',
  "created_by" UUID REFERENCES "users" ("id"),
  "created_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  "updated_at" TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX "idx_campaigns_organization" ON "campaigns" ("organization_id");
CREATE INDEX "idx_campaigns_status" ON "campaigns" ("status");
CREATE INDEX "idx_campaigns_dates" ON "campaigns" ("start_date", "end_date");
```

### Campaign Platform Table
```sql
CREATE TABLE "campaign_platforms" (
  "id" UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  "campaign_id" UUID NOT NULL REFERENCES "campaigns" ("id") ON DELETE CASCADE,
  "ad_account_id" UUID NOT NULL REFERENCES "ad_accounts" ("id") ON DELETE CASCADE,
  "platform_campaign_id" VARCHAR(255),
  "status" VARCHAR(50) NOT NULL DEFAULT 'draft',
  "budget_amount" DECIMAL(15, 2),
  "platform_data" JSONB,
  "sync_status" VARCHAR(50) NOT NULL DEFAULT 'pending',
  "sync_error" TEXT,
  "last_sync_at" TIMESTAMP,
  "created_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  "updated_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  UNIQUE ("campaign_id", "ad_account_id")
);

CREATE INDEX "idx_campaign_platforms_campaign" ON "campaign_platforms" ("campaign_id");
CREATE INDEX "idx_campaign_platforms_ad_account" ON "campaign_platforms" ("ad_account_id");
CREATE INDEX "idx_campaign_platforms_status" ON "campaign_platforms" ("status");
```

### Ad Group Table
```sql
CREATE TABLE "ad_groups" (
  "id" UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  "campaign_platform_id" UUID NOT NULL REFERENCES "campaign_platforms" ("id") ON DELETE CASCADE,
  "name" VARCHAR(255) NOT NULL,
  "status" VARCHAR(50) NOT NULL DEFAULT 'draft',
  "platform_ad_group_id" VARCHAR(255),
  "start_date" DATE,
  "end_date" DATE,
  "budget_amount" DECIMAL(15, 2),
  "bid_strategy" VARCHAR(50),
  "bid_amount" DECIMAL(15, 2),
  "platform_data" JSONB,
  "created_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  "updated_at" TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX "idx_ad_groups_campaign_platform" ON "ad_groups" ("campaign_platform_id");
CREATE INDEX "idx_ad_groups_status" ON "ad_groups" ("status");
```

### Targeting Table
```sql
CREATE TABLE "targeting" (
  "id" UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  "ad_group_id" UUID NOT NULL REFERENCES "ad_groups" ("id") ON DELETE CASCADE,
  "targeting_type" VARCHAR(50) NOT NULL, -- 'location', 'age', 'gender', 'interest', etc.
  "targeting_value" JSONB NOT NULL,
  "created_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  "updated_at" TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX "idx_targeting_ad_group" ON "targeting" ("ad_group_id");
CREATE INDEX "idx_targeting_type" ON "targeting" ("targeting_type");
```

### Ad Creative Table
```sql
CREATE TABLE "ad_creatives" (
  "id" UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  "organization_id" UUID NOT NULL REFERENCES "organizations" ("id") ON DELETE CASCADE,
  "name" VARCHAR(255) NOT NULL,
  "type" VARCHAR(50) NOT NULL, -- 'image', 'video', 'carousel', etc.
  "status" VARCHAR(50) NOT NULL DEFAULT 'active',
  "content" JSONB NOT NULL,
  "created_by" UUID REFERENCES "users" ("id"),
  "created_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  "updated_at" TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX "idx_ad_creatives_organization" ON "ad_creatives" ("organization_id");
CREATE INDEX "idx_ad_creatives_type" ON "ad_creatives" ("type");
CREATE INDEX "idx_ad_creatives_status" ON "ad_creatives" ("status");
```

### Asset Table
```sql
CREATE TABLE "assets" (
  "id" UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  "organization_id" UUID NOT NULL REFERENCES "organizations" ("id") ON DELETE CASCADE,
  "name" VARCHAR(255) NOT NULL,
  "type" VARCHAR(50) NOT NULL, -- 'image', 'video', 'audio', etc.
  "file_url" VARCHAR(512) NOT NULL,
  "file_size" INTEGER NOT NULL,
  "file_type" VARCHAR(50) NOT NULL,
  "width" INTEGER,
  "height" INTEGER,
  "duration" INTEGER, -- for video/audio, in seconds
  "tags" TEXT[],
  "created_by" UUID REFERENCES "users" ("id"),
  "created_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  "updated_at" TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX "idx_assets_organization" ON "assets" ("organization_id");
CREATE INDEX "idx_assets_type" ON "assets" ("type");
CREATE INDEX "idx_assets_tags" ON "assets" USING GIN ("tags");
```

### Ad Table
```sql
CREATE TABLE "ads" (
  "id" UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  "ad_group_id" UUID NOT NULL REFERENCES "ad_groups" ("id") ON DELETE CASCADE,
  "ad_creative_id" UUID NOT NULL REFERENCES "ad_creatives" ("id"),
  "name" VARCHAR(255) NOT NULL,
  "status" VARCHAR(50) NOT NULL DEFAULT 'draft',
  "platform_ad_id" VARCHAR(255),
  "url" VARCHAR(512),
  "tracking_params" JSONB,
  "platform_data" JSONB,
  "created_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  "updated_at" TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX "idx_ads_ad_group" ON "ads" ("ad_group_id");
CREATE INDEX "idx_ads_ad_creative" ON "ads" ("ad_creative_id");
CREATE INDEX "idx_ads_status" ON "ads" ("status");
```

### Performance Data (Daily Snapshot)
```sql
CREATE TABLE "performance_data_daily" (
  "id" UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  "date" DATE NOT NULL,
  "entity_type" VARCHAR(50) NOT NULL, -- 'campaign', 'ad_group', 'ad'
  "entity_id" UUID NOT NULL,
  "impressions" INTEGER NOT NULL DEFAULT 0,
  "clicks" INTEGER NOT NULL DEFAULT 0,
  "spend" DECIMAL(15, 2) NOT NULL DEFAULT 0,
  "conversions" INTEGER NOT NULL DEFAULT 0,
  "conversion_value" DECIMAL(15, 2) NOT NULL DEFAULT 0,
  "ctr" DECIMAL(10, 6),
  "cpc" DECIMAL(15, 6),
  "cpm" DECIMAL(15, 6),
  "roas" DECIMAL(15, 6),
  "platform_metrics" JSONB,
  "created_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  "updated_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  UNIQUE ("date", "entity_type", "entity_id")
);

CREATE INDEX "idx_performance_data_date" ON "performance_data_daily" ("date");
CREATE INDEX "idx_performance_data_entity" ON "performance_data_daily" ("entity_type", "entity_id");
```

### Subscription Plan Table
```sql
CREATE TABLE "subscription_plans" (
  "id" UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  "name" VARCHAR(100) NOT NULL UNIQUE,
  "description" TEXT,
  "price_monthly" DECIMAL(10, 2) NOT NULL,
  "price_yearly" DECIMAL(10, 2) NOT NULL,
  "features" JSONB NOT NULL,
  "is_active" BOOLEAN NOT NULL DEFAULT TRUE,
  "created_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  "updated_at" TIMESTAMP NOT NULL DEFAULT NOW()
);
```

### Subscription Table
```sql
CREATE TABLE "subscriptions" (
  "id" UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  "organization_id" UUID NOT NULL REFERENCES "organizations" ("id") ON DELETE CASCADE,
  "subscription_plan_id" UUID NOT NULL REFERENCES "subscription_plans" ("id"),
  "status" VARCHAR(50) NOT NULL DEFAULT 'active',
  "billing_period" VARCHAR(50) NOT NULL DEFAULT 'monthly', -- 'monthly', 'yearly'
  "start_date" DATE NOT NULL,
  "end_date" DATE NOT NULL,
  "next_billing_date" DATE,
  "payment_method_id" VARCHAR(100),
  "created_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  "updated_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  UNIQUE ("organization_id")
);

CREATE INDEX "idx_subscriptions_organization" ON "subscriptions" ("organization_id");
CREATE INDEX "idx_subscriptions_plan" ON "subscriptions" ("subscription_plan_id");
CREATE INDEX "idx_subscriptions_status" ON "subscriptions" ("status");
```

### Invoice Table
```sql
CREATE TABLE "invoices" (
  "id" UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  "organization_id" UUID NOT NULL REFERENCES "organizations" ("id") ON DELETE CASCADE,
  "subscription_id" UUID NOT NULL REFERENCES "subscriptions" ("id"),
  "invoice_number" VARCHAR(50) NOT NULL UNIQUE,
  "amount" DECIMAL(10, 2) NOT NULL,
  "status" VARCHAR(50) NOT NULL DEFAULT 'pending', -- 'pending', 'paid', 'failed'
  "billing_date" DATE NOT NULL,
  "due_date" DATE NOT NULL,
  "payment_date" DATE,
  "payment_method_id" VARCHAR(100),
  "payment_reference" VARCHAR(100),
  "invoice_pdf_url" VARCHAR(512),
  "created_at" TIMESTAMP NOT NULL DEFAULT NOW(),
  "updated_at" TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX "idx_invoices_organization" ON "invoices" ("organization_id");
CREATE INDEX "idx_invoices_subscription" ON "invoices" ("subscription_id");
CREATE INDEX "idx_invoices_status" ON "invoices" ("status");
```

## MongoDB Schema

MongoDB is used for storing analytics data and other non-relational data. The following collections are defined:

### Performance Analytics Collection
```javascript
{
  "_id": ObjectId,
  "organization_id": UUID,
  "entity_type": String,  // 'campaign', 'ad_group', 'ad'
  "entity_id": UUID,
  "platform": String,     // 'google', 'meta', 'tiktok', etc.
  "date": ISODate,
  "timestamp": ISODate,   // For more granular data
  "metrics": {
    "impressions": Number,
    "clicks": Number,
    "spend": Number,
    "conversions": Number,
    "conversion_value": Number,
    "ctr": Number,
    "cpc": Number,
    "cpm": Number,
    "roas": Number,
    // Platform-specific metrics
    "platform_metrics": {
      // Google Ads specific
      "quality_score": Number,
      "search_impression_share": Number,
      // Facebook specific
      "frequency": Number,
      "reach": Number,
      "relevance_score": Number,
      // Common across platforms
      "video_views": Number,
      "video_view_rate": Number,
      "engagement_rate": Number
    }
  },
  "dimensions": {
    "device": String,
    "location": String,
    "demographic": {
      "age_group": String,
      "gender": String
    },
    "placement": String,
    "time_of_day": Number,
    "day_of_week": Number
  },
  "created_at": ISODate,
  "updated_at": ISODate
}
```

### User Activity Log Collection
```javascript
{
  "_id": ObjectId,
  "organization_id": UUID,
  "user_id": UUID,
  "action": String,         // 'create', 'update', 'delete', 'login', etc.
  "entity_type": String,    // 'campaign', 'ad', 'user', etc.
  "entity_id": UUID,
  "changes": {              // Before/after values for updates
    "field1": {
      "before": "value1",
      "after": "value2"
    }
  },
  "timestamp": ISODate,
  "ip_address": String,
  "user_agent": String
}
```

### Optimization Recommendations Collection
```javascript
{
  "_id": ObjectId,
  "organization_id": UUID,
  "entity_type": String,    // 'campaign', 'ad_group', 'ad'
  "entity_id": UUID,
  "recommendation_type": String,  // 'budget', 'bid', 'targeting', 'creative'
  "recommendation": {
    "action": String,      // 'increase', 'decrease', 'pause', 'enable'
    "current_value": Mixed, // Current value (number, string, object)
    "recommended_value": Mixed, // Recommended value
    "impact": {
      "impressions": Number,
      "clicks": Number,
      "conversions": Number,
      "cost": Number
    },
    "confidence": Number,   // 0-1 score representing confidence
    "reasoning": String     // Explanation for the recommendation
  },
  "status": String,         // 'pending', 'applied', 'dismissed'
  "applied_at": ISODate,
  "applied_by": UUID,
  "result": {               // Actual impact after application
    "impressions_change": Number,
    "clicks_change": Number,
    "conversions_change": Number,
    "cost_change": Number
  },
  "created_at": ISODate,
  "updated_at": ISODate
}
```

### Report Templates Collection
```javascript
{
  "_id": ObjectId,
  "organization_id": UUID,
  "name": String,
  "description": String,
  "created_by": UUID,
  "is_shared": Boolean,
  "report_type": String,    // 'performance', 'campaign', 'creative', etc.
  "date_range": {
    "type": String,         // 'fixed', 'relative', 'custom'
    "start_date": ISODate,
    "end_date": ISODate,
    "days_back": Number     // For relative ranges
  },
  "metrics": [String],
  "dimensions": [String],
  "filters": [{
    "field": String,
    "operator": String,
    "value": Mixed
  }],
  "sort_by": [{
    "field": String,
    "direction": String    // 'asc', 'desc'
  }],
  "visualizations": [{
    "type": String,        // 'table', 'line', 'bar', 'pie'
    "title": String,
    "data_mapping": {
      "x": String,
      "y": [String],
      "color": String
    },
    "options": {}          // Visualization-specific options
  }],
  "schedule": {
    "is_scheduled": Boolean,
    "frequency": String,   // 'daily', 'weekly', 'monthly'
    "day_of_week": Number, // 0-6, for weekly
    "day_of_month": Number, // 1-31, for monthly
    "time": String,        // 'HH:MM' format
    "recipients": [String] // Email addresses
  },
  "created_at": ISODate,
  "updated_at": ISODate
}
```

## Redis Data Models

Redis is used for caching and temporary data storage. The following key patterns are used:

### Session Cache
```
session:{sessionId} -> { userId, organizationId, permissions, expiresAt }
```

### User Permissions Cache
```
user:permissions:{userId} -> [permission1, permission2, ...]
```

### API Rate Limiting
```
ratelimit:{ip}:{endpoint} -> { count, resetAt }
```

### API Response Cache
```
apicache:{endpoint}:{query} -> { data, cachedAt }
```

### Background Jobs
```
job:{jobType}:{jobId} -> { status, progress, result, error }
```

## Database Migration Strategy

For PostgreSQL schema changes, we use TypeORM migrations to version control database changes:

1. **Migration Files**: Generate migration files for each schema change
2. **Version Control**: Store migrations in version control
3. **CI/CD Integration**: Run migrations as part of deployment process
4. **Rollback Support**: Include down migrations for rollback capability

For MongoDB schema changes:
1. **Schema Versioning**: Include version fields in documents
2. **Migration Scripts**: Write scripts for data migration
3. **Backward Compatibility**: Ensure code supports multiple schema versions during transition

## Indexing Strategy

### PostgreSQL Indexes
- Primary key indexes on all tables
- Foreign key indexes for relationship lookups
- Compound indexes for commonly queried field combinations
- Expression indexes for complex queries
- Partial indexes for filtered queries

### MongoDB Indexes
- Single field indexes for frequently queried fields
- Compound indexes for multi-field queries
- Text indexes for full-text search
- TTL indexes for time-based expiration

## Sharding Strategy

For future scalability, the following sharding strategy will be implemented:

### PostgreSQL
- Shard by organization_id for multi-tenant isolation
- Use PostgreSQL table partitioning for time-series data

### MongoDB
- Shard by organization_id for multi-tenant isolation
- Shard by date ranges for time-series analytics data

## Related Documentation
- [System Architecture](System-Architecture)
- [API Documentation](API-Documentation)
- [Data Flow](Data-Flow)