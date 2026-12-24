# 08 — Domain workflows

This chapter follows a modernization journey through the UI. Each step names the MFE, the shell route, and the backend area.

## 0. Access and context

**MFE:** Root  
**Routes:** `/login`, `/keycloak-callback`, password flows

1. User authenticates.
2. JWT permissions decide sidebar tabs.
3. User selects tenant and portfolio in the header.
4. Dashboard (`/` or `/dashboard`) shows portfolio-level modernization metrics. Dashboard UI lives in the **shell** (`src/component/mfe/dashboard`), not in the Common MFE, even though Common is named “Dashboard”.

Common MFE is the shared widget library (tables, breadcrumbs, buttons, charts). The product dashboard is a shell feature.

## 1. Inventory applications and databases

**MFE:** Applications  
**Route:** `/application/*`  
**APIs:** `application-services`, `database-services`, scan-admin

Main screens:

- Inventory list and application create/edit wizard (questionnaire, users, SDLC mapping, DB mapping).
- Application details, components, repositories.
- Database add / bulk add / detail / file upload.
- Mainframe-specific component and repo connection flows.

The add-application wizard is a multi-step Formik flow. Shared questionnaire state can live in `application-slices` on the shell store so other remotes can read it.

## 2. Scan

**MFE:** Applications  
**Routes:** scanning overview, scan details, scan report  
**APIs:** scan-admin v1/v2

Users launch online scans or upload offline scan packages, watch progress, inspect logs, and download results. Scan completion is what makes an application ready for assessment.

## 3. Assess

**MFE:** Assessment (`assessment/App`)  
**Route:** `/assessment/*`  
**APIs:** `assessment-services`, `database-services`, PPT exposes

Capabilities include:

- Assessment list, launch, progress.
- Application-level and component-level reports.
- Code health, open-source safety, cloud adaptability, sustainability, security health, version upgrade.
- Insight explorer (tree of findings).
- Database-layer assessment (Oracle, Mongo, mapped DB analysis, dependency views).
- Mainframe assessment dashboards.
- PPT / CSV downloads (generators live in the shell and are federated in).
- Handoff into Studio DB modernization: the full DB assessment writes `studioDbNavigationRow` to sessionStorage and navigates to `/studio/modernize-db/overview`.

Reports are data-heavy: many RTK mutations, tables from Common, charts local to Assessment.

## 4. Recommend and approve

**MFE:** Assessment (`assessment/RecommendationApp`)  
**Route:** `/recommendations/*`  
**APIs:** `recommendation-services`, `tco-services`

Flow:

1. View recommended pathways and rationale.
2. Configure a pathway.
3. Optional TCO questionnaire.
4. Submit for approval.
5. Approvers use view-approvals; requesters use view-my-requests.
6. After approval, notify Studio so transformation can start.

Recommendations were split into a second expose so the shell can route `/recommendations` independently of `/assessment` while keeping one deployable Assessment image.

## 5. Transform in Studio

**MFE:** Studio  
**Route:** `/studio/*`  
**APIs:** `studio-services`, `studio-actions`, some assessment/database hooks

Studio home lists applications / databases. Detail flows:

| Route | Flow |
| --- | --- |
| `/studio/m-upgrade` | Version upgrade transformation |
| `/studio/m-containerize` | Containerization |
| `/studio/m-basic` | Basic / blocker-oriented flow |
| `/studio/modernize-db` | Database modernization |
| `/studio/add-build`, `/studio/view/:buildId` | Build agent |

A transform stage typically includes:

- Component and target selection
- Rule customization
- Execute transformation
- Console logs / job polling
- Generated test cases / testing studio
- Pre/post reports and artifact download
- Chat panel for the transformation agent

Studio hides the shell sidebar on `/studio/add-build` and `/studio/view` so the build UI can use the full width.

Long-running jobs are polled; nginx timeouts are raised for this reason.

## 6. Administer the platform

**MFE:** Administration  
**Route:** `/administration/*`  
**APIs:** `administration-services`, `common-services`

Areas include:

- Users, roles, groups, permission matrix
- Tenants, realms, MSP, organization chart
- Portfolios and questionnaires
- Repository management
- Rules library, rules profiles, custom rules
- SDLC workflow templates
- LLM configuration and platform / modernization configuration
- Mainframe complexity configuration
- Centralized logs

Admin is permission-sensitive. Some menus appear only for platform roles.

## 7. Agentic shortcuts

**MFE:** Root  
**Routes:** `/agentic`, `/agentic/create-inventory`, `/assessment-agent`, `/tco-agent`

These screens sit outside the classic sidebar layout (`isLayout={false}`). They stream chat over SSE, keep conversation state across token refresh remounts, and call the same domain APIs the classic UI uses (create inventory, scan, assess, recommend, TCO).

## Cross-journey data

```text
Portfolio
  └── Application
        ├── Components / repos  → Scan results
        │                         → Assessment reports
        │                         → Recommendations / approvals
        │                         → Studio jobs / artifacts
        └── Mapped databases    → DB assessment
                                  → DB modernization in Studio
```

Tenant + portfolio IDs from the shell store scope almost every list API. If a remote screen is empty after login, check those selections before debugging the remote.

## Related documents

- Runtime wiring: [03-runtime-communication.md](03-runtime-communication.md)
- File map: [11-file-map-and-glossary.md](11-file-map-and-glossary.md)
