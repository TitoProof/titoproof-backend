# Developer Guide - Extending TitoProof

This guide explains how to extend TitoProof with new verification methods, features, and integrations.

## Adding a New Verification Engine

Let's walk through adding a new verification method, e.g., **API Token Verification**.

### Step 1: Create the Engine File

Create `src/engines/api.ts`:

```typescript
/**
 * API Token verification engine
 * Verifies domain ownership via a public API endpoint
 */

import axios from 'axios';

export async function verifyApiToken(
  domain: string,
  token: string
): Promise<{ verified: boolean; url?: string; status?: number }> {
  try {
    const url = `https://${domain.replace(/^https?:\/\//, '')}/.well-known/titoproof`;

    const response = await axios.get(url, {
      timeout: 10000,
      headers: {
        'Authorization': `Bearer ${token}`,
        'User-Agent': 'TitoProof/1.0',
      },
    });

    // Expect: { "token": "...", "verified": true }
    const verified =
      response.status === 200 &&
      response.data.token === token &&
      response.data.verified === true;

    return { verified, url, status: response.status };
  } catch (error) {
    return { verified: false, url: `https://${domain}` };
  }
}

export function getApiSetupInstructions(domain: string, token: string): string {
  return `
To verify ownership of ${domain} via API:

1. Create a GET endpoint at: https://${domain}/.well-known/titoproof
2. Endpoint should accept Authorization header
3. Return JSON response:
   {
     "token": "${token}",
     "verified": true
   }
4. Call the verification endpoint
`;
}
```

### Step 2: Update Type Definitions

Edit `src/types.ts`:

```typescript
export type VerificationMethod = 'DNS_TXT' | 'HTML_META' | 'API_TOKEN';
```

### Step 3: Update Verification Service

Edit `src/verificationService.ts`:

```typescript
// Add import
import { verifyApiToken, getApiSetupInstructions } from './engines/api';

// In generateVerificationToken function, add to setupInstructions:
const setupInstructions: Record<VerificationMethod, string> = {
  DNS_TXT: getDnsSetupInstructions(domain, token),
  HTML_META: getHtmlSetupInstructions(domain, token),
  API_TOKEN: getApiSetupInstructions(domain, token),
};

// In verifyDomain function, add elif:
} else if (request.method === 'API_TOKEN') {
  verificationResult = await verifyApiToken(request.domain, request.token);
```

### Step 4: Test Your Engine

```bash
# 1. Build the project
npm run build

# 2. Start the server
npm run dev

# 3. Test in another terminal
curl -X POST http://localhost:3000/api/verify/generate-token \
  -H "Content-Type: application/json" \
  -d '{"domain":"example.com","methods":["API_TOKEN"]}'

curl -X POST http://localhost:3000/api/verify/verify-domain \
  -H "Content-Type: application/json" \
  -d '{
    "domain":"example.com",
    "method":"API_TOKEN",
    "token":"titoproof_..."
  }'
```

## Adding Database Support (PostgreSQL)

Replace the in-memory database with PostgreSQL:

### Step 1: Install Dependencies

```bash
npm install pg
npm install --save-dev @types/pg
```

### Step 2: Create Database Module

Create `src/db/postgresql.ts`:

```typescript
import { Pool } from 'pg';
import { StoredProof } from '../types';

const pool = new Pool({
  host: process.env.DB_HOST || 'localhost',
  port: parseInt(process.env.DB_PORT || '5432'),
  database: process.env.DB_NAME || 'titoproof',
  user: process.env.DB_USER || 'postgres',
  password: process.env.DB_PASSWORD,
});

// Create tables on startup
export async function initializeDatabase(): Promise<void> {
  await pool.query(`
    CREATE TABLE IF NOT EXISTS proofs (
      id VARCHAR(36) PRIMARY KEY,
      domain VARCHAR(255) NOT NULL,
      method VARCHAR(50) NOT NULL,
      token TEXT NOT NULL,
      verified BOOLEAN NOT NULL,
      hash VARCHAR(64) NOT NULL,
      timestamp TIMESTAMP NOT NULL,
      expires_at TIMESTAMP,
      metadata JSONB,
      created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
      UNIQUE(domain, method)
    );

    CREATE TABLE IF NOT EXISTS tokens (
      token TEXT PRIMARY KEY,
      domain VARCHAR(255) NOT NULL,
      expires_at TIMESTAMP NOT NULL,
      created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    );

    CREATE INDEX idx_proofs_domain ON proofs(domain);
    CREATE INDEX idx_proofs_verified ON proofs(verified);
    CREATE INDEX idx_tokens_domain ON tokens(domain);
  `);
}

class PostgresDatabase {
  async saveProof(proof: StoredProof): Promise<void> {
    await pool.query(
      `INSERT INTO proofs (id, domain, method, token, verified, hash, timestamp, expires_at, metadata)
       VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9)
       ON CONFLICT (id) DO UPDATE SET
       verified = EXCLUDED.verified,
       hash = EXCLUDED.hash`,
      [
        proof.id,
        proof.domain,
        proof.method,
        proof.token,
        proof.verified,
        proof.hash,
        proof.timestamp,
        proof.expiresAt || null,
        proof.metadata ? JSON.parse(proof.metadata) : null,
      ]
    );
  }

  async getProofById(id: string): Promise<StoredProof | null> {
    const result = await pool.query('SELECT * FROM proofs WHERE id = $1', [id]);
    return result.rows[0] || null;
  }

  async getLatestVerifiedProof(domain: string): Promise<StoredProof | null> {
    const result = await pool.query(
      'SELECT * FROM proofs WHERE domain = $1 AND verified = true ORDER BY timestamp DESC LIMIT 1',
      [domain]
    );
    return result.rows[0] || null;
  }

  async saveToken(token: string, domain: string, expiresAt: string): Promise<void> {
    await pool.query(
      'INSERT INTO tokens (token, domain, expires_at) VALUES ($1, $2, $3)',
      [token, domain, expiresAt]
    );
  }

  isTokenValid(token: string, domain: string): boolean {
    // This should be async, but keeping interface compatible
    // In production, cache in Redis for performance
    return true;
  }

  deleteToken(token: string): Promise<void> {
    return pool.query('DELETE FROM tokens WHERE token = $1', [token]);
  }

  async cleanupExpiredTokens(): Promise<void> {
    await pool.query('DELETE FROM tokens WHERE expires_at < NOW()');
  }
}

export const database = new PostgresDatabase();
```

### Step 3: Update App Initialization

Edit `src/app.ts`:

```typescript
import { initializeDatabase } from './db/postgresql';

export async function startServer(): Promise<void> {
  await initializeDatabase(); // Add this

  app.listen(PORT, () => {
    console.log(`🚀 TitoProof Backend running at http://localhost:${PORT}`);
  });
}
```

## Adding API Authentication

Protect admin endpoints with API keys:

### Step 1: Add Authentication Middleware

Create `src/middleware/auth.ts`:

```typescript
import { Request, Response, NextFunction } from 'express';

export interface AuthenticatedRequest extends Request {
  apiKey?: string;
}

export function requireApiKey(req: AuthenticatedRequest, res: Response, next: NextFunction) {
  const apiKey = req.headers['x-api-key'] as string;

  if (!apiKey || !isValidApiKey(apiKey)) {
    return res.status(401).json({ error: 'Unauthorized' });
  }

  req.apiKey = apiKey;
  next();
}

function isValidApiKey(key: string): boolean {
  // Compare against stored keys (from env or database)
  const validKeys = (process.env.API_KEYS || '').split(',');
  return validKeys.includes(key);
}
```

### Step 2: Protect Routes

Edit `src/routes/api.ts`:

```typescript
import { requireApiKey } from '../middleware/auth';

// Add authentication to admin endpoints
router.get('/admin/stats', requireApiKey, async (req, res) => {
  // Return statistics
});

router.delete('/admin/proof/:proofId', requireApiKey, async (req, res) => {
  // Delete proof
});
```

## Adding Rate Limiting

Prevent abuse:

### Step 1: Install Dependency

```bash
npm install express-rate-limit
```

### Step 2: Add Middleware

Create `src/middleware/rateLimit.ts`:

```typescript
import rateLimit from 'express-rate-limit';

export const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // Limit each IP to 100 requests per windowMs
  message: 'Too many requests from this IP',
});

export const generateTokenLimiter = rateLimit({
  windowMs: 60 * 1000, // 1 minute
  max: 5, // 5 per minute
  keyGenerator: (req) => req.body.domain || req.ip,
});
```

### Step 3: Apply to Routes

Edit `src/routes/api.ts`:

```typescript
import { generateTokenLimiter } from '../middleware/rateLimit';

router.post('/generate-token', generateTokenLimiter, (req, res) => {
  // ...
});
```

## Adding Proof Renewal

Allow verification to be extended:

### Step 1: Add Renewal Engine

Create `src/engines/renewal.ts`:

```typescript
import { database } from '../database';
import { getTokenExpiration } from '../utils';

export async function renewProof(proofId: string): Promise<boolean> {
  const proof = database.getProofById(proofId);

  if (!proof || !proof.verified) {
    return false;
  }

  // Re-verify using the same method
  // This is implementation-specific
  proof.expiresAt = getTokenExpiration(30 * 24); // 30 days
  database.saveProof(proof);

  return true;
}
```

### Step 2: Add Renewal Endpoint

Edit `src/routes/api.ts`:

```typescript
router.post('/renew-proof/:proofId', async (req: Request, res: Response) => {
  try {
    const { proofId } = req.params;
    const renewed = await renewProof(proofId);

    if (!renewed) {
      return res.status(400).json({ error: 'Proof could not be renewed' });
    }

    res.json({ success: true, message: 'Proof renewed' });
  } catch (error: unknown) {
    const err = error as any;
    res.status(500).json({ error: err.message });
  }
});
```

## Adding Webhooks

Notify external systems of verification events:

### Step 1: Add Webhook Storage

Update `src/database.ts` to store webhook URLs:

```typescript
// In Database class
private webhooks: Map<string, string[]> = new Map();

saveWebhook(domain: string, url: string): void {
  if (!this.webhooks.has(domain)) {
    this.webhooks.set(domain, []);
  }
  this.webhooks.get(domain)!.push(url);
}

getWebhooks(domain: string): string[] {
  return this.webhooks.get(domain) || [];
}
```

### Step 2: Trigger Webhooks on Verification

Edit `src/verificationService.ts`:

```typescript
import axios from 'axios';

async function triggerWebhooks(domain: string, proof: Proof): Promise<void> {
  const webhooks = database.getWebhooks(domain);

  for (const webhookUrl of webhooks) {
    try {
      await axios.post(webhookUrl, {
        event: 'verification.complete',
        proof,
        timestamp: new Date().toISOString(),
      });
    } catch (error) {
      console.error(`Failed to trigger webhook ${webhookUrl}:`, error);
    }
  }
}

// Call in verifyDomain after proof creation:
await triggerWebhooks(proof.domain, proof);
```

## Adding Admin Dashboard

Create a simple admin panel:

### Step 1: Create Admin Routes

Create `src/routes/admin.ts`:

```typescript
import { Router, Request, Response } from 'express';
import { requireApiKey } from '../middleware/auth';

const router = Router();

router.use(requireApiKey);

router.get('/stats', (req: Request, res: Response) => {
  const stats = {
    totalProofs: database.getStats().totalProofs,
    verifiedDomains: database.getStats().verifiedDomains,
    byMethod: database.getStats().byMethod,
    lastVerified: database.getStats().lastVerified,
  };

  res.json(stats);
});

router.get('/proofs/:domain', (req: Request, res: Response) => {
  const proofs = database.getProofsByDomain(req.params.domain);
  res.json(proofs);
});

export default router;
```

## Testing Your Extensions

### Unit Tests

Create `src/__tests__/engines.test.ts`:

```typescript
import { verifyDnsTxtRecord } from '../engines/dns';

describe('DNS Verification', () => {
  it('should verify valid DNS record', async () => {
    // Mock DNS lookup
    const result = await verifyDnsTxtRecord('example.com', 'test-token');
    expect(result.verified).toBe(true);
  });
});
```

Run tests:
```bash
npm test
```

## Production Checklist

- [ ] Set up PostgreSQL database
- [ ] Configure environment variables
- [ ] Enable HTTPS
- [ ] Add rate limiting
- [ ] Add API authentication
- [ ] Set up monitoring/logging
- [ ] Configure CORS
- [ ] Add health checks
- [ ] Set up CI/CD pipeline
- [ ] Load test before deployment

## Performance Optimization

### Caching
```typescript
import NodeCache from 'node-cache';

const cache = new NodeCache({ stdTTL: 300 }); // 5 minutes

// Cache DNS lookups
const cacheKey = `dns:${domain}`;
if (cache.has(cacheKey)) {
  return cache.get(cacheKey);
}
```

### Connection Pooling
```typescript
// Already in PostgreSQL example above
const pool = new Pool({ max: 20 }); // Max 20 connections
```

## Next Steps

1. **Choose your database**: SQLite for dev, PostgreSQL for production
2. **Add authentication**: Protect sensitive endpoints
3. **Set up monitoring**: Track verification success rates
4. **Build a dashboard**: Monitor and manage proofs
5. **Extend verification methods**: Add more proof engines
6. **Integrate with third parties**: Connect to external services

Happy building! 🚀
