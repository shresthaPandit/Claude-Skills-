# Shopify Plugin Builder Skill

## Purpose

This skill enables Claude to design, architect, and scaffold production-ready Shopify apps that are App Store compliant, secure, scalable, and optionally AI-enabled. It provides a structured approach to building both public and custom Shopify applications.

## When to Use This Skill

Use this skill when:
- Building a new Shopify app from scratch
- Migrating legacy Shopify integrations to modern architecture
- Architecting AI-powered Shopify automations
- Scaffolding apps for Shopify App Store submission
- Creating custom/private apps for specific merchants
- Designing webhook-driven automation workflows
- Implementing Shopify billing and subscription logic

## Assumptions

- Developer has Node.js 18+ and npm/pnpm installed
- Shopify Partner account exists
- Basic understanding of OAuth 2.0 flows
- Familiarity with REST/GraphQL APIs
- Access to a Shopify development store
- Environment supports HTTPS for local development (ngrok/Cloudflare tunnel)

## Supported Tech Stack

### Frontend
- React 18+ with TypeScript
- Shopify Polaris (UI component library)
- Shopify App Bridge 4.x
- Vite or Next.js 14/15

### Backend
- Node.js 20+ with TypeScript
- Express.js or Fastify
- Shopify API Library (@shopify/shopify-api v9+)
- Prisma or Drizzle ORM

### Database
- PostgreSQL 15+ (recommended for production)
- MySQL 8+
- MongoDB (for flexible schemas)

### AI Stack (Optional)
- Anthropic Claude API
- OpenAI GPT-4
- Langchain/LangGraph
- Vector databases (Pinecone, Weaviate, pgvector)

### Infrastructure
- Shopify CLI 3.x
- Docker + Docker Compose
- Redis (session management, queues)
- Railway, Fly.io, or Vercel for deployment

## Shopify App Architecture Overview

### App Types
1. **Public App**: Listed on Shopify App Store, multi-merchant
2. **Custom App**: Single merchant, private installation
3. **Draft App**: Development/testing only

### Core Components

```
┌─────────────────────────────────────────────┐
│           Shopify Merchant Admin            │
└──────────────────┬──────────────────────────┘
                   │
          ┌────────▼────────┐
          │   App Bridge    │ (Embedded UI)
          └────────┬────────┘
                   │
┌──────────────────▼──────────────────────────┐
│              Frontend (React)                │
│  - Polaris components                        │
│  - App Bridge authentication                 │
│  - API calls to backend                      │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│         Backend API (Node.js/Express)        │
│  - OAuth handler (/auth, /auth/callback)     │
│  - Session storage                           │
│  - GraphQL/REST proxy                        │
│  - Webhook handlers                          │
│  - Billing API integration                   │
└──────────────────┬──────────────────────────┘
                   │
        ┌──────────┼──────────┐
        │          │          │
┌───────▼──────┐ ┌▼────────┐ ┌▼─────────────┐
│   Database   │ │  Redis  │ │ Shopify API  │
│  (Postgres)  │ │ (Cache) │ │ (GraphQL)    │
└──────────────┘ └─────────┘ └──────────────┘
```

### Authentication Flow
1. Merchant clicks "Install App"
2. Shopify redirects to `/auth` with shop parameter
3. Backend generates OAuth URL with required scopes
4. Merchant approves permissions
5. Shopify redirects to `/auth/callback` with code
6. Backend exchanges code for access token
7. Token stored securely in database
8. Session created for merchant

### Key Endpoints
- `GET /auth` - Initiates OAuth
- `GET /auth/callback` - Handles OAuth callback
- `POST /webhooks/*` - Receives Shopify webhooks
- `POST /graphql` - Proxies GraphQL requests (if needed)
- `GET /api/*` - Custom app logic

## Security & Compliance Rules

### OAuth & Token Management
- **Never expose access tokens** in frontend code or logs
- Store tokens encrypted in database with shop domain as identifier
- Use `@shopify/shopify-api` session storage (PostgreSQL/MySQL/Redis)
- Implement token refresh for offline access tokens
- Set `ACCESS_TOKEN_EXPIRY` environment variable

### HMAC Validation
- Validate all OAuth callbacks using HMAC signature
- Verify webhook HMAC before processing payload
- Use `shopify.webhooks.validate()` from official SDK
- Reject requests with invalid signatures immediately

### Webhook Security
```typescript
// Example webhook validation
const hmac = req.headers['x-shopify-hmac-sha256'];
const body = await getRawBody(req);
const isValid = shopify.webhooks.validate({
  rawBody: body,
  hmacHeader: hmac
});
if (!isValid) {
  return res.status(401).send('Unauthorized');
}
```

### Environment Variables
Required variables:
```
SHOPIFY_API_KEY=<your_api_key>
SHOPIFY_API_SECRET=<your_api_secret>
SHOPIFY_SCOPES=read_products,write_orders
SHOPIFY_HOST=https://your-app.com
DATABASE_URL=postgresql://...
REDIS_URL=redis://...
SESSION_SECRET=<random_string>
```

### App Store Compliance
- Request minimum required scopes only
- Provide clear privacy policy URL
- Implement GDPR data deletion webhooks:
  - `customers/data_request`
  - `customers/redact`
  - `shop/redact`
- Display billing terms before charging
- Handle uninstall webhook (`app/uninstalled`)
- Use AppBridge for embedded apps (no iframes)

### Rate Limiting
- Implement exponential backoff for API calls
- Use Shopify's `X-Shopify-Shop-Api-Call-Limit` header
- Default: 40 requests/second for REST, cost-based for GraphQL
- Use bulk operations for large datasets

## Step-by-Step Execution Rules

### 1. Initialize Shopify App Project

```bash
# Use Shopify CLI
npm install -g @shopify/cli @shopify/app
shopify app init

# Select:
# - Remix (for full-stack) or Node.js
# - TypeScript
# - PostgreSQL for sessions
```

**Manual Setup Alternative:**
```bash
mkdir shopify-app && cd shopify-app
npm init -y
npm install @shopify/shopify-api express dotenv prisma
npm install -D typescript @types/node @types/express tsx
npx tsc --init
```

### 2. Configure Shopify API

```typescript
// src/config/shopify.ts
import { shopifyApi, LATEST_API_VERSION } from '@shopify/shopify-api';
import '@shopify/shopify-api/adapters/node';

export const shopify = shopifyApi({
  apiKey: process.env.SHOPIFY_API_KEY!,
  apiSecretKey: process.env.SHOPIFY_API_SECRET!,
  scopes: process.env.SHOPIFY_SCOPES!.split(','),
  hostName: process.env.SHOPIFY_HOST!.replace(/https?:\/\//, ''),
  apiVersion: LATEST_API_VERSION,
  isEmbeddedApp: true,
  sessionStorage: new shopify.session.PostgreSQLSessionStorage(
    process.env.DATABASE_URL!
  ),
});
```

### 3. Implement OAuth Flow

```typescript
// src/routes/auth.ts
import { Router } from 'express';
import { shopify } from '../config/shopify';

const router = Router();

router.get('/auth', async (req, res) => {
  const shop = req.query.shop as string;
  
  if (!shop) {
    return res.status(400).send('Missing shop parameter');
  }

  const authRoute = await shopify.auth.begin({
    shop,
    callbackPath: '/auth/callback',
    isOnline: false, // Use offline tokens for background jobs
    rawRequest: req,
    rawResponse: res,
  });

  res.redirect(authRoute);
});

router.get('/auth/callback', async (req, res) => {
  try {
    const callback = await shopify.auth.callback({
      rawRequest: req,
      rawResponse: res,
    });

    const { session } = callback;
    
    // Register webhooks after successful auth
    await registerWebhooks(session);

    // Redirect to app
    const host = req.query.host;
    res.redirect(`/?shop=${session.shop}&host=${host}`);
  } catch (error) {
    console.error('Auth callback error:', error);
    res.status(500).send('Authentication failed');
  }
});

export default router;
```

### 4. Set Up Webhook Handlers

```typescript
// src/webhooks/handlers.ts
import { DeliveryMethod } from '@shopify/shopify-api';

export const webhookHandlers = {
  APP_UNINSTALLED: {
    deliveryMethod: DeliveryMethod.Http,
    callbackUrl: '/webhooks/app_uninstalled',
    callback: async (topic, shop, body, webhookId) => {
      // Delete shop data, cancel subscriptions
      await db.shop.delete({ where: { domain: shop } });
      console.log(`App uninstalled from ${shop}`);
    },
  },
  
  PRODUCTS_CREATE: {
    deliveryMethod: DeliveryMethod.Http,
    callbackUrl: '/webhooks/products_create',
    callback: async (topic, shop, body, webhookId) => {
      const product = JSON.parse(body);
      // Handle new product creation
      await processNewProduct(shop, product);
    },
  },

  CUSTOMERS_DATA_REQUEST: {
    deliveryMethod: DeliveryMethod.Http,
    callbackUrl: '/webhooks/customers_data_request',
    callback: async (topic, shop, body, webhookId) => {
      // GDPR: Export customer data
      const data = JSON.parse(body);
      await exportCustomerData(shop, data.customer);
    },
  },

  CUSTOMERS_REDACT: {
    deliveryMethod: DeliveryMethod.Http,
    callbackUrl: '/webhooks/customers_redact',
    callback: async (topic, shop, body, webhookId) => {
      // GDPR: Delete customer data
      const data = JSON.parse(body);
      await deleteCustomerData(shop, data.customer);
    },
  },

  SHOP_REDACT: {
    deliveryMethod: DeliveryMethod.Http,
    callbackUrl: '/webhooks/shop_redact',
    callback: async (topic, shop, body, webhookId) => {
      // GDPR: Delete shop data after 48 hours
      await scheduleShopDataDeletion(shop);
    },
  },
};

// Register all webhooks
export async function registerWebhooks(session: Session) {
  const response = await shopify.webhooks.register({ session });
  
  if (!response.APP_UNINSTALLED?.success) {
    console.error('Failed to register app/uninstalled webhook');
  }
}
```

### 5. Create Webhook Endpoint

```typescript
// src/routes/webhooks.ts
import { Router } from 'express';
import { shopify } from '../config/shopify';
import { webhookHandlers } from '../webhooks/handlers';

const router = Router();

router.post('/webhooks/:topic', async (req, res) => {
  try {
    const { topic } = req.params;
    
    await shopify.webhooks.process({
      rawBody: req.body.toString(),
      rawRequest: req,
      rawResponse: res,
    });

    res.status(200).send();
  } catch (error) {
    console.error('Webhook processing error:', error);
    res.status(500).send();
  }
});

export default router;
```

### 6. Implement Billing (For Paid Apps)

```typescript
// src/services/billing.ts
import { BillingInterval } from '@shopify/shopify-api';

export async function createSubscription(session: Session) {
  const client = new shopify.clients.Graphql({ session });

  const response = await client.request(`
    mutation CreateSubscription {
      appSubscriptionCreate(
        name: "Premium Plan"
        returnUrl: "${process.env.SHOPIFY_HOST}/billing/callback"
        test: ${process.env.NODE_ENV !== 'production'}
        lineItems: [{
          plan: {
            appRecurringPricingDetails: {
              price: { amount: 29.99, currencyCode: USD }
              interval: ${BillingInterval.Every30Days}
            }
          }
        }]
      ) {
        appSubscription {
          id
          status
        }
        confirmationUrl
        userErrors {
          field
          message
        }
      }
    }
  `);

  return response.data.appSubscriptionCreate.confirmationUrl;
}

export async function checkSubscription(session: Session): Promise<boolean> {
  const client = new shopify.clients.Graphql({ session });

  const response = await client.request(`
    query {
      currentAppInstallation {
        activeSubscriptions {
          id
          status
          test
        }
      }
    }
  `);

  const subscriptions = response.data.currentAppInstallation.activeSubscriptions;
  return subscriptions.some(sub => sub.status === 'ACTIVE');
}
```

### 7. Build Frontend with App Bridge

```tsx
// src/frontend/App.tsx
import { AppProvider } from '@shopify/polaris';
import { NavigationMenu } from '@shopify/app-bridge-react';
import '@shopify/polaris/build/esm/styles.css';

function App() {
  const config = {
    apiKey: process.env.SHOPIFY_API_KEY,
    host: new URLSearchParams(window.location.search).get('host'),
  };

  return (
    <AppProvider i18n={{}}>
      <NavigationMenu
        navigationLinks={[
          {
            label: 'Dashboard',
            destination: '/',
          },
          {
            label: 'Settings',
            destination: '/settings',
          },
        ]}
      />
      {/* Your app content */}
    </AppProvider>
  );
}
```

### 8. Database Schema Setup

```prisma
// prisma/schema.prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model Shop {
  id            String   @id @default(cuid())
  domain        String   @unique
  accessToken   String   @db.Text
  scope         String?
  isActive      Boolean  @default(true)
  installedAt   DateTime @default(now())
  uninstalledAt DateTime?
  
  settings      Json?
  subscriptionStatus String?
  
  @@index([domain])
}

model Session {
  id          String   @id
  shop        String
  state       String
  isOnline    Boolean  @default(false)
  scope       String?
  expires     DateTime?
  accessToken String   @db.Text
  
  @@index([shop])
}
```

### 9. Implement GraphQL Client Wrapper

```typescript
// src/services/shopify-client.ts
import { Session } from '@shopify/shopify-api';
import { shopify } from '../config/shopify';

export class ShopifyClient {
  private session: Session;
  private client: ReturnType<typeof shopify.clients.Graphql>;

  constructor(session: Session) {
    this.session = session;
    this.client = new shopify.clients.Graphql({ session });
  }

  async query<T = any>(query: string, variables?: any): Promise<T> {
    try {
      const response = await this.client.request(query, { variables });
      return response.data as T;
    } catch (error) {
      console.error('GraphQL query error:', error);
      throw error;
    }
  }

  async getProducts(first: number = 10) {
    return this.query(`
      query GetProducts($first: Int!) {
        products(first: $first) {
          edges {
            node {
              id
              title
              handle
              description
              variants(first: 10) {
                edges {
                  node {
                    id
                    price
                    inventoryQuantity
                  }
                }
              }
            }
          }
        }
      }
    `, { first });
  }

  async createProduct(input: any) {
    return this.query(`
      mutation CreateProduct($input: ProductInput!) {
        productCreate(input: $input) {
          product {
            id
            title
          }
          userErrors {
            field
            message
          }
        }
      }
    `, { input });
  }
}
```

### 10. Add Background Job Processing

```typescript
// src/jobs/queue.ts
import Bull from 'bull';
import Redis from 'ioredis';

const redis = new Redis(process.env.REDIS_URL);

export const productSyncQueue = new Bull('product-sync', {
  redis: process.env.REDIS_URL,
  defaultJobOptions: {
    attempts: 3,
    backoff: {
      type: 'exponential',
      delay: 2000,
    },
  },
});

productSyncQueue.process(async (job) => {
  const { shop, productId } = job.data;
  
  // Load session
  const session = await loadSession(shop);
  const client = new ShopifyClient(session);
  
  // Sync product
  await client.getProducts();
  
  job.progress(100);
});

// Add job
export async function queueProductSync(shop: string, productId: string) {
  await productSyncQueue.add({ shop, productId });
}
```

### 11. Error Handling & Logging

```typescript
// src/middleware/errorHandler.ts
import { Request, Response, NextFunction } from 'express';

export function errorHandler(
  err: Error,
  req: Request,
  res: Response,
  next: NextFunction
) {
  console.error('Error:', {
    message: err.message,
    stack: err.stack,
    url: req.url,
    method: req.method,
    shop: req.query.shop,
  });

  if (err.message.includes('session')) {
    return res.redirect(`/auth?shop=${req.query.shop}`);
  }

  res.status(500).json({
    error: 'Internal server error',
    message: process.env.NODE_ENV === 'development' ? err.message : undefined,
  });
}
```

### 12. Deployment Configuration

```dockerfile
# Dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

EXPOSE 3000

CMD ["npm", "start"]
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=${DATABASE_URL}
      - REDIS_URL=${REDIS_URL}
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

## AI Integration Guidelines

### Where AI Should Live
- **Backend only** - Never expose API keys in frontend
- Use serverless functions for isolated AI tasks
- Implement request queuing for rate-limited APIs
- Cache AI responses when possible

### AI Use Cases in Shopify Apps
1. **Product Description Generation**
   - Input: Product title, category, features
   - Output: SEO-optimized description
   - Model: Claude Sonnet, GPT-4

2. **Image Generation/Enhancement**
   - Product images from text descriptions
   - Background removal
   - Image upscaling
   - Models: DALL-E 3, Stable Diffusion, Clipdrop

3. **Customer Support Automation**
   - AI chatbot for order tracking
   - Return/refund automation
   - Product recommendations

4. **Inventory Forecasting**
   - Predict stock needs based on trends
   - Seasonal demand analysis

5. **Email/SMS Content Generation**
   - Marketing campaigns
   - Abandoned cart messages
   - Review request emails

### Implementation Pattern

```typescript
// src/services/ai/product-description.ts
import Anthropic from '@anthropic-ai/sdk';

const anthropic = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY,
});

export async function generateProductDescription(
  title: string,
  features: string[],
  category: string
): Promise<string> {
  const prompt = `Generate an SEO-optimized product description for:
Title: ${title}
Category: ${category}
Features: ${features.join(', ')}

Requirements:
- 150-200 words
- Include key features
- Use persuasive language
- SEO keywords naturally integrated`;

  const message = await anthropic.messages.create({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 1024,
    messages: [{ role: 'user', content: prompt }],
  });

  return message.content[0].text;
}

// API endpoint
router.post('/api/ai/generate-description', async (req, res) => {
  const { title, features, category } = req.body;
  
  // Rate limiting check
  const rateLimitKey = `ai:${req.session.shop}`;
  const count = await redis.incr(rateLimitKey);
  if (count === 1) await redis.expire(rateLimitKey, 3600);
  if (count > 10) {
    return res.status(429).json({ error: 'Rate limit exceeded' });
  }

  const description = await generateProductDescription(title, features, category);
  res.json({ description });
});
```

### AI Rate Limiting Strategy

```typescript
// src/middleware/aiRateLimit.ts
import rateLimit from 'express-rate-limit';
import RedisStore from 'rate-limit-redis';
import Redis from 'ioredis';

const redis = new Redis(process.env.REDIS_URL);

export const aiRateLimiter = rateLimit({
  store: new RedisStore({
    client: redis,
    prefix: 'rl:ai:',
  }),
  windowMs: 60 * 60 * 1000, // 1 hour
  max: 100, // 100 requests per hour per shop
  keyGenerator: (req) => req.session.shop,
  handler: (req, res) => {
    res.status(429).json({
      error: 'AI rate limit exceeded',
      retryAfter: 3600,
    });
  },
});
```

### AI Response Caching

```typescript
// Cache AI-generated content for repeated requests
async function getCachedOrGenerate(
  cacheKey: string,
  generateFn: () => Promise<string>,
  ttl: number = 86400 // 24 hours
): Promise<string> {
  const cached = await redis.get(cacheKey);
  if (cached) return cached;

  const result = await generateFn();
  await redis.setex(cacheKey, ttl, result);
  return result;
}

// Usage
const description = await getCachedOrGenerate(
  `product:desc:${productId}`,
  () => generateProductDescription(title, features, category)
);
```

### Vector Search for Product Recommendations

```typescript
// Using Pinecone for semantic product search
import { Pinecone } from '@pinecone-database/pinecone';

const pinecone = new Pinecone({ apiKey: process.env.PINECONE_API_KEY });
const index = pinecone.index('products');

export async function indexProduct(product: any) {
  const embedding = await generateEmbedding(product.description);
  
  await index.upsert([{
    id: product.id,
    values: embedding,
    metadata: {
      title: product.title,
      price: product.price,
      category: product.category,
    },
  }]);
}

export async function findSimilarProducts(productId: string, topK = 5) {
  const product = await getProduct(productId);
  const embedding = await generateEmbedding(product.description);
  
  const results = await index.query({
    vector: embedding,
    topK,
    includeMetadata: true,
  });
  
  return results.matches;
}
```

### Data Privacy Rules
- Never send customer PII to third-party AI services without consent
- Anonymize data before AI processing
- Store AI-generated content with audit trails
- Implement data retention policies
- Comply with GDPR/CCPA for AI data usage

## Output Expectations

When scaffolding a Shopify app, Claude should generate:

1. **Complete file structure**
   ```
   shopify-app/
   ├── src/
   │   ├── config/
   │   │   └── shopify.ts
   │   ├── routes/
   │   │   ├── auth.ts
   │   │   ├── webhooks.ts
   │   │   └── api.ts
   │   ├── services/
   │   │   ├── shopify-client.ts
   │   │   ├── billing.ts
   │   │   └── ai/
   │   ├── webhooks/
   │   │   └── handlers.ts
   │   ├── middleware/
   │   │   ├── auth.ts
   │   │   └── errorHandler.ts
   │   ├── jobs/
   │   │   └── queue.ts
   │   └── server.ts
   ├── frontend/
   │   ├── App.tsx
   │   ├── pages/
   │   └── components/
   ├── prisma/
   │   └── schema.prisma
   ├── .env.example
   ├── package.json
   ├── tsconfig.json
   ├── Dockerfile
   └── docker-compose.yml
   ```

2. **Environment variables template**
   ```
   SHOPIFY_API_KEY=
   SHOPIFY_API_SECRET=
   SHOPIFY_SCOPES=read_products,write_products
   SHOPIFY_HOST=https://your-app.com
   DATABASE_URL=postgresql://...
   REDIS_URL=redis://...
   SESSION_SECRET=
   ANTHROPIC_API_KEY= # If using AI
   ```

3. **README.md with**
   - Quick start instructions
   - Environment setup
   - Local development commands
   - Deployment steps
   - Webhook testing guide

4. **Working code that**
   - Passes TypeScript compilation
   - Includes error handling
   - Has proper types/interfaces
   - Follows Shopify best practices
   - Is production-ready (not placeholder code)

5. **Testing setup** (optional but recommended)
   - Jest configuration
   - Sample unit tests for webhook handlers
   - Integration test examples

## Example Usage Prompts

```
"Create a Shopify app that uses AI to generate product descriptions from images"

"Build a Shopify app for inventory forecasting using historical sales data"

"Scaffold a Shopify app with subscription billing and webhook handling"

"Create a custom Shopify app that syncs orders to an external CRM via n8n"

"Build an AI-powered customer support chatbot for Shopify stores"

"Design a Shopify app that auto-tags products using image recognition"
```

## Common Mistakes to Avoid

### Authentication Errors
- ❌ Storing access tokens in localStorage or cookies
- ❌ Not validating HMAC on OAuth callbacks
- ❌ Using online tokens for background jobs
- ✅ Use offline tokens, store encrypted in database

### Webhook Issues
- ❌ Not verifying webhook HMAC signatures
- ❌ Processing webhooks synchronously (causes timeouts)
- ❌ Missing GDPR webhooks (app/uninstalled, customers/redact, shop/redact)
- ✅ Validate HMAC, use queue workers, register all mandatory webhooks

### API Rate Limiting
- ❌ Making sequential API calls in loops
- ❌ Ignoring `X-Shopify-Shop-Api-Call-Limit` header
- ❌ Not using bulk operations for large datasets
- ✅ Use GraphQL bulk queries, implement backoff, batch requests

### Billing Problems
- ❌ Charging without user confirmation
- ❌ Not handling subscription cancellations
- ❌ Missing test mode flag in development
- ✅ Redirect to confirmationUrl, handle webhooks, use test: true in dev

### App Bridge Mistakes
- ❌ Using traditional iframes instead of App Bridge
- ❌ Not handling session tokens properly
- ❌ Breaking out of embedded context without permission
- ✅ Use App Bridge 4.x, handle tokens, request redirect permissions

### Database Issues
- ❌ Not indexing shop domain columns
- ❌ Storing sensitive data unencrypted
- ❌ Missing foreign key constraints
- ✅ Add indexes, encrypt tokens, use proper relations

### AI Integration Errors
- ❌ Exposing API keys in frontend code
- ❌ No rate limiting on AI endpoints
- ❌ Sending customer PII to AI services
- ✅ Backend only, rate limit aggressively, anonymize data

### Deployment Failures
- ❌ Hardcoding environment-specific values
- ❌ Not setting up HTTPS for production
- ❌ Missing health check endpoints
- ✅ Use env vars, enforce HTTPS, add /health route

### Scope Creep
- ❌ Requesting more scopes than needed
- ❌ Not documenting why each scope is required
- ❌ Requesting admin scopes for basic operations
- ✅ Minimal scopes, document in README, use least privilege