# Next.js + NestJS Crypto Information Website Architecture

## High-Level Architecture
```
[ Next.js (Frontend) ]
   ├─ SSR / SSG / SEO
   ├─ UI, charts, pages
   └─ Calls NestJS API

[ NestJS (Backend) ]
   ├─ Fetch crypto data
   ├─ Cache + rate-limit
   ├─ Normalize responses
   └─ Optional auth / DB

[ External APIs ]
   ├─ CoinGecko
   ├─ Binance
   └─ News APIs
```

## Responsibilities Split (Important)

### Next.js (App Router)
- SEO pages (e.g., `/coins/bitcoin`).
- Server Components for initial data.
- Client Components for charts.
- No direct 3rd-party API calls (avoid rate limits).

### NestJS
- Central API gateway.
- Caching (Redis / memory).
- Cron jobs for updates.
- API normalization.
- Security (API keys hidden).

## Backend: NestJS Structure
```
src/
 ├─ modules/
 │   ├─ market/
 │   │   ├─ market.controller.ts
 │   │   ├─ market.service.ts
 │   │   └─ dto/
 │   ├─ coins/
 │   ├─ news/
 │   └─ health/
 ├─ common/
 │   ├─ cache/
 │   ├─ rate-limit/
 │   └─ interceptors/
 ├─ app.module.ts
```

### Example: Market Controller
```ts
@Controller('market')
export class MarketController {
  constructor(private readonly service: MarketService) {}

  @Get('coins')
  getCoins() {
    return this.service.getTopCoins();
  }

  @Get('coin/:id')
  getCoin(@Param('id') id: string) {
    return this.service.getCoinDetails(id);
  }
}
```

### Example: Market Service (CoinGecko)
```ts
@Injectable()
export class MarketService {
  async getTopCoins() {
    const { data } = await axios.get(
      'https://api.coingecko.com/api/v3/coins/markets',
      { params: { vs_currency: 'usd' } }
    );
    return data;
  }
}
```

## Caching (CRITICAL for Crypto APIs)

### NestJS Cache Manager
```ts
CacheModule.register({
  ttl: 60, // seconds
  isGlobal: true,
});
```

### Redis for Production
- High traffic.
- Stable performance.

## Frontend: Next.js Data Fetch
```ts
// Server Component
const res = await fetch(
  `${process.env.API_URL}/market/coins`,
  { cache: 'no-store' }
);
const coins = await res.json();
```

## Environment Variables

### Next.js
```
NEXT_PUBLIC_API_URL=https://api.yoursite.com
```

### NestJS
```
COINGECKO_API_URL=https://api.coingecko.com
```

## Deployment Strategy

### Backend (NestJS)
- Docker + VPS.
- Railway / Render.
- Fly.io.

### Frontend (Next.js)
- Vercel.
- Cloudflare Pages.

## Scaling Plan (When Traffic Grows)
- Redis caching.
- CDN caching.
- Background cron jobs.
- WebSockets for live prices.
- Read replicas.

## Security Best Practices
- Rate limiting.
- CORS control.
- API key rotation.
- Request validation (DTOs).

## Optional Enhancements
- User watchlists.
- Alerts.
- Admin panel.
- AI summaries of news.
