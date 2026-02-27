# HIPAA Compliance

Client Sync includes a comprehensive HIPAA compliance mode designed for healthcare providers, therapists, and other covered entities that handle Protected Health Information (PHI). When enabled, it activates field-level encryption, immutable audit logging, export restrictions, and external sync anonymization.

> **Disclaimer:** This plugin provides technical tools to assist with HIPAA compliance but does not guarantee compliance. HIPAA also requires administrative safeguards (workforce training, incident response plans, Business Associate Agreements) and physical safeguards (facility access controls, workstation security) that are outside the scope of any software. Consult with a HIPAA compliance specialist to ensure your organization meets all requirements.

---

## Quick Setup

HIPAA mode requires two constants in your `wp-config.php` file (add them before the line that says *"That's all, stop editing!"*):

```php
// Enable HIPAA compliance mode
define( 'CLISYC_HIPAA_MODE', true );

// Encryption key — minimum 32 characters, 64+ recommended
// Generate your own secure key and keep a backup in a safe place
define( 'CLISYC_ENCRYPTION_KEY', 'your-secure-random-key-at-least-32-characters-long' );
```

After adding these constants, go to **Settings > HIPAA Compliance** in the WordPress admin to verify your configuration. The status cards at the top will confirm that HIPAA Mode, Encryption, and Audit Logging are all active.

---

## Setup Steps

### Step 1: Enable HIPAA Mode

HIPAA mode can be enabled in two ways:

| Method | How | Security Level |
|--------|-----|----------------|
| **wp-config.php constant** (recommended) | `define( 'CLISYC_HIPAA_MODE', true );` | Highest — cannot be disabled from the admin UI |
| **Admin toggle** | Settings > HIPAA Compliance > Enable checkbox | Lower — any admin can disable it |

When the `CLISYC_HIPAA_MODE` constant is defined, it takes precedence and the admin toggle is locked. This prevents accidental deactivation.

### Step 2: Configure the Encryption Key

The encryption key is **required** for PHI protection. Without it, HIPAA mode will show a persistent admin warning and sensitive data will not be encrypted.

```php
define( 'CLISYC_ENCRYPTION_KEY', 'your-secure-random-key-here' );
```

**Key requirements:**
- Minimum **32 characters** (for AES-256 encryption)
- 64+ characters recommended for maximum security
- Must not contain common placeholder strings (`change-this`, `xxxxxxxx`, `12345678`, etc.)
- Must be defined in `wp-config.php` — never store it in the database

**Generating a key:**
Visit the **Settings > HIPAA Compliance** tab in your WordPress admin. A randomly generated key is displayed in the setup guide that you can copy directly into your `wp-config.php`.

Alternatively, generate one from the command line:

```bash
# Using OpenSSL
openssl rand -hex 32

# Using PHP
php -r "echo bin2hex(random_bytes(32)) . PHP_EOL;"
```

> **WARNING:** Once you encrypt data with a key, you **cannot change it** without losing access to all previously encrypted data. Store a backup of this key in a secure location (e.g., a password manager or encrypted vault). Include it in your disaster recovery plan.

### Step 3: Verify Audit Logging

Audit logging activates automatically when HIPAA mode is enabled. No additional configuration is needed.

Go to **Settings > HIPAA Compliance** and confirm that the "Audit Logging Ready" status card is green. You can also click **View Audit Logs** to see the log viewer.

**Retention period:**
- HIPAA requires a minimum of **6 years** (2,190 days) of audit log retention
- Default is **7 years** (2,555 days) to provide a safety buffer
- Configurable on the HIPAA Compliance settings tab (minimum enforced: 2,190 days)
- Old logs are automatically purged via a scheduled cron job

### Step 4: Configure Data Anonymization

When syncing appointments to external calendars (Google Calendar, Outlook, etc.), PHI should be anonymized to prevent disclosure to third-party services.

On the **Settings > HIPAA Compliance** tab, ensure "Anonymize data in external calendar sync" is checked (enabled by default). When active, synced events show generic text like "Appointment" instead of client names and details.

---

## What HIPAA Mode Enables

| Feature | Description |
|---------|-------------|
| **Field-Level Encryption** | Sensitive appointment fields are encrypted at rest using AES-256-GCM (authenticated encryption). Each value gets a unique initialization vector (IV) and authentication tag to prevent tampering. |
| **Comprehensive Audit Logging** | All PHI access is logged with who, what, when, and where (user ID, action, timestamp, IP address, user agent). Logs are immutable and retained for 6+ years. |
| **Export Restrictions** | Bulk data exports (CSV, database dumps) are blocked when HIPAA mode is active to prevent accidental PHI disclosure. |
| **External Sync Anonymization** | Client names and details are replaced with generic placeholders when syncing to Google Calendar or other external calendars. |
| **Admin Notifications** | Persistent admin warnings appear if the encryption key is missing, too short, or appears to be a placeholder. |
| **Decryption Audit Trail** | Every time encrypted PHI is decrypted for display, the access is logged (deduplicated per request to avoid log flooding). |

---

## Encryption Details

Client Sync uses **AES-256-GCM** (Galois/Counter Mode) for all new encryption operations. This provides both confidentiality and integrity protection — if encrypted data is tampered with in the database, decryption will fail rather than returning corrupted data.

**Technical details:**
- Algorithm: `aes-256-gcm`
- Key derivation: HKDF (RFC 5869) with SHA-256 and domain separation (`clisyc-encryption-v2`)
- IV: 12 bytes, randomly generated per encryption (NIST recommended)
- Auth tag: 16 bytes
- Storage format: `$CLISYC_ENC$2:base64(iv):base64(ciphertext):base64(tag)`
- Requires: PHP OpenSSL extension

**What gets encrypted:**
- Appointment notes
- Custom fields marked as "sensitive" in the Custom Fields admin
- Fields matching built-in sensitive patterns: `_clisyc_medical_*`, `_clisyc_health_*`, `_clisyc_diagnosis_*`, `_clisyc_treatment_*`, `_clisyc_medication_*`, `_clisyc_ssn`, `_clisyc_insurance_*`, `_clisyc_phi_*`

To mark a custom booking field as sensitive, go to **Custom Fields > Booking Fields** and enable the "Sensitive" flag on the field. When HIPAA mode is active, values in these fields will be automatically encrypted before being saved to the database.

**Legacy support:** Data encrypted with the earlier v1 format (AES-256-CBC) is still decryptable. New encryptions always use v2 (GCM).

---

## Audit Log

The audit log records every interaction with PHI. It is stored in a dedicated database table (`wp_clisyc_audit_logs`) and can be viewed from the **Audit Logs** admin page.

**What is logged:**

| Event | Details Captured |
|-------|-----------------|
| Appointment viewed (frontend) | User, appointment ID, client ID |
| Appointment created/edited (admin) | User, appointment ID, post status, context |
| Appointment trashed or deleted | User, appointment ID, client ID, deletion type |
| Manager dashboard edits (frontend) | User, appointment ID, updated fields |
| Client profile viewed | User, client ID, whether own or other |
| Client profile edited | User, client ID |
| CSV/PDF/report exports | User, export type, format, filters applied |
| HIPAA settings changes | User, setting name, old and new values |
| User login/logout | User ID (only for users with PHI access) |
| Encrypted field decrypted | User, field key, appointment ID |
| Audit log itself viewed | User (meta-logging) |

**Each log entry records:**
- User ID and username
- Action type (view, create, edit, delete, export, login, logout, decrypt)
- Object type and ID
- IP address (with proxy-aware detection for Cloudflare, X-Forwarded-For, etc.)
- User agent string
- Request URI
- Timestamp (UTC)
- Additional context metadata (JSON)

---

## Compliance Checklist

HIPAA compliance has three categories of safeguards. This plugin addresses the technical safeguards; the other two are your responsibility.

### Technical Safeguards (This Plugin)
- ☑ Data encryption at rest (AES-256-GCM)
- ☑ Audit logging with 6+ year retention
- ☑ Access controls (HIPAA mode restrictions)
- ☑ Transmission security (external sync anonymization)

### Administrative Safeguards (Your Responsibility)
- ☐ Security management process and risk analysis
- ☐ Workforce training on PHI handling
- ☐ Business Associate Agreements (BAAs) with hosting providers, payment processors, etc.
- ☐ Incident response and breach notification procedures
- ☐ Contingency and backup plans (including encryption key backup)

### Physical Safeguards (Your Responsibility)
- ☐ Facility access controls
- ☐ Workstation security policies
- ☐ Device and media controls

---

## Hosting Considerations

For HIPAA compliance, your WordPress hosting environment matters:

- **SSL/TLS:** Your site must use HTTPS to encrypt data in transit. Most hosts provide free SSL certificates via Let's Encrypt.
- **BAA:** Your hosting provider should be willing to sign a Business Associate Agreement. Some WordPress hosts that offer BAAs include: Cloudways, AWS, Liquid Web, and HIPAA Vault.
- **Database encryption:** While Client Sync encrypts sensitive fields at the application level, full-disk or database-level encryption adds an additional layer of protection.
- **Backups:** Ensure your backup strategy includes the `CLISYC_ENCRYPTION_KEY`. Without it, encrypted data in backups is unrecoverable.
- **Access control:** Limit wp-admin access to authorized personnel. Consider IP whitelisting, two-factor authentication, and strong password policies.

---

## Troubleshooting

### "Encryption key is not defined" warning
Add the `CLISYC_ENCRYPTION_KEY` constant to your `wp-config.php`. See [Step 2](#step-2-configure-the-encryption-key).

### "Encryption key is too short" warning
Your key must be at least 32 characters. Generate a new one using the methods described in Step 2.

### "Encryption key appears to be a placeholder" warning
Your key contains a common placeholder pattern. Replace it with a randomly generated key.

### Audit logs are not appearing
1. Verify HIPAA mode is active on the **Settings > HIPAA Compliance** tab
2. Check that the audit log table exists — the plugin creates it automatically, but database permission issues can prevent this
3. Look for errors in `wp-content/debug.log` if `WP_DEBUG` is enabled

### Cannot decrypt previously encrypted data
This usually means the `CLISYC_ENCRYPTION_KEY` has been changed or removed. The key used to encrypt data must be the same key used to decrypt it. If you have lost the original key, the encrypted data cannot be recovered.

---

## Related Pages

- [Settings Reference](Settings-Reference) — All configuration options including the HIPAA tab
- [Notifications](Notifications) — Email templates and PHI considerations
- [Getting Started](Getting-Started) — Initial plugin setup
- [HIPAA Security Rule (HHS.gov)](https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html) — Official HIPAA regulations
