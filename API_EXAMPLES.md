/**
 * Example API test requests
 * Run the server first: npm run dev
 * Then execute these examples with curl or Postman
 */

// ============================================
// 1. HEALTH CHECK
// ============================================

// cURL
curl http://localhost:3000/health

// Response
{
  "status": "ok",
  "timestamp": "2026-02-05T10:30:00.000Z"
}

// ============================================
// 2. GENERATE VERIFICATION TOKEN
// ============================================

// cURL
curl -X POST http://localhost:3000/api/verify/generate-token \
  -H "Content-Type: application/json" \
  -d '{"domain": "example.com"}'

// JavaScript/Fetch
fetch('http://localhost:3000/api/verify/generate-token', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ domain: 'example.com' })
})
.then(r => r.json())
.then(console.log)

// Python/Requests
import requests

response = requests.post(
  'http://localhost:3000/api/verify/generate-token',
  json={'domain': 'example.com'}
)
print(response.json())

// Response
{
  "success": true,
  "data": {
    "token": "titoproof_550e8400-e29b-41d4-a716-446655440000_1707130200000",
    "domain": "example.com",
    "methods": ["DNS_TXT", "HTML_META"],
    "expiresAt": "2026-02-06T10:30:00.000Z",
    "createdAt": "2026-02-05T10:30:00.000Z",
    "setupInstructions": {
      "DNS_TXT": "To verify ownership of example.com via DNS:\n\n1. Access your domain's DNS settings...",
      "HTML_META": "To verify ownership of example.com via HTML meta tag:\n\n1. Add this line to the <head> section..."
    }
  }
}

// ============================================
// 3. VERIFY DOMAIN - DNS TXT METHOD
// ============================================

// Before running this:
// 1. Get a token from the endpoint above
// 2. Add DNS TXT record: _titoproof.example.com with value: <token>
// 3. Wait for DNS propagation (5-30 minutes)
// 4. Run this request

// cURL
curl -X POST http://localhost:3000/api/verify/verify-domain \
  -H "Content-Type: application/json" \
  -d '{
    "domain": "example.com",
    "method": "DNS_TXT",
    "token": "titoproof_550e8400-e29b-41d4-a716-446655440000_1707130200000"
  }'

// Response (Success)
{
  "success": true,
  "data": {
    "id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
    "domain": "example.com",
    "method": "DNS_TXT",
    "token": "titoproof_550e8400-e29b-41d4-a716-446655440000_1707130200000",
    "verified": true,
    "hash": "abc123def456...",
    "timestamp": "2026-02-05T10:30:00.000Z",
    "metadata": {
      "verified": true,
      "recordName": "_titoproof.example.com",
      "foundRecords": ["titoproof_550e8400-e29b-41d4-a716-446655440000_1707130200000"]
    }
  }
}

// Response (Failure)
{
  "error": "Verification failed - token not found in domain"
}

// ============================================
// 4. VERIFY DOMAIN - HTML META TAG METHOD
// ============================================

// Before running this:
// 1. Get a token from the endpoint above
// 2. Add meta tag to your website's <head>:
//    <meta name="titoproof-token" content="<token>" />
// 3. Run this request

// cURL
curl -X POST http://localhost:3000/api/verify/verify-domain \
  -H "Content-Type: application/json" \
  -d '{
    "domain": "example.com",
    "method": "HTML_META",
    "token": "titoproof_550e8400-e29b-41d4-a716-446655440000_1707130200000"
  }'

// Response (Success)
{
  "success": true,
  "data": {
    "id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
    "domain": "example.com",
    "method": "HTML_META",
    "token": "titoproof_550e8400-e29b-41d4-a716-446655440000_1707130200000",
    "verified": true,
    "hash": "abc123def456...",
    "timestamp": "2026-02-05T10:30:00.000Z",
    "metadata": {
      "verified": true,
      "url": "https://example.com",
      "foundToken": "titoproof_550e8400-e29b-41d4-a716-446655440000_1707130200000"
    }
  }
}

// ============================================
// 5. GET VERIFICATION STATUS
// ============================================

// cURL
curl http://localhost:3000/api/verify/status/example.com

// Response (Verified)
{
  "verified": true,
  "data": {
    "id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
    "domain": "example.com",
    "method": "DNS_TXT",
    "token": "titoproof_550e8400-e29b-41d4-a716-446655440000_1707130200000",
    "verified": true,
    "hash": "abc123def456...",
    "timestamp": "2026-02-05T10:30:00.000Z"
  }
}

// Response (Not Verified)
{
  "verified": false,
  "message": "Domain not verified"
}

// ============================================
// 6. VERIFY EMAIL DOMAIN
// ============================================

// Verify that an email domain matches a verified website

// cURL
curl -X POST http://localhost:3000/api/verify/email-domain \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "domain": "example.com"
  }'

// Response (Match - when domain is verified)
{
  "success": true,
  "data": {
    "verified": true,
    "emailDomain": "example.com",
    "verifiedDomain": "example.com",
    "proof": {
      "id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "domain": "example.com",
      "method": "DNS_TXT",
      "verified": true,
      "hash": "abc123def456...",
      "timestamp": "2026-02-05T10:30:00.000Z"
    }
  }
}

// Response (No Match)
{
  "success": false,
  "data": {
    "verified": false,
    "emailDomain": "different.com",
    "verifiedDomain": "example.com"
  }
}

// ============================================
// 7. PUBLIC VERIFICATION STATUS PAGE
// ============================================

// cURL
curl http://localhost:3000/verify/example.com

// Response (Verified)
{
  "verified": true,
  "domain": "example.com",
  "verificationMethod": "DNS TXT Record",
  "verifiedAt": "2026-02-05T10:30:00.000Z",
  "formattedDate": "February 5, 2026, 10:30:00 AM UTC",
  "proofId": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "proofHash": "abc123def456...",
  "details": {
    "method": "DNS_TXT",
    "timestamp": "2026-02-05T10:30:00.000Z",
    "metadata": {}
  }
}

// Response (Not Verified)
{
  "verified": false,
  "domain": "example.com",
  "message": "Domain is not verified"
}

// ============================================
// 8. API DOCUMENTATION
// ============================================

// cURL
curl http://localhost:3000

// Response
{
  "name": "TitoProof Backend",
  "version": "0.1.0",
  "description": "Verification infrastructure for website ownership and domain validation",
  "endpoints": { /* ... */ }
}
