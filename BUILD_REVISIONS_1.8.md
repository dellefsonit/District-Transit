# School Bus Route & Fleet Dispatch — Build & Revision List

- **Project Name:** School Bus Route & Fleet Dispatch (`district-transit`)
- **Snapshot Timestamp:** 2026-12-29T04:55:00-08:00 (UTC-8)
- **Package Version (`package.json`):** `0.0.0` (application revision `2026-12-29.0`)
- **Runtime Stack:** Node.js 22+, Express 4, React 19, Vite 8.3, TypeScript 7, Tailwind CSS 4.3, `esbuild` 0.28
- **Target Linux Platform:** Rocky Linux 9 / AlmaLinux 9 (Apache `httpd` + `mod_ssl`, MariaDB 10.5+, Node.js 22 + `npm`)
- **Export Packages:** Full Install ZIP (`district-transit-linux-package.zip`, includes `setup-rocky-alma9.sh` + `update-rocky-alma9.sh`) and Update ZIP (`district-transit-update-package.zip`, safe in-place upgrade; `.data/`, `.env`, `node_modules/`, and `dist/` excluded from both exports)

---

## Revision History

### Rev `2026-12-29.0` — Update Package, Persistent Hashed Sessions, School Details Modal & Multi-District Defaults
- Added safe in-place Linux upgrade script (`scripts/update-rocky-alma9.sh` with `--dry-run`, timestamped backups, automatic rollback, and data preservation) and `UPDATE_LINUX.md`.
- Added **Update ZIP** export (`GET /api/admin/export-update-zip`, `district_admin` only) alongside the **Full Install ZIP** (`GET /api/admin/export-zip`, which now includes both installation and update scripts).
- Fixed session persistence across page refreshes and server restarts using `HttpOnly; SameSite=None; Secure; Partitioned` cookies (with reverse-proxy/origin HTTPS detection), SHA-256 hashed session storage in `.data/auth-store.json`, same-origin CSRF protection on cookie-authenticated mutations, and non-sensitive active tab restoration.
- Fixed **Add School** in District Management to always open a dedicated **Add / Edit School Building** window (`SchoolBuildingModal.tsx`) supporting name, grade levels, office phone, address, contact, bell schedule, and bus loop notes.
- Replaced all real-location sample data, defaults, placeholders, and docs with generic fictional data so the app works for any school district, and redirected initial first-run administrator setup directly to **District Management**.

### Rev `2026-12-22.4` — Blank Admin Login & Downloadable Revision Manifest
- Removed pre-filled administrator email (`emailHint`) from the District & School Administration sign-in box and stopped returning admin email addresses from unauthenticated `GET /api/admin/status`.
- Set `autoComplete="off"` and a generic neutral placeholder (`Enter your email address`) on the administrator email input.
- Added `BUILD_REVISIONS.md`, included it in `server/projectZip.ts`, added authenticated `GET /api/admin/revisions` (District Administrator only), and added a **Revision List** download button next to **Download Server ZIP**.

### Rev `2026-12-22.3` — Authoritative Server Role Sync
- Added `GET /api/admin/me` and included `currentUser` in `GET /api/admin/users` so the client always reflects the server's authoritative administrator role (`district_admin` or `route_admin`).
- Updated `App.tsx` and `AdminUsersPanel.tsx` to refresh the active profile from the server on sign-in and self-edit, display the active role in the footer, and only show the read-only Route Administrator notice when confirmed by the server.
- Added a startup lockout-recovery guard in `server.ts` so if no active `district_admin` exists after loading `.data/auth-store.json`, the primary active administrator account is promoted automatically.

### Rev `2026-12-22.2` — Staff Admin, Parent Account & Student Assignment Management
- Upgraded `.data/auth-store.json` from schema v1 (`adminAccount`) to v2 (`adminAccounts`) with seamless migration preserving existing credentials, password hashes, and 2FA secrets as `district_admin`.
- Added **Users & Access → District Users & Route Admins** (`AdminUsersPanel.tsx`): add users, edit names/roles, enable/disable, reset passwords, reset 2FA, and remove users (District Administrator write access; Route Administrator read-only). Blocks self-disable, self-deletion, and removing/demoting the last active District Administrator.
- Added **Users & Access → Parent Accounts & Student Assignments** (`FamilyAccessPanel.tsx`): create, edit, enable/disable, reset passcode + MFA, and delete parent/family accounts; assign or reassign students via both a searchable **Assign Students** dialog and an inline **Student Assignments** table; resolve family **Submitted Notices**.
- Enforced authoritative `studentFamilyAssignments` and account `active` flags across family login/claim/portal/notice endpoints; disabling a family account revokes active sessions immediately.
- Restricted `GET /api/admin/export-zip` (**Download Server ZIP**) to `district_admin` only.
- Updated `scripts/schema.sql` (`families.active`, `admin_accounts.id` as `VARCHAR(64)`, `role`, `active`, `last_login_at`).

### Rev `2026-12-22.1` — Linux Deployment Package & Dependency Alignment
- Bumped `esbuild` from `^0.25.0` to `^0.28.0` in `package.json` to resolve the `npm` peer conflict (`ERESOLVE`) with `vite@8.4.5`.
- Updated `scripts/setup-rocky-alma9.sh` to install `nodejs` and `npm` explicitly (with fallback verification), configure MariaDB 10.5+ with the empty `scripts/schema.sql` schema, disable the conflicting `<VirtualHost _default_:443>` in `/etc/httpd/conf.d/ssl.conf`, configure `00-district-transit.conf` with `ServerAlias *` and `HTTP_HOST` redirect, restart `httpd`, set SELinux `httpd_can_network_connect`, and open only HTTP/HTTPS in `firewalld`.
- Built allowlisted pure-Node ZIP exporter (`server/projectZip.ts`) preserving `0755` permissions on `.sh` files and excluding secrets/runtime data.
- Added `HOST` environment variable support (default `0.0.0.0`) and `app.set('trust proxy', 'loopback')` in `server.ts`.

### Rev `2026-12-22.0` — Initial Core Application, Portals & Persistent MFA Auth
- Built school bus route, stop, schedule, fleet, driver, student, and printable run-sheet dispatch manager with CSV/JSON export and privacy sandbox mode.
- Removed unused example campus entry (active example campuses: Oakridge Elementary School, Riverview Middle & High School).
- Added unified `PortalLanding.tsx` entry view routing to **District & School Administration** and **Family & Parent Portal**.
- Implemented mandatory TOTP MFA + recovery codes for both administrators and parent/family accounts, persisted in `.data/auth-store.json` (`0700` dir / `0600` file, HTTP-blocked and gitignored), with optional existing Base32 setup key reuse during first-run setup and `.env.example` support (`ADMIN_EMAIL`, `ADMIN_PASSWORD`, `ADMIN_TOTP_SECRET`).
- Added `DEPLOY_LINUX.md`, `scripts/schema.sql` (11 empty InnoDB tables), and `scripts/setup-rocky-alma9.sh`.

---

## Key Dependency Versions (`package.json`)

### Dependencies
| Package | Version Range |
|---|---|
| `@google/genai` | `^2.4.0` |
| `@tailwindcss/vite` | `^4.3.3` |
| `@types/qrcode` | `^1.5.6` |
| `@vitejs/plugin-react` | `^6.1.1` |
| `dotenv` | `^17.2.3` |
| `express` | `^4.21.2` |
| `lucide-react` | `^0.546.0` |
| `motion` | `^12.23.24` |
| `qrcode` | `^1.5.4` |
| `react` | `^19.0.1` |
| `react-dom` | `^19.0.1` |
| `vite` | `^8.3.0` |

### Dev Dependencies
| Package | Version Range |
|---|---|
| `@types/express` | `^4.17.21` |
| `@types/node` | `^22.14.0` |
| `@types/react` | `^19.3.0` |
| `@types/react-dom` | `^19.3.0` |
| `autoprefixer` | `^10.4.21` |
| `esbuild` | `^0.28.0` |
| `tailwindcss` | `^4.3.3` |
| `tsx` | `^4.21.0` |
| `typescript` | `^7.0.2` |

---

## Database Schema Tables (`scripts/schema.sql` — 11 Empty MariaDB Tables)

1. `district_profile`
2. `campuses`
3. `vehicles`
4. `drivers`
5. `routes`
6. `route_stops`
7. `families`
8. `students`
9. `stop_students`
10. `family_requests`
11. `admin_accounts`

> **Storage note:** The setup script creates the empty MariaDB schema for future backend migration. The running application currently persists administrator/family auth, MFA, role assignments, student-to-family assignments, and family notices in `.data/auth-store.json`, and example route/fleet/driver/student records in browser `localStorage`.

---

## Packaged File Manifest (45 Files)

Checksums are the first 16 hex characters of each file's SHA-256 digest (excluding `BUILD_REVISIONS.md` itself).

| Path | Size (bytes) | SHA-256 (prefix) |
|---|---:|---|
| `.env.example` | 575 | `1cbdf3c732e083f6` |
| `.gitignore` | 81 | `9a7fcdcf91ca6828` |
| `BUILD_REVISIONS.md` | — | *(this file)* |
| `DEPLOY_LINUX.md` | 2,772 | `27c35a22245189b3` |
| `bun.lock` | 67,810 | `fa57361a4a03a484` |
| `index.html` | 1,320 | `d6272d23810d193b` |
| `metadata.json` | 371 | `5e21417fd642b24a` |
| `package.json` | 955 | `d555661519b07804` |
| `server.ts` | 74,143 | `8211227f8f49a581` |
| `tsconfig.json` | 561 | `cbc914147cc208c3` |
| `vite.config.ts` | 705 | `a7aa711292e5ad7e` |
| `scripts/schema.sql` | 9,735 | `b235dc7cb7ca32bb` |
| `scripts/setup-rocky-alma9.sh` | 19,321 | `1fcbd95729f46875` |
| `server/projectZip.ts` | 5,638 | `fb5ec50f9dd84212` |
| `src/App.tsx` | 17,453 | `531ac987fc613699` |
| `src/index.css` | 939 | `b3f5e8b7d928c765` |
| `src/main.tsx` | 159 | `30d02ee59cb65769` |
| `src/components/admin/AdminUsersPanel.tsx` | 27,139 | `3d295b1ab8672289` |
| `src/components/admin/FamilyAccessPanel.tsx` | 37,068 | `991c87b6ee446297` |
| `src/components/auth/AdminAuthGate.tsx` | 15,750 | `9bb12b4e2997d1ae` |
| `src/components/auth/MfaPanels.tsx` | 10,571 | `fdcd56dd05ed2220` |
| `src/components/auth/PortalLanding.tsx` | 7,140 | `45adc992d1234324` |
| `src/components/common/ConfirmDialog.tsx` | 4,261 | `700812bdcd3974c0` |
| `src/components/common/VehicleBadge.tsx` | 1,917 | `c2596ccb091081fb` |
| `src/components/drivers/DriversManager.tsx` | 8,667 | `0851bad3fc19cb30` |
| `src/components/fleet/FleetManager.tsx` | 12,430 | `40262848e998df7a` |
| `src/components/layout/Navbar.tsx` | 11,458 | `d9bb279a2c9b3d04` |
| `src/components/layout/SandboxNotice.tsx` | 6,360 | `7bf07e543a717f38` |
| `src/components/modals/DriverModal.tsx` | 10,408 | `332aa4a49e0b8b7c` |
| `src/components/modals/ManageStopStudentsModal.tsx` | 7,133 | `98098980e811f974` |
| `src/components/modals/RouteFormModal.tsx` | 11,347 | `e5d596f2e2997002` |
| `src/components/modals/StopFormModal.tsx` | 9,846 | `27d3a2fbf4c6cbc8` |
| `src/components/modals/StudentModal.tsx` | 15,155 | `3f9eadf47abfdf25` |
| `src/components/modals/VehicleModal.tsx` | 11,123 | `be7240f29265613f` |
| `src/components/parent/ParentPortal.tsx` | 57,609 | `0cb6e1934beec975` |
| `src/components/reports/ReportsHub.tsx` | 33,717 | `0f2103482d1b6e70` |
| `src/components/routes/RouteCard.tsx` | 5,923 | `6c0a4c5dbab3b574` |
| `src/components/routes/RouteDetailView.tsx` | 14,173 | `dfa8becb0f24d138` |
| `src/components/routes/RouteList.tsx` | 11,625 | `97bf870b7c9e05e1` |
| `src/components/routes/StopItem.tsx` | 6,843 | `aadb1c5df26b7239` |
| `src/components/students/StudentsManager.tsx` | 13,603 | `047182e9fd43179a` |
| `src/context/TransportationContext.tsx` | 14,788 | `1ac3856d7fc01a06` |
| `src/data/initialData.ts` | 31,895 | `ba75dd3c610279ea` |
| `src/types/transportation.ts` | 6,411 | `4bc829b2290a9ec9` |
| `src/utils/reportExport.ts` | 6,863 | `e60e9b92005c2528` |

---

## Explicitly Excluded from Exports
- `.data/` (contains saved administrator/family credentials, password hashes, and 2FA secrets)
- `.env` and any `.env.*` files other than `.env.example`
- `node_modules/`, `dist/`, `.git/`, and `.DS_Store`
- Symbolic links
