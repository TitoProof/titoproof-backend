# Production Deployment Guide

Ready to deploy TitoProof to production? Follow this guide.

## Pre-Deployment Checklist

- [ ] Build passes without errors (`npm run build`)
- [ ] All tests pass (`npm test`)
- [ ] Environment variables configured
- [ ] Database set up and tested
- [ ] HTTPS certificate obtained
- [ ] Rate limiting configured
- [ ] Monitoring set up
- [ ] Backup strategy in place
- [ ] Security audit complete

## Environment Variables

Create `.env` file with production values:

```env
# Server
PORT=3000
NODE_ENV=production

# Database (if using PostgreSQL)
DB_HOST=db.example.com
DB_PORT=5432
DB_NAME=titoproof_prod
DB_USER=titoproof
DB_PASSWORD=<strong-password>
DB_SSL=true

# API Security
API_KEYS=key1,key2,key3
RATE_LIMIT_MAX=100
RATE_LIMIT_WINDOW_MS=900000

# CORS
ENABLE_CORS=true
CORS_ORIGIN=https://app.example.com

# Webhooks
WEBHOOK_TIMEOUT=10000
WEBHOOK_RETRY_COUNT=3
```

## 1. Database Setup

### Option A: PostgreSQL (Recommended)

```bash
# Create database
createdb titoproof_prod

# Create user
createuser titoproof -P  # Set strong password

# Set permissions
psql titoproof_prod
GRANT ALL PRIVILEGES ON DATABASE titoproof_prod TO titoproof;

# Run migrations (from your migration system)
```

### Option B: MongoDB

```bash
# If using MongoDB, implement src/db/mongodb.ts
# See DEVELOPER_GUIDE.md for template
```

## 2. Security Configuration

### Enable HTTPS

```typescript
// src/app.ts
import https from 'https';
import fs from 'fs';

const key = fs.readFileSync(process.env.SSL_KEY_PATH);
const cert = fs.readFileSync(process.env.SSL_CERT_PATH);

https.createServer({ key, cert }, app).listen(443);
```

### Add Rate Limiting

```bash
npm install express-rate-limit
```

```typescript
// src/middleware/rateLimit.ts
import rateLimit from 'express-rate-limit';

export const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100,
  standardHeaders: true,
  legacyHeaders: false,
});

// Apply in src/routes/api.ts
app.use('/api/verify', apiLimiter);
```

### Add API Authentication

See DEVELOPER_GUIDE.md for authentication implementation.

## 3. Deployment Platforms

### Option A: Docker

Create `Dockerfile`:

```dockerfile
FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy source
COPY dist ./dist

# Expose port
EXPOSE 3000

# Start server
CMD ["node", "dist/index.js"]
```

Create `.dockerignore`:

```
node_modules
npm-debug.log
.git
.gitignore
README.md
SETUP.md
DEVELOPER_GUIDE.md
src
.env
.env.local
```

Build and run:

```bash
docker build -t titoproof:latest .
docker run -p 3000:3000 --env-file .env titoproof:latest
```

### Option B: Heroku

```bash
# Create app
heroku create titoproof

# Set environment variables
heroku config:set NODE_ENV=production
heroku config:set DB_HOST=<db-url>

# Deploy
git push heroku main
```

### Option C: AWS EC2

```bash
# SSH into instance
ssh -i key.pem ubuntu@instance.ip

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Clone repo
git clone https://github.com/yourrepo/titoproof
cd titoproof

# Install & build
npm install
npm run build

# Start with PM2
npm install -g pm2
pm2 start dist/index.js --name "titoproof"
pm2 save
pm2 startup
```

### Option D: AWS Lambda + API Gateway

Create `serverless.yml`:

```yaml
service: titoproof

provider:
  name: aws
  runtime: nodejs18.x
  environment:
    DB_HOST: ${env:DB_HOST}

functions:
  api:
    handler: dist/index.handler
    events:
      - http:
          path: /{proxy+}
          method: ANY
```

Deploy:

```bash
npm install -g serverless
serverless deploy
```

## 4. Monitoring & Logging

### Application Logging

```bash
npm install winston
```

```typescript
// src/utils/logger.ts
import winston from 'winston';

export const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' }),
  ],
});

if (process.env.NODE_ENV !== 'production') {
  logger.add(new winston.transports.Console({
    format: winston.format.simple(),
  }));
}
```

### Health Checks

Ensure your deployment platform monitors `/health`:

```
GET /health
Response: { "status": "ok", "timestamp": "..." }
```

Configure alerts if endpoint fails 3 times in a row.

### Error Tracking

```bash
npm install @sentry/node
```

```typescript
// src/app.ts
import * as Sentry from "@sentry/node";

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 1.0,
});

app.use(Sentry.Handlers.errorHandler());
```

## 5. Performance Optimization

### Enable Compression

```bash
npm install compression
```

```typescript
// src/app.ts
import compression from 'compression';
app.use(compression());
```

### Caching

```bash
npm install redis
```

```typescript
// src/utils/cache.ts
import redis from 'redis';

const client = redis.createClient({
  host: process.env.REDIS_HOST,
  port: process.env.REDIS_PORT,
});

export async function getCachedProof(domain: string) {
  const cached = await client.get(`proof:${domain}`);
  return cached ? JSON.parse(cached) : null;
}
```

## 6. Backup Strategy

### Database Backups

```bash
# Daily PostgreSQL backup
0 2 * * * pg_dump titoproof_prod > /backups/titoproof_$(date +\%Y\%m\%d).sql

# Upload to S3
0 3 * * * aws s3 cp /backups/ s3://backups/titoproof/
```

### Application Code

Use git tags for releases:

```bash
git tag -a v1.0.0 -m "Production release"
git push origin v1.0.0
```

## 7. Zero-Downtime Deployment

### Blue-Green Deployment

```bash
# Start new version (green)
PORT=3001 NODE_ENV=production npm start &

# Test endpoints
curl http://localhost:3001/health

# Switch traffic (via load balancer)
# Then stop old version (blue)
```

### Database Migrations

```bash
# Run migrations before deployment
npm run migrate

# Deploy new version
npm run build
npm run deploy
```

## 8. SSL/TLS Certificate

### Let's Encrypt (Free)

```bash
# Install certbot
sudo apt-get install certbot python3-certbot-nginx

# Get certificate
sudo certbot certonly --standalone -d titoproof.io -d api.titoproof.io

# Auto-renewal
sudo certbot renew --dry-run
```

### Configure with Node.js

```typescript
// src/app.ts
import https from 'https';
import fs from 'fs';

const options = {
  key: fs.readFileSync('/etc/letsencrypt/live/titoproof.io/privkey.pem'),
  cert: fs.readFileSync('/etc/letsencrypt/live/titoproof.io/fullchain.pem'),
};

https.createServer(options, app).listen(443);
http.createServer((req, res) => {
  res.writeHead(301, { "Location": `https://${req.headers.host}${req.url}` });
  res.end();
}).listen(80);
```

## 9. Scaling Considerations

### Horizontal Scaling

1. **Load Balancer:** NGINX, AWS ALB, or HAProxy
2. **Session Store:** Redis (for shared session data)
3. **Database:** PostgreSQL with replication
4. **File Storage:** AWS S3 (for any uploads)

### Configuration

```nginx
# /etc/nginx/sites-available/titoproof
upstream titoproof_servers {
  server localhost:3000;
  server localhost:3001;
  server localhost:3002;
}

server {
  listen 80;
  server_name api.titoproof.io;
  
  location / {
    proxy_pass http://titoproof_servers;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
  }
}
```

## 10. Monitoring Dashboard

### Recommended Tools

- **New Relic:** Application performance monitoring
- **Datadog:** Infrastructure monitoring
- **Prometheus + Grafana:** Open-source monitoring
- **CloudWatch:** If using AWS
- **Papertrail:** Log aggregation

### Key Metrics to Track

- Request latency (p50, p95, p99)
- Error rate
- Token generation rate
- Verification success rate
- DNS query failures
- HTML fetch failures
- Database response time
- API gateway latency

## 11. Disaster Recovery

### RTO/RPO Targets

- Recovery Time Objective (RTO): 30 minutes
- Recovery Point Objective (RPO): 1 hour

### Backup Testing

- Monthly: Test database restore
- Quarterly: Full disaster recovery drill
- As needed: Test specific components

### Incident Response

1. **Alert:** Receive notification
2. **Assess:** Check monitoring dashboards
3. **Mitigate:** Scale up, restart services
4. **Restore:** Failover to backup systems
5. **Analyze:** Post-incident review

## 12. Cost Optimization

### AWS Pricing (Rough Estimates)

- EC2 t3.medium: $30/month
- RDS PostgreSQL: $50/month
- CloudFront CDN: $0.085/GB
- Total: ~$100-200/month for small deployment

### Optimization Tips

- Use spot instances for non-critical services
- Reserve capacity for production (cheaper than on-demand)
- Enable auto-scaling
- Monitor and kill unused resources

## 13. Rollback Procedure

If deployment fails:

```bash
# Check current version
curl https://api.titoproof.io/health

# View deployment history
docker history titoproof:latest

# Rollback to previous version
docker run -p 3000:3000 titoproof:previous

# Or with git
git checkout v1.0.0  # Previous stable tag
npm run build
npm start
```

## Post-Deployment

1. ✅ Verify all endpoints working
2. ✅ Run smoke tests
3. ✅ Check monitoring dashboards
4. ✅ Verify SSL certificate
5. ✅ Test rate limiting
6. ✅ Confirm backups running
7. ✅ Monitor error rates
8. ✅ Check performance metrics

## Support

For issues during deployment:
- Check logs: `tail -f logs/combined.log`
- Test endpoint: `curl https://api.titoproof.io/health`
- Monitor metrics: Check your monitoring service
- Check database: `psql -c "SELECT COUNT(*) FROM proofs;"`

Good luck! 🚀
