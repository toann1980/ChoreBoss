# ChoreBoss HTTPS — Protect household sessions and private access

- **Date and revision** — 2026-12-15, revision 1, proposed.
- **Code baseline** — `main` at `1a6ff0e`. Local web routes, templates, tests and database changes are present. Use isolated fixture data and record which build is active.
- **Parent** — [Skills shared HTTPS, revision 2](../../../Skills/docs/plans/2026-12-15-https-standardization.md#repository-plans), HTTPS-06. The parent owns gateway configuration, trust, network policy and rollout decisions.
- **Current checkpoint and evidence** — The initial NUC check found port `8055` published. [Session middleware](../../api/main.py) allows any Host and sets `https_only=False`. [Sign-in](../../api/routers/web.py) stores a token in the browser session.
- **Next authorized action** — Review this plan with the parent. When execution is requested, identify the running profile and perform CB-1 with disposable household accounts.
- **Blockers and decisions** — Confirm approved household devices, the canonical hostname and sign-in policy. Stable publication needs HTTPS-05 and a ChoreBoss window.

## Goal and scope

Protect the login, browser session and role-restricted actions. Preserve separate Dev and home-use state. Check the server-rendered web application and identify any deployed client using the [alternate frontend](../../frontend/src/api.ts), whose default API URL refers to the browser device.

## Protect household sessions and private access

| Checkpoint | Dependencies | Expected behavior and entry points | Acceptance checks and expected results | Next action |
| --- | --- | --- | --- | --- |
| CB-1 | HTTPS-02, isolated profile | Trace the [launcher](../../run.py), [Compose](../../docker-compose.yml) and [Production Compose](../../docker-compose.prod.yml) to the actual app. Select private publishing, explicit allowed hosts, trusted proxy handling and secure session cookies for network profiles. | Health checks still reach `/api/health` privately. Confirm the intended build through `/api/version`, the external origin on redirects and same-origin `/api` for any active alternate client. Reject unrelated hosts and direct LAN use of `8055`. | Record the private upstream and intended roles. |
| CB-2 | CB-1 | Sign in through `/login` with fixture users. Inspect cookie attributes without collecting the token. Read protected data, try an authorized change in test data and attempt an administrator action as a household member. | Require Secure, HttpOnly and appropriate SameSite and host scope. A denied action leaves data intact. Log out, refresh and revisit the protected URL with the same browser. Access requires sign-in again. Verify invalid login and origin rejection. | Repeat on an intended second device. |
| CB-3 | CB-2, HTTPS-05, operator approval | Switch the approved name to the verified profile and repeat login, a read and logout. | Verify both hostname and direct-port restrictions after an app restart. Check existing users can sign in again when cookies from the previous address are unavailable. | Update client links and retire prior LAN access. |

## Verification and recovery

Extend the [browser session coverage](../../tests/web/test_back_navigation.py) through the HTTPS route. Verify the actual PIN control, protected page and logout redirect. Restore the previous application configuration behind the restricted fallback on failure. Require fresh sessions if their scope changed. Keep the household database outside transport rollback.

Apply the [shared route checks](../../../Skills/docs/plans/2026-12-15-https-standardization.md#checks-for-each-new-route-and-cutover) to each approved network path. Attach the runtime, source revision, observed results and recovery evidence to the parent checkpoint. All runtime checks are pending.

## Revision history

**Revision 1, 2026-12-15.** Initial repository plan for HTTPS-06 under the shared HTTPS amendment.
