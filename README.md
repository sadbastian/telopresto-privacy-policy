# TeLoPresto Privacy Policy

**Last Updated:** April 18, 2026

## Section 01: Information We Collect

### User-Provided Information
- **Username and Password:** Used to authenticate the collector (cobrador) and access the company's management system
- **PIN Code:** Optional 4-digit PIN for quick login

### Operational Information
- **Client Data:** Names, phone numbers, addresses, business information, and photos of clients assigned to the collector
- **Loan Data:** Loan identifiers, amounts, quotas, payment dates, pending balances, and loan status
- **Payment History:** Collection records, amounts, payment methods (cash or QR), and confirmation status
- **Non-Payment Reasons:** Text notes describing why a client did not pay
- **Reprogramming Requests:** Loan restructuring requests submitted to supervisors

### Device Information
- **FCM Notification Tokens:** Unique device identifier for push notifications
- **Device Platform:** Operating system (Android)

### Camera and Storage
- **Payment Receipts:** Photos taken or selected by the collector as proof of QR payments
- **Client Photos:** Profile pictures, CI (identity card) images, and property photos captured during client registration

## Section 02: How We Use Information

- **Authentication:** Verify the collector's identity through username/password or PIN
- **Loan Management:** Display client portfolios, pending quotas, and collection performance
- **Payment Processing:** Register cash and QR payments, generate pending QR codes via Banco Ganadero
- **Notifications:** Send real-time alerts to the collector when a client pays via WhatsApp QR (Firebase Cloud Messaging)
- **Performance Tracking:** Calculate daily, weekly, and monthly collection metrics per collector
- **Proof Verification:** Store payment receipts so administration can verify and confirm collections

## Section 03: Data Storage

### Local Device Storage
- **User Session:** Collector ID, JWT token, and PIN (if enabled) stored locally to maintain an active session
- **Cached Client List:** Recent clients and their loan status cached for offline viewing

### Server Storage
- Client, loan, payment, and collection data stored on private company servers located in Bolivia
- FCM notification tokens registered on servers for push notification delivery
- Receipt images uploaded and stored on the application server

## Section 04: Third-Party Data Sharing

**Banco Ganadero S.A.**
- Data shared: payment amounts, account references, transaction identifiers, and QR payment verification data
- Purpose: QR code generation and payment status verification

**Firebase (Google)**
- Data shared: Device tokens for push notifications
- Purpose: Payment alerts and operational notifications

The company does not sell, rent, or share personal information with third parties for advertising or marketing purposes.

## Section 05: Device Permissions

| Permission | Purpose |
|-----------|---------|
| Internet | Server connection for authentication, data queries, and payment processing |
| Camera | Capture payment receipts and client identification photos |
| Storage / Photos | Save or attach receipts, CI images, and property photos |
| Notifications | Receive payment alerts and operational updates |
| Location (optional) | Register client location during field visits |

## Section 06: Data Security

- **Encrypted Transmission:** All server communications use HTTPS encryption
- **Token Authentication:** JWT (JSON Web Token) utilized for request authentication, with expiration
- **Password Hashing:** User passwords are stored as SHA-256 hashes with unique salts
- **Role-Based Access:** Collectors can only view and modify data related to their assigned portfolio

## Section 07: Data Retention

- **Local Session Data:** Deleted when the collector logs out
- **Server Data:** Client, loan, and payment records retained during the active commercial relationship and as required by Bolivian financial regulations
- **Receipt Images:** Retained on the server as proof of payment for accounting and audit purposes

## Section 08: User Rights

- **Log Out:** Remove locally stored session data at any time
- **Request Information:** Contact the company to learn what personal data is stored
- **Request Correction:** Ask for corrections to inaccurate personal data
- **Request Deletion:** Ask for removal of personal data (subject to legal and accounting obligations)

## Section 09: Minor Protection

The app is intended exclusively for authorized company collectors over 18 years old. Personal information from minors is not intentionally collected.

## Section 10: Policy Changes

The company reserves the right to update this policy at any time. Changes take effect upon publication. Periodic review is recommended. The "Last Updated" date at the top indicates the most recent revision.

## Section 11: Contact Information

**Email:** desarrolloia@petroboxinc.com
**Phone:** +591 7 738 4819

---

*This policy complies with Google Play Store requirements and applicable Bolivian data protection regulations.*

© 2026 TeLoPresto — PetroBox Inc.
