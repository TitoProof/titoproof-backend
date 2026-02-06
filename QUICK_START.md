# Quick Start Guide

Get TitoProof backend running in 5 minutes!

## 1. Install Dependencies (1 minute)

```bash
npm install
```

## 2. Build the Project (30 seconds)

```bash
npm run build
```

## 3. Start the Server (instant)

```bash
npm run dev
```

You'll see:
```
🚀 TitoProof Backend running at http://localhost:3000
📚 API Documentation: http://localhost:3000
💚 Health Check: http://localhost:3000/health
```

## 4. Test It Works (1 minute)

Open a new terminal and run:

```bash
# Check health
curl http://localhost:3000/health

# Generate verification token
curl -X POST http://localhost:3000/api/verify/generate-token \
  -H "Content-Type: application/json" \
  -d '{"domain":"example.com"}'
```

You should get a token and setup instructions!

## 5. Next Steps

### Option A: Try DNS Verification
1. Go to [API_EXAMPLES.md](API_EXAMPLES.md)
2. Follow the DNS TXT method example
3. Add the DNS record to your domain
4. Call the verification endpoint

### Option B: Try HTML Meta Tag
1. Add this to your website's `<head>`:
   ```html
   <meta name="titoproof-token" content="<token-from-step-1>" />
   ```
2. Call the verification endpoint

### Option C: Read Full Documentation
- [README.md](README.md) - Complete API documentation
- [ARCHITECTURE.md](ARCHITECTURE.md) - System design and extensibility
- [SETUP.md](SETUP.md) - Detailed setup instructions
- [API_EXAMPLES.md](API_EXAMPLES.md) - cURL, JavaScript, Python examples

## Common Commands

```bash
# Development with auto-reload
npm run dev

# Production build and run
npm run build
npm start

# Check code quality
npm run lint

# Run tests
npm test
```

## Project Structure at a Glance

```
src/
├── engines/              # Verification methods
│   ├── dns.ts           # DNS TXT verification
│   ├── html.ts          # HTML meta tag verification
│   └── email.ts         # Email domain verification
├── routes/              # API endpoints
│   ├── api.ts           # /api/verify/* endpoints
│   └── public.ts        # /verify/* endpoints
├── app.ts               # Express configuration
├── verificationService.ts  # Core logic
├── database.ts          # In-memory data storage
└── utils.ts             # Helper functions
```

## API Overview

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/` | API documentation |
| GET | `/health` | Health check |
| POST | `/api/verify/generate-token` | Create verification token |
| POST | `/api/verify/verify-domain` | Verify domain ownership |
| GET | `/api/verify/status/:domain` | Check verification status |
| POST | `/api/verify/email-domain` | Verify email domain |
| GET | `/verify/:domain` | Public verification page |

## Example: End-to-End DNS Verification

```bash
# 1. Generate token
TOKEN=$(curl -s -X POST http://localhost:3000/api/verify/generate-token \
  -H "Content-Type: application/json" \
  -d '{"domain":"example.com"}' | jq -r '.data.token')

echo "Your token: $TOKEN"
# Your token: titoproof_550e8400-e29b-41d4-a716-446655440000_1707130200000

# 2. Follow the DNS setup instructions (add TXT record)
#    Name: _titoproof.example.com
#    Value: titoproof_550e8400-e29b-41d4-a716-446655440000_1707130200000

# 3. Wait for DNS propagation (5-30 minutes)

# 4. Verify the domain
curl -X POST http://localhost:3000/api/verify/verify-domain \
  -H "Content-Type: application/json" \
  -d "{
    \"domain\":\"example.com\",
    \"method\":\"DNS_TXT\",
    \"token\":\"$TOKEN\"
  }"

# 5. Check status anytime
curl http://localhost:3000/api/verify/status/example.com

# 6. View public verification page
curl http://localhost:3000/verify/example.com
```

## Troubleshooting

### Port 3000 in use?
```bash
PORT=3001 npm run dev
```

### DNS lookup issues?
```bash
# Test DNS record with nslookup
nslookup -type=TXT _titoproof.example.com
```

### HTML meta tag not found?
1. Make sure it's in the `<head>` section
2. Check that the domain is publicly accessible
3. Verify the exact token value

### Build errors?
```bash
npm install  # Reinstall dependencies
npm run build  # Check for TypeScript errors
```

## Want to extend it?

See [ARCHITECTURE.md](ARCHITECTURE.md) for how to add:
- New verification methods
- Database backends
- Custom proof engines
- Authentication
- Rate limiting

## Questions?

Check the documentation:
- [README.md](README.md) - Full API reference
- [ARCHITECTURE.md](ARCHITECTURE.md) - System design
- [API_EXAMPLES.md](API_EXAMPLES.md) - Code examples
- [SETUP.md](SETUP.md) - Detailed setup

Ready to build? 🚀
