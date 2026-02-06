# Setup Instructions

## Prerequisites
- Node.js 18 or higher
- npm 9 or higher

## Installation Steps

### 1. Clone/Download the Project
```bash
cd titoproof-backend
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Build the Project
```bash
npm run build
```

### 4. Start the Server

**Development Mode (with auto-reload):**
```bash
npm run dev
```

**Production Mode:**
```bash
npm start
```

The server will start at `http://localhost:3000`

### 5. Verify Installation
Open your browser or use curl:
```bash
curl http://localhost:3000/health
```

You should see:
```json
{"status":"ok","timestamp":"2026-02-05T10:30:00.000Z"}
```

## Quick Test

### 1. Generate a Verification Token
```bash
curl -X POST http://localhost:3000/api/verify/generate-token \
  -H "Content-Type: application/json" \
  -d '{"domain":"example.com"}'
```

Response will include:
- `token` - The verification token
- `setupInstructions` - How to set up DNS or HTML meta tag

### 2. Verify Domain Ownership
After setting up the DNS TXT record or HTML meta tag:

```bash
curl -X POST http://localhost:3000/api/verify/verify-domain \
  -H "Content-Type: application/json" \
  -d '{
    "domain":"example.com",
    "method":"DNS_TXT",
    "token":"titoproof_..."
  }'
```

### 3. Check Verification Status
```bash
curl http://localhost:3000/api/verify/status/example.com
```

### 4. Public Verification Page
```bash
curl http://localhost:3000/verify/example.com
```

## Configuration

### Environment Variables
Create a `.env` file (optional):
```
PORT=3000
NODE_ENV=development
```

## API Documentation
Once the server is running, visit:
```
http://localhost:3000
```

This will show all available endpoints and their usage.

## Development Commands

```bash
# Start development server
npm run dev

# Build TypeScript
npm run build

# Run production server
npm start

# Lint code
npm run lint

# Run tests
npm test
```

## Project Structure

```
src/
├── engines/              # Verification engines
│   ├── dns.ts           # DNS TXT verification
│   ├── html.ts          # HTML meta tag verification
│   └── email.ts         # Email domain verification
├── routes/              # API routes
│   ├── api.ts           # Private API endpoints
│   └── public.ts        # Public verification pages
├── app.ts               # Express server configuration
├── index.ts             # Entry point
├── types.ts             # TypeScript type definitions
├── database.ts          # In-memory database
├── utils.ts             # Utility functions
└── verificationService.ts  # Core verification logic
```

## Next Steps

1. **Read the README.md** for comprehensive API documentation
2. **Review the code** in `src/` for implementation details
3. **Extend with more verification methods** by creating new engines in `src/engines/`
4. **Set up database** - Replace in-memory database in `src/database.ts` with PostgreSQL or MongoDB
5. **Add authentication** for admin endpoints
6. **Deploy to production** - Configure HTTPS, rate limiting, and monitoring

## Troubleshooting

### Port Already in Use
If port 3000 is already in use:
```bash
PORT=3001 npm run dev
```

### DNS Verification Issues
- Ensure DNS record is fully propagated (can take 5-30 minutes)
- Use `nslookup` or `dig` to verify DNS record exists:
  ```bash
  nslookup -type=TXT _titoproof.example.com
  ```

### HTML Meta Tag Issues
- Ensure meta tag is in the `<head>` section
- Check that the website is publicly accessible
- Verify the exact token value matches

## Support

Refer to README.md for complete API documentation and examples.
