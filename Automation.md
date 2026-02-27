# Automation & Slot Generation

Client Sync uses an automated slot generation system to create bookable time slots from your weekly schedules. When enabled, a background process runs every 15 minutes to keep your availability up to date — generating new slots, cleaning up expired ones, sending appointment reminders, and updating the calendar's start date cache.

---

## How It Works

1. You draw availability blocks on each service's **Base Weekly Schedule** (e.g., Monday 9am–5pm)
2. You set the service's **Duration** and **Padding** (e.g., 60 minutes with 15 minutes between)
3. You enable **Auto-Generation** on the **Settings > Automation** tab
4. Every 15 minutes, the cron job:
   - Deletes slots that are in the past
   - Generates new slots from today through the lookahead window
   - Intersects service schedules with resource schedules (if applicable)
   - Skips globally blocked dates and date-specific closures
   - Preserves any slots that already have bookings attached
   - Sends appointment reminders that are due
   - Updates the Smart Start Date cache (if enabled)

The result is a rolling window of bookable slots that customers see on your booking calendar.

---

## Settings

Navigate to **Settings > Automation** in the WordPress admin.

| Setting | Default | Description |
|---------|---------|-------------|
| **Enable Auto-Generation** | Disabled | Master switch. When enabled, the 15-minute cron job begins generating slots. |
| **Generation Lookahead** | 14 days | How many days ahead to generate slots. For example, 14 means customers can book up to two weeks in advance. Increase this if you want to allow bookings further out (e.g., 30 or 60 days). |

### Choosing a Lookahead Period

- **7 days** — Suitable for walk-in-style businesses where clients book same-week
- **14 days** (default) — Good balance for most service businesses
- **30 days** — Recommended for practices where clients book a month ahead
- **60–90 days** — For businesses like vacation rentals or event venues where far-future booking is expected

Larger lookahead periods generate more slots per cycle but the batching system handles this automatically — it will split the work across multiple 15-minute cycles if needed.

---

## Per-Service Configuration

The automation system reads each service's (primary dimension item's) individual settings to determine how to generate slots. These are configured on each service's edit screen:

| Setting | Location | Effect on Generation |
|---------|----------|---------------------|
| **Base Weekly Schedule** | Schedule Editor meta box | Defines the availability template for each day of the week. Draw time blocks to indicate when the service is offered. |
| **Duration** (minutes) | Primary Attributes meta box | How long each slot lasts. A 9am–5pm block with 60-minute duration produces 8 slots. |
| **Padding** (minutes) | Primary Attributes meta box | Gap between consecutive slots. 60-minute duration + 15-minute padding = slots at 9:00, 10:15, 11:30, etc. |
| **Buffer Before** (minutes) | Primary Attributes meta box | Dead time before each slot (e.g., setup time). Not bookable. |
| **Buffer After** (minutes) | Primary Attributes meta box | Dead time after each slot (e.g., cleanup). Not bookable. |
| **Schedule Overrides** | Schedule Editor meta box | Date-specific exceptions: custom hours for a particular date, or mark a date as closed. |

### Automatic vs. Manual Slot Drawing

- **Automatic (recommended):** Draw large availability blocks (e.g., 9am–5pm) and set a Duration. The system subdivides the block into correctly sized and spaced slots.
- **Manual:** Don't set a Duration. Instead, draw each individual slot exactly as you want it (e.g., 9:00–9:45, 10:00–10:45). The system uses these blocks as-is.

---

## Resource Intersection

If your system uses **Resource dimensions** (e.g., Staff, Rooms), the slot generator intersects the service schedule with each resource's schedule. A slot is only generated when both the service and the resource are available at that time.

**Example:**
- Service "Deep Tissue Massage" is available Monday 9am–5pm
- Therapist "Sarah" works Monday 10am–3pm
- Generated slots for the combination "Deep Tissue + Sarah" will only cover 10am–3pm

If a resource is marked as closed on a particular date (via schedule override), no slots are generated for any combination involving that resource on that day — even if the service itself is available.

---

## Global Blocked Periods

Dates added to the **Global Blocked Periods** list (under **Calendars & Availability > Global Blocked Periods**) are skipped entirely during generation. No slots are created for any service on blocked dates. Use this for holidays, office closures, or company-wide events.

---

## Pattern-Based Scheduling

For businesses with rotating schedules (e.g., alternating week patterns), the slot generator supports multi-week pattern templates:

- Define templates A, B, C, etc. on the service's schedule editor
- Set a pattern start date and sequence (e.g., A → B → A → B)
- The generator calculates which week of the pattern each date falls on and applies the correct template

This is useful for medical practices with alternating clinic days, gyms with rotating class schedules, or shared spaces with weekly rotations.

---

## Batch Processing

Generating slots for many services across a long lookahead period can take more time than a single cron cycle allows. The system handles this transparently:

1. Each cron run has a **20-second time limit**
2. If the limit is reached mid-generation, the current progress is saved (which service and which date)
3. The next cron cycle (15 minutes later) resumes from exactly where it left off
4. This continues until the full date range is processed for all services

**Stall detection:** If a batch hasn't updated its progress in over 10 minutes (indicating a crash or fatal error), the system automatically resets and starts fresh on the next cycle.

You can monitor batch progress on the **Settings > Automation** tab, which shows:
- Whether a batch is currently in progress
- Which date and service is being processed
- How many slots have been generated so far

---

## Monitoring & Status

The Automation tab displays real-time status information:

| Status Item | What It Shows |
|-------------|---------------|
| **Last Successful Run** | Timestamp, relative time (e.g., "15 minutes ago"), and number of slots generated |
| **Batch In Progress** | Current processing position (date and service index), slots generated so far |
| **Last Failed Run** | Error message from the most recent failure (if any) |
| **Next Scheduled Run** | When the next cron execution is expected |
| **WP-Cron Status** | Whether WordPress cron is running normally, or if a server cron is detected |

### Force Run

Click the **"Force Run Maintenance Now"** button to immediately execute the full maintenance cycle without waiting for the next scheduled run. This is useful for:
- Testing after changing a service's schedule
- Forcing slot generation after initial setup
- Diagnosing issues with the cron system

---

## WP-Cron vs. Server Cron

WordPress has a built-in pseudo-cron system (WP-Cron) that triggers scheduled tasks when someone visits the site. This works for most sites but has limitations:

| | WP-Cron (Default) | Server Cron (Recommended) |
|---|---|---|
| **Trigger** | Page visits | System scheduler (runs regardless of traffic) |
| **Reliability** | Depends on traffic | Guaranteed execution |
| **Best for** | Small sites with regular traffic | Production sites, low-traffic sites |
| **Setup** | None (automatic) | Requires server/hosting configuration |

### Setting Up Server Cron

For reliable execution, especially on lower-traffic sites, set up a real server cron job:

**Step 1:** Add this constant to your `wp-config.php`:
```php
define( 'DISABLE_WP_CRON', true );
```

**Step 2:** Create a server cron job that runs every 5 minutes:

```bash
# Using wget
*/5 * * * * wget -q -O /dev/null "https://your-site.com/wp-cron.php?doing_wp_cron"

# Using curl
*/5 * * * * curl -s "https://your-site.com/wp-cron.php?doing_wp_cron" > /dev/null 2>&1
```

**Hosting-specific instructions:**

| Host | Method |
|------|--------|
| **cPanel / WHM** | Cron Jobs section → add the wget/curl command above |
| **Plesk** | Scheduled Tasks → "Fetch a URL" → enter your wp-cron.php URL |
| **Kinsta / WP Engine** | Server cron is handled automatically by the host |
| **SiteGround** | Cron Jobs in Site Tools → add the command |
| **Linux SSH** | Run `crontab -e` and add the line |

### Verifying Your Setup

1. Go to **Settings > Automation**
2. Check the **WP-Cron Status** section
3. If server cron is active, it should show "Server Cron Active"
4. Click **Force Run Maintenance Now** and verify "Last Successful Run" updates

---

## What Runs Each Cycle

The 15-minute maintenance cycle performs these tasks in order:

| Step | Task | Details |
|------|------|---------|
| 1 | **Stall Detection** | Checks if a previous batch crashed and resets if needed |
| 2 | **Past Slot Cleanup** | Deletes available slots with dates in the past |
| 3 | **Slot Generation** | Generates new slots for the lookahead window (batched if needed) |
| 4 | **Appointment Reminders** | Sends reminder emails/SMS for upcoming appointments (only after full generation completes) |
| 5 | **Smart Start Date** | Updates the cached "next available date" for the frontend calendar (only after full generation completes) |
| 6 | **Stats Logging** | Records success timestamp and slot count for the status display |

Steps 4 and 5 only run when the full generation batch is complete (not during partial batches).

---

## Troubleshooting

### Slots are not being generated

1. **Check Auto-Generation is enabled** — Settings > Automation > "Enable Auto-Generation" must be checked
2. **Check the primary dimension** — At least one dimension must be set as "Primary" on the System Setup page
3. **Check service schedules** — Each service needs a Base Weekly Schedule with at least one availability block
4. **Force a run** — Click "Force Run Maintenance Now" and check for errors
5. **Check WP-Cron** — If the status shows "Not currently scheduled", WP-Cron may be broken. Set up a server cron.

### Slots stop at a certain date

Increase the **Generation Lookahead** setting. Slots are only generated up to (today + lookahead days).

### "Batch In Progress" never completes

If a batch stays in progress for more than 30 minutes:
- The stall detection should automatically reset it on the next cycle
- If it persists, click "Force Run Maintenance Now" to reset and retry
- Check `wp-content/debug.log` (if `WP_DEBUG` is enabled) for fatal errors during generation

### Duplicate slots appearing

This can happen if concurrent cron runs overlap. The system has deduplication logic, but if duplicates persist:
- Verify only one cron trigger is active (not both WP-Cron and server cron simultaneously without `DISABLE_WP_CRON`)
- Force a fresh run — the cleanup phase removes existing slots before regenerating

### Slots missing for a specific service + resource combination

- Verify the resource has a schedule for that day (an empty schedule means the resource is closed)
- Check the Relationship Graph — the service and resource must be linked
- Check for date-specific overrides that may be closing one of them

### Reminders not sending

Reminders only fire after a complete generation batch (not partial). If generation is split across cycles, reminders wait until the final cycle completes. Also verify:
- Reminder settings are configured under Settings > Notifications
- The reminder lead time matches your expectations

---

## Related Pages

- [Dimensions & Scheduling](Dimensions-and-Scheduling) — How services, staff, and resources work together
- [Settings Reference](Settings-Reference) — All configuration options
- [Shortcodes Reference](Shortcodes-Reference) — Frontend booking form shortcodes
- [Notifications](Notifications) — Email and SMS reminder configuration
