HASAN CR GLORY PANEL V2.0

Included updates:
- HASAN CR branding and profile display name/avatar support
- New registrations start with 0 coins
- Coin purchase requests for 50/100/250/500 coins; admin manually verifies transaction reference and approves/rejects
- Coin ledger for purchases, coupons, admin adjustments and usage
- Support tickets and admin replies
- Login history, account profile settings, password change (existing feature)
- Admin user ban/unban, user search (existing), payment approvals, maintenance mode
- Admin JSON backup download and automatic latest-file snapshots when stored JSON data changes
- Existing notices/announcements, responsive dashboard, existing bot controls retained

Payment contact: https://t.me/rudrohasan5967468959

IMPORTANT:
1. This project archive's app.py uses JSON files for users/coupons/etc.; no Firebase SDK/config or Firebase integration was present in the supplied ZIP. This update does not add Firebase.
2. Coin payments are manual-reference requests, not an automatic payment gateway. Verify payments independently before approving.
3. Set a strong ADMIN_PASSWORD environment variable before deployment. The existing source contains a fallback admin password; replace it before public deployment.
4. Backups contain account records and hashed passwords. Keep downloaded backups private.
5. Existing JSON files are preserved when deploying over the same persistent storage. Do not delete users.json or other runtime data files.

Run using the existing deployment method and requirements.txt.
