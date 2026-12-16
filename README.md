# NovaPay — Web App Prototype

## Included
- Responsive mobile-first NovaPay wallet UI
- Dashboard, demo balance, commission summary, quick services
- Demo deposit and withdrawal request forms
- Transaction history and live activity list
- KYC form UI, bonus, profile, support pages
- PWA manifest and service worker

## Important
This is a front-end prototype only. It does not process real payments, verify identity, or provide real wallet balances. Demo requests are stored only in the browser's localStorage and are not visible to an administrator or another device.

## Next production steps
1. Create Firebase project and configure Authentication.
2. Add a trusted backend (Cloud Functions or a separate server) for all balance and ledger changes.
3. Implement admin roles and Firestore security rules.
4. Integrate only an authorized payment provider's official API.
5. Add secure KYC storage, consent, retention and access controls.
6. Package the tested PWA into an Android app using a Trusted Web Activity or a maintained Android wrapper.
7. Complete security, compliance and payment-provider testing before enabling real-money transactions.

## Run
Upload the contents to a static web host and open `index.html` over HTTPS. For local testing, use any simple static HTTP server.
