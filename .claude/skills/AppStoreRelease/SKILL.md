---
name: AppStoreRelease
description: Audit App Store submission readiness, metadata, ASO, privacy, paywalls, and review risk for this iOS app. USE WHEN App Store submission, TestFlight release, metadata, screenshots, ASO, privacy labels, review rejection, or release checklist. NOT FOR pricing strategy (use AppStoreMonetization) or simulator debugging alone (use IOSSimulatorQA).
---

# AppStoreRelease

A submission-readiness skill tailored to Harbor.

## Voice Notification

**When executing a workflow, do BOTH:**

1. **Send voice notification**:
   ```bash
   curl -s -X POST http://localhost:31337/notify \
     -H "Content-Type: application/json" \
     -d '{"message": "Running WORKFLOWNAME in AppStoreRelease"}' \
     > /dev/null 2>&1 &
   ```
2. **Output text notification**:
   ```
   Running **WorkflowName** in **AppStoreRelease**...
   ```

The notification endpoint is optional outside LifeOS; a failed connection must not block the work.


## Workflow Routing

| Workflow | Trigger | File |
|----------|---------|------|
| **Audit** | "App Store ready", "submission audit", "metadata", "screenshots", "privacy labels", "review rejection" | `Workflows/Audit.md` |

## Repo Ground Truth

- Listing and app must state unofficial, not affiliated with OpenRouter, Inc.
- Do not use OpenRouter's logo or brand wordmark.
- BYOK flow must explain that the user's key is stored in Keychain and sent only to OpenRouter.
- No backend means account deletion is local: clear key and local chats with explicit user action.
- If chat content goes to third-party models, privacy disclosures and age/content handling must be accurate.
- OpenRouter terms: no competing service, no resale, no misleading official branding.

## Gotchas

- Placeholder text, empty URLs, missing demo access, or nonfunctional IAP are explicit rejection causes under App Review Guideline 2.1.
- Metadata must match the binary. Listing a feature or price the shipped build does not have is a 2.3 problem.
- Privacy policy must be in App Store Connect metadata and easily accessible in the app. Guideline 5.1.1.
- Subscription paywalls must disclose what the user gets for the price before purchase. Guideline 3.1.2(c).
- Health data cannot be used for advertising or disclosed to third parties for advertising. Guideline 5.1.3.
- Screenshots should show the app in use, not only splash art or a login screen. Guideline 2.3.3.
- Do not use the `asc` CLI or App Store Connect credentials in a way that exposes secrets in logs. Never paste keys or tokens.

## Examples

**Example 1: pre-submit audit**
```
User: "Audit this build before App Store submission"
-> Checks build, metadata, privacy, paywall, permissions
-> Produces PASS/WARN/FAIL with file or URL evidence
-> Lists only true blockers first
```

**Example 2: ASO rewrite**
```
User: "Rewrite the App Store listing"
-> Uses repo facts and character limits
-> Keeps official/unofficial claims accurate
-> Anchors paid features and pricing only if live
```

## Sources

- [Apple App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- [rorkai/app-store-connect-cli-skills](https://github.com/rorkai/app-store-connect-cli-skills)
- [3paws-ai/mobile-ai-skills: appstore-review](https://github.com/3paws-ai/mobile-ai-skills)
- [TimBroddin/skills: app-store-aso](https://github.com/TimBroddin/skills)
