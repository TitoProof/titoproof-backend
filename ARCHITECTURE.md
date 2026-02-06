# TitoProof Architecture & Design

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Applications                      │
│                  (Web, Mobile, CLI Tools, etc.)                  │
└────────┬────────────────────────────────────────────────────────┘
         │ HTTP/REST API Requests
         ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Express.js Server                           │
│  PORT 3000 (Configurable via environment variable)             │
└─────────────────────────────────────────────────────────────────┘
         │
    ┌────┴────────────────────────────────────────────────┐
    │              API Route Handlers                      │
    │  ┌──────────────────────────────────────────────┐  │
    │  │ POST /api/verify/generate-token             │  │
    │  │ POST /api/verify/verify-domain              │  │
    │  │ GET  /api/verify/status/:domain             │  │
    │  │ POST /api/verify/email-domain               │  │
    │  │ GET  /verify/:domain (Public)               │  │
    │  └──────────────────────────────────────────────┘  │
    │              (src/routes/api.ts)                    │
    │              (src/routes/public.ts)                │
    └────┬────────────────────────────────────────────────┘
         │
    ┌────┴──────────────────────────────────────────────────────┐
    │          Verification Service Layer                       │
    │  ┌────────────────────────────────────────────────────┐  │
    │  │ - Token generation & validation                   │  │
    │  │ - Proof creation & hashing                        │  │
    │  │ - Engine orchestration                            │  │
    │  └────────────────────────────────────────────────────┘  │
    │         (src/verificationService.ts)                     │
    └────┬──────────────────────────────────────────────────────┘
         │
    ┌────┴──────────────────────────────────────────────────────┐
    │          Verification Engines (Pluggable)                 │
    │  ┌────────────────┐  ┌────────────────┐  ┌────────────┐ │
    │  │   DNS TXT      │  │   HTML Meta    │  │   Email    │ │
    │  │  Verification  │  │   Tag Verify   │  │   Domain   │ │
    │  │  (src/engines) │  │  (src/engines) │  │ (src/eng.) │ │
    │  └────────────────┘  └────────────────┘  └────────────┘ │
    │  - Query DNS records    - Fetch HTML    - Extract domain │
    │  - Validate token       - Parse meta     - Compare match │
    │  - Return status        - Check token    - Fetch proof   │
    └────┬──────────────────────────────────────────────────────┘
         │
    ┌────┴──────────────────────────────────────────────────────┐
    │               External Services                            │
    │  ┌────────────────┐  ┌────────────────┐                  │
    │  │  DNS Servers   │  │  Target        │                  │
    │  │  (Port 53)     │  │  Websites      │                  │
    │  └────────────────┘  └────────────────┘                  │
    │  - Node.js dns API   - HTTP/HTTPS GET                     │
    │  - lookupTxt()       - axios library                      │
    └──────────────────────────────────────────────────────────┘
         │
    ┌────┴──────────────────────────────────────────────────────┐
    │                   Database Layer                           │
    │  ┌────────────────────────────────────────────────────┐  │
    │  │ In-Memory Database (Pluggable)                    │  │
    │  │ - Proof storage                                   │  │
    │  │ - Token management                                │  │
    │  │ - Query interface                                 │  │
    │  │ - Future: PostgreSQL, MongoDB                     │  │
    │  └────────────────────────────────────────────────────┘  │
    │         (src/database.ts)                                 │
    └──────────────────────────────────────────────────────────┘
```

## Data Flow Diagram

### Verification Flow (DNS Method)

```
1. Client Request
   ├─ Generate Token
   │  ├─ Create verification token
   │  ├─ Set 24-hour expiration
   │  ├─ Store in database
   │  ├─ Return setup instructions
   │  └─ User adds DNS record
   │
   ├─ Verify Domain
   │  ├─ Client sends: domain + token + method
   │  ├─ Validate token is not expired
   │  ├─ Query DNS for _titoproof.<domain>
   │  ├─ Check if token exists in DNS records
   │  ├─ Create Proof object if verified
   │  │  ├─ Generate SHA-256 hash
   │  │  ├─ Store in database
   │  │  └─ Delete token
   │  └─ Return Proof object
   │
   └─ Get Verification Status
      ├─ Query database for domain
      ├─ Return latest verified proof
      └─ Client can use proof for badge/certification
```

### Email Domain Verification Flow

```
1. Client sends: email + domain
2. Extract domain from email (e.g., user@example.com → example.com)
3. Normalize both domains (remove www)
4. Compare domains:
   ├─ If domains don't match → Return false
   └─ If domains match:
      ├─ Query database for verified proof of domain
      ├─ If proof exists and verified → Return proof + true
      └─ If no proof → Return false
5. Client gets confirmation that email belongs to verified company
```

## Database Schema

### Proofs Table (In-Memory / SQL equivalent)

```
{
  id: UUID,              // Unique proof identifier
  domain: string,        // Domain that was verified
  method: string,        // 'DNS_TXT' or 'HTML_META'
  token: string,         // Verification token used
  verified: boolean,     // Always true for stored proofs
  hash: string,          // SHA-256 hash of proof data
  timestamp: ISO8601,    // When verification occurred
  expiresAt: ISO8601,    // Optional expiration
  metadata: JSON,        // Method-specific data
}
```

### Tokens Map (In-Memory)

```
{
  token: string → {
    domain: string,
    expiresAt: ISO8601
  }
}
```

## Type System

### Core Types

```typescript
// Verification method type
type VerificationMethod = 'DNS_TXT' | 'HTML_META';

// Proof object returned to clients
interface Proof {
  id: string;                        // UUID
  domain: string;                    // verified domain
  method: VerificationMethod;        // how it was verified
  token: string;                     // token used
  verified: boolean;                 // always true
  hash: string;                      // SHA-256 of proof
  timestamp: string;                 // ISO 8601
  expiresAt?: string;
  metadata?: Record<string, any>;    // engine-specific data
}

// Token response
interface VerificationToken {
  token: string;                          // unique token
  domain: string;
  methods: VerificationMethod[];          // supported methods
  expiresAt: string;                      // 24 hours from now
  createdAt: string;
  setupInstructions: Record<string, string>;  // per method
}
```

## Verification Engines

### DNS TXT Verification

**Purpose:** Prove domain ownership by adding a DNS record

**Process:**
1. Generate token: `titoproof_<uuid>_<timestamp>`
2. Client adds DNS TXT record:
   - Name: `_titoproof.example.com`
   - Value: `titoproof_550e8400-e29b-41d4-a716-446655440000_1707130200000`
3. Server queries DNS nameservers for the record
4. Validates token exists in TXT record value
5. Creates proof if match found

**Pros:**
- ✅ No website hosting required
- ✅ Persistent proof
- ✅ Works with subdomains
- ✅ Industry standard (SPF, DKIM, DMARC use similar)

**Cons:**
- ⚠️ Requires DNS access
- ⚠️ 5-30 minute propagation delay
- ⚠️ More technical for non-technical users

**Implementation:** [src/engines/dns.ts](src/engines/dns.ts)

### HTML Meta Tag Verification

**Purpose:** Prove domain ownership via website content

**Process:**
1. Generate token: `titoproof_<uuid>_<timestamp>`
2. Client adds meta tag to website:
   ```html
   <meta name="titoproof-token" content="titoproof_..." />
   ```
3. Server fetches website at domain
4. Parses HTML looking for meta tag
5. Validates token matches
6. Creates proof if match found

**Pros:**
- ✅ Instant (no DNS propagation)
- ✅ Easier for non-technical users
- ✅ Visual on website
- ✅ User-friendly

**Cons:**
- ⚠️ Requires web hosting control
- ⚠️ Proof is only valid while meta tag exists
- ⚠️ HTML needs to be public

**Implementation:** [src/engines/html.ts](src/engines/html.ts)

### Email Domain Verification

**Purpose:** Verify email domain matches verified website

**Process:**
1. Extract domain from email (user@example.com → example.com)
2. Check if email domain has been verified
3. Return proof if verified

**Use Cases:**
- Employee verification
- Company email domain validation
- Organizational domain matching

**Implementation:** [src/engines/email.ts](src/engines/email.ts)

## Security Considerations

### Token Security
- ✅ Cryptographically random UUIDs
- ✅ 24-hour expiration
- ✅ Single-use tokens (deleted after verification)
- ✅ Domain-specific (token tied to domain)

### Proof Integrity
- ✅ SHA-256 hash for tamper detection
- ✅ Immutable once created
- ✅ Timestamp for verification date
- ✅ Method tracking for audit trail

### API Security
- ⚠️ Add rate limiting before production
- ⚠️ Add CORS configuration
- ⚠️ Add authentication for admin endpoints
- ⚠️ Enable HTTPS in production
- ⚠️ Input validation on all endpoints
- ⚠️ Add request logging/monitoring

### DNS Verification
- ⚠️ DNSSEC validation recommended
- ⚠️ Timeout on DNS queries (prevents hangs)
- ⚠️ Handle DNS propagation delays

### HTML Verification
- ⚠️ Timeout on HTTP requests
- ⚠️ Follow redirects safely
- ⚠️ Validate HTTP status codes
- ⚠️ User-agent header for transparency

## Extensibility

### Adding New Verification Methods

The architecture supports adding new methods without changing core logic:

**1. Create Engine**
```typescript
// src/engines/newmethod.ts
export async function verifyNewMethod(
  domain: string,
  token: string
): Promise<{ verified: boolean; [key: string]: any }> {
  // Your verification logic
}
```

**2. Update Types**
```typescript
// src/types.ts
export type VerificationMethod = 
  | 'DNS_TXT' 
  | 'HTML_META' 
  | 'NEW_METHOD';  // Add here
```

**3. Wire in Service**
```typescript
// src/verificationService.ts
if (request.method === 'NEW_METHOD') {
  verificationResult = await verifyNewMethod(
    request.domain, 
    request.token
  );
}
```

**Example Extensions:**
- API token verification
- Email verification link
- WHOIS record verification
- SSL certificate verification
- File upload verification
- Subdomain CNAME verification
- Social media profile link

## Scalability Considerations

### Current (In-Memory DB)
- ✅ Fast for small deployments (<10k proofs)
- ⚠️ Data lost on restart
- ⚠️ Not suitable for multi-server setup
- ✅ Perfect for development/testing

### Recommended (PostgreSQL)
- ✅ Persistent storage
- ✅ Multi-server support
- ✅ Transaction support
- ✅ Full-text search
- ✅ Scalable to millions of proofs

### Future Improvements
- [ ] Add Redis caching layer
- [ ] Implement proof batch verification
- [ ] Add background job queue (Bull, RabbitMQ)
- [ ] Multi-region replication
- [ ] API key authentication
- [ ] Webhook notifications
- [ ] Proof renewal mechanism
- [ ] Audit logging
- [ ] Rate limiting
- [ ] CDN integration

## API Response Format

### Success Response
```json
{
  "success": true,
  "data": { /* proof object or token object */ }
}
```

### Error Response
```json
{
  "error": "Description of what went wrong",
  "message": "Additional details (development only)"
}
```

### Public Status Response
```json
{
  "verified": boolean,
  "domain": "example.com",
  "verificationMethod": "DNS TXT Record | HTML Meta Tag",
  "verifiedAt": "2026-02-05T10:30:00.000Z",
  "formattedDate": "Human-readable date",
  "proofId": "uuid",
  "proofHash": "sha256 hash"
}
```

## Performance Metrics

### Current Performance (In-Memory)
- Token generation: <1ms
- Hash generation: <1ms
- Database queries: <1ms
- DNS lookup: 50-200ms (varies by DNS)
- HTML fetch: 200-2000ms (depends on target website)
- Total verification: 250-2100ms

### Bottlenecks to Address
- DNS lookup (network I/O)
- HTTP fetch for HTML (network I/O)
- Database latency (when upgraded)

### Optimization Strategies
- [ ] DNS query caching
- [ ] HTTP response caching
- [ ] Connection pooling
- [ ] Batch verification processing
- [ ] Async/background verification

## Future Roadmap

### Phase 1 (Current)
- ✅ DNS TXT verification
- ✅ HTML meta tag verification
- ✅ Email domain verification
- ✅ In-memory database
- ✅ REST API

### Phase 2 (Near-term)
- [ ] PostgreSQL support
- [ ] API key authentication
- [ ] Rate limiting
- [ ] Admin dashboard
- [ ] Proof renewal

### Phase 3 (Medium-term)
- [ ] Multiple verification methods per proof
- [ ] Webhook notifications
- [ ] Background job processing
- [ ] Proof marketplace
- [ ] API analytics

### Phase 4 (Long-term)
- [ ] Blockchain integration for immutable proofs
- [ ] Multi-chain support
- [ ] DAO governance
- [ ] Decentralized verification network
- [ ] Tokenized verification
