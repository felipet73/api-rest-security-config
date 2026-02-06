# Auth Configuration

## Current
- Token TTL: 1h
- Key rotation: enabled
- JWK overlap window: 15 minutes

## Change summary (CR-004-SEM4-GRUPO11)
- Reduced TTL from 24h to 1h
- Enabled key rotation with overlap window

## Client impact
- Clients must refresh tokens at least every 55 minutes.
- Clients must consume JWKS endpoint and handle key rollover.
