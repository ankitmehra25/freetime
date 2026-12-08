Master Implementation Prompt: Microsoft 365 Integration for CRM

1. Objective

Implement a production-ready Microsoft 365 integration in our existing CRM application.

The integration must allow CRM users to connect their individual Microsoft 365 accounts and use Microsoft Graph APIs to:

1. Read emails from their Outlook mailbox.
2. Send emails on behalf of the connected user.
3. Read Outlook calendar events and invitations.
4. Create calendar events and send invitations.
5. Update existing calendar events and invitations.
6. Cancel calendar events and invitations.
7. Create Teams online meetings through calendar events.
8. Retrieve Microsoft Teams meeting transcripts.
9. Retain the Microsoft authorization independently of the CRM login session, allowing users to continue using the integration without repeatedly authorizing Microsoft.

The implementation must support multiple external customer organizations, each having its own Microsoft Entra ID tenant.

Important architectural principle: PingFederate remains our CRM authentication provider. Microsoft Entra ID is a separate identity and authorization provider used exclusively for Microsoft 365 integration. Do not replace or interfere with the existing CRM authentication mechanism.

Build the implementation in the phases described below. Complete each phase with appropriate tests, documentation, and validation before moving to the next phase.

⸻

2. First Step: Understand the Existing Application

Before making changes, inspect the existing codebase thoroughly.

Understand:

* Existing Next.js application structure and routing.
* Existing NestJS backend structure, if already present.
* Current authentication and authorization implementation through PingFederate.
* Existing user and organization/tenant data models.
* Database technology, ORM, and migration conventions.
* Existing API conventions, exception handling, logging, and validation patterns.
* Current Azure deployment configuration and AKS environment.
* Existing secrets management and configuration mechanisms.
* Existing frontend component library and UI conventions.

Do not assume that the architecture described in this prompt exactly matches the existing implementation.

Adapt the solution to the existing codebase while preserving established conventions.

Before implementation, provide a concise assessment of:

1. Existing architecture.
2. Components that can be reused.
3. Database changes required.
4. New modules and services required.
5. Configuration and infrastructure dependencies.
6. Any architectural conflicts or missing information.

Do not unnecessarily rewrite existing authentication, database, or application infrastructure.

Do not introduce a second backend architecture if the existing application already has an established backend.

⸻

3. Target Architecture

The integration should follow this logical architecture:

                 CRM FRONTEND
                   Next.js
                      |
                      |
             Existing CRM Login
                 PingFederate
                      |
                      |
               Authenticated CRM
                    User
                      |
                      |
              CRM Backend APIs
                   NestJS
                      |
           Microsoft Integration Layer
                      |
        +-------------+--------------+
        |             |              |
   OAuth Service  Token Service  Graph Client
        |             |              |
        |             |              |
        +-------------+--------------+
                      |
              Microsoft Graph API
                      |
        +-------------+--------------+
        |             |              |
      Outlook       Calendar       Teams
       Mail          Events       Transcripts

Supporting infrastructure:

* Microsoft Entra ID: Microsoft OAuth authorization.
* MSAL Node.js: OAuth and token acquisition.
* Persistent encrypted MSAL token cache: Long-term authorization persistence.
* Azure Key Vault: Application credentials and encryption keys.
* Azure Workload Identity: Secure access to Key Vault from AKS.
* Existing CRM database: Integration metadata, mappings, connection status, and audit information.

The backend must own the Microsoft OAuth flow and all Graph API communication.

The frontend must never directly manage Microsoft refresh tokens or call Microsoft Graph using stored credentials.

⸻

PHASE 1: Microsoft Entra ID Application and Multi-Tenant OAuth Integration

4. Multi-Tenant Application Support

Implement the integration using a single Microsoft Entra application registration configured for multiple organizational tenants.

The CRM will be used by multiple external customer organizations. Each organization may have a different Microsoft 365 tenant.

Requirements:

* Support organizational Microsoft accounts from external Entra tenants.
* Use the Microsoft organizations authority rather than hardcoding our own tenant ID.
* Do not assume that the CRM’s Entra tenant is the customer’s tenant.
* Maintain the Microsoft Tenant ID associated with each customer organization.
* Ensure that different customer organizations cannot access one another’s Microsoft integration data.

Use the following authorization endpoint pattern:

https://login.microsoftonline.com/organizations/oauth2/v2.0/authorize

Use the appropriate tenant-specific authority when acquiring tokens for an already connected account.

The application registration must be configurable through environment variables rather than hardcoded values.

5. OAuth Authorization Flow

Implement OAuth 2.0 Authorization Code Flow with PKCE.

The backend should use MSAL Node.js as the Microsoft authentication library.

The flow should work as follows:

1. A CRM user logs into the CRM through the existing PingFederate mechanism.
2. The user navigates to Microsoft 365 integration settings.
3. The user clicks Connect Microsoft 365.
4. The frontend calls our backend integration endpoint.
5. The backend initiates the Microsoft OAuth authorization flow.
6. The user is redirected to Microsoft Entra ID.
7. The user signs into their Microsoft 365 account.
8. Microsoft requests consent for the required permissions.
9. Microsoft redirects the authorization response to our backend callback endpoint.
10. The backend exchanges the authorization code for tokens using MSAL.
11. The backend obtains Microsoft account and tenant information.
12. The backend persists the MSAL token cache securely.
13. The backend creates or updates the Microsoft integration connection record.
14. The user is redirected back to the CRM.
15. The frontend displays the connected Microsoft account and connection status.

Implement state validation, PKCE, secure callback handling, and protection against CSRF and authorization-code replay.

Do not expose access tokens or refresh tokens to the frontend.

6. Required Delegated Permissions

Initially request these delegated Microsoft Graph permissions:

Permission	Purpose
User.Read	Read the connected Microsoft user’s basic profile
Mail.Read	Read Outlook emails
Mail.Send	Send emails on behalf of the connected user
Calendars.Read	Read calendar events
Calendars.ReadWrite	Create, update, and delete calendar events
offline_access	Obtain and maintain refresh-token-based authorization
OnlineMeetingTranscript.Read.All	Read Teams meeting transcripts

Request only the permissions required for the functionality being implemented.

Important:

* OnlineMeetingTranscript.Read.All requires administrator consent.
* Customer tenant administrators may also need to approve other permissions depending on their tenant policies.
* The transcript permission must be documented as a tenant administrator consent requirement.
* Consent should be granted at the customer tenant level, not separately by every CRM user.
* Individual agents must still connect their own Microsoft accounts.
* Do not assume that OAuth consent alone guarantees transcript availability. Teams tenant policies and meeting configuration must also permit transcript access.

Implement clear handling for:

* User consent denied.
* Administrator consent required.
* Tenant restrictions.
* Invalid or unsupported Microsoft accounts.
* Existing connection.
* Microsoft account already connected to another CRM user, where applicable.

Provide clear and actionable error messages.

⸻

PHASE 2: Persistent MSAL Token Cache and Authorization Lifecycle

7. Core Requirement: Persistent Microsoft Authorization

This is one of the most important requirements.

Once a user connects their Microsoft 365 account, the authorization must remain available independently of the CRM login session.

The desired experience should be similar to authorizing an external account in VS Code or another desktop application.

For example:

* A user connects Microsoft 365 today.
* The user logs out of the CRM.
* The user returns tomorrow and logs in again through PingFederate.
* The Microsoft integration should still be connected.
* The user should be able to read emails, send emails, and manage calendar events without repeating Microsoft OAuth authorization.

CRM logout must not disconnect Microsoft 365.

The Microsoft authorization should only require user interaction again when necessary, such as:

* Refresh token or authorization grant becomes invalid.
* User revokes application consent.
* Administrator revokes access.
* Conditional Access or sign-in policies require reauthentication.
* Microsoft returns an interaction-required or claims challenge.
* The user explicitly disconnects Microsoft 365.

Do not implement OAuth authorization on every CRM login or every Graph API request.

8. MSAL Token Cache Implementation

Use MSAL Node.js token acquisition and caching capabilities.

Implement:

* Persistent MSAL cache storage.
* Secure cache serialization and deserialization.
* Silent token acquisition.
* Automatic access-token renewal using refresh tokens.
* Refresh-token rotation handled by MSAL.
* Safe cache updates after token acquisition.
* Multi-instance compatibility across AKS pods.
* Recovery from expired or invalid authorization.

The application should use MSAL’s acquireTokenSilent functionality whenever it needs a token for a connected user.

The expected flow:

CRM User
   |
   | Authenticated through PingFederate
   |
CRM Backend
   |
   | Identify CRM User + Organization
   |
Microsoft Token Service
   |
   | Retrieve persistent MSAL cache
   |
   | Load appropriate Microsoft account
   |
   | acquireTokenSilent()
   |
   +---- Valid access token in cache
   |             |
   |             +---- Return access token
   |
   +---- Access token expired
   |             |
   |             +---- MSAL attempts renewal
   |                         |
   |                         +---- Return new token
   |
   +---- Interaction required
                 |
                 +---- Mark connection as Reauthorization Required

Do not manually implement refresh-token rotation.

Do not assume that refresh tokens are permanent. Microsoft refresh-token validity depends on inactivity, policy, and revocation conditions.

MSAL should manage renewal automatically whenever possible.

9. Persistent Storage and Security

The MSAL cache must survive:

* Application restarts.
* Backend deployments.
* AKS pod restarts.
* Horizontal scaling.
* Requests being routed to different backend instances.

Do not store the MSAL cache only in:

* Application memory.
* Browser local storage.
* Session storage.
* Frontend cookies.
* A PingFederate JWT.
* An unencrypted database column.

Implement a persistent encrypted cache.

Use the existing CRM database or a suitable durable distributed storage mechanism, depending on the existing architecture.

The design must support concurrent cache updates across multiple backend instances. Prevent stale cache writes from overwriting newer token-cache state.

Use Azure Key Vault for encryption key management and application secrets.

Use AKS Workload Identity for accessing Key Vault.

Keep the encryption and cache-storage implementation abstracted behind a storage service so the underlying persistence technology can be changed without modifying OAuth or Graph API services.

10. Database Model

Design the data model to distinguish between organization-level Microsoft integration and individual user-level authorization.

At minimum, support these logical entities:

OrganizationMicrosoftIntegration

* Id
* OrganizationId
* MicrosoftTenantId
* Provider
* IntegrationStatus
* AdminConsentStatus
* GrantedPermissions
* ConnectedAt
* UpdatedAt

UserMicrosoftConnection

* Id
* OrganizationId
* CrmUserId
* MicrosoftTenantId
* MicrosoftUserId
* MicrosoftEmail
* MsalAccountId
* ConnectionStatus
* EncryptedTokenCacheReference or equivalent secure cache storage reference
* GrantedScopes
* ConnectedAt
* LastTokenAcquiredAt
* LastSuccessfulSyncAt
* LastError
* CreatedAt
* UpdatedAt

Adapt these models to the existing database and ORM conventions.

Avoid duplicating information unnecessarily.

Use suitable unique constraints and indexes.

The Microsoft user connection must be scoped to the CRM organization and CRM user.

Ensure that the same Microsoft account cannot accidentally be associated with an unrelated CRM user or organization without an explicit, validated business rule.

11. Connection Lifecycle

Support the following states:

* Not Connected
* Connected
* Reauthorization Required
* Admin Consent Required
* Error
* Disconnected

Implement backend functionality for:

* Checking Microsoft connection status.
* Acquiring a token silently.
* Updating the token cache.
* Handling invalid grants and interaction-required errors.
* Updating connection status.
* Explicitly disconnecting Microsoft 365.

Provide a separate Disconnect Microsoft 365 operation.

Disconnecting Microsoft 365 should remove the local authorization cache and connection mapping and implement the appropriate Microsoft revocation/disconnection behavior where supported.

Do not confuse local disconnection with CRM logout.

Maintain an audit trail for connection and disconnection events.

⸻

PHASE 3: Outlook Email Integration

12. Read Emails

Implement email retrieval using Microsoft Graph.

Use the Graph API:

GET /v1.0/me/messages

Support:

* Reading messages from the connected user’s mailbox.
* Pagination using Graph continuation links.
* Filtering by date, sender, subject, and other useful fields where supported.
* Retrieving individual email details.
* Reading email body content.
* Reading sender and recipient information.
* Reading received and sent timestamps.
* Reading conversation/thread identifiers.
* Handling HTML and text email bodies appropriately.

Use appropriate Graph query parameters such as $select, $filter, $orderby, and $top where supported.

Do not retrieve unnecessary message fields.

Implement pagination correctly. Do not assume that one API response contains all messages.

Use the authenticated user’s /me endpoint rather than allowing callers to supply arbitrary Microsoft user IDs.

13. Send Emails

Implement email sending using:

POST /v1.0/me/sendMail

Support:

* To recipients.
* CC recipients.
* BCC recipients.
* Subject.
* HTML email body.
* Text email body where applicable.
* Attachments if supported by the existing CRM requirements and implementation scope.
* Save to Sent Items.

Use the authenticated connected user’s Microsoft identity.

The sender must be the connected Microsoft account, not an arbitrary email address supplied by the frontend.

Validate recipient addresses and message payloads.

Implement suitable error handling for:

* Invalid recipients.
* Insufficient permissions.
* Mailbox restrictions.
* Graph throttling.
* Temporary Microsoft service errors.
* Expired or revoked authorization.

Sending an email must never require a fresh OAuth authorization when the persistent connection remains valid.

⸻

PHASE 4: Outlook Calendar Integration

14. Read Calendar Events

Use Microsoft Graph:

GET /v1.0/me/calendarView

Support:

* Reading calendar events within a specified date range.
* Reading event subject and description.
* Start and end date/time.
* Time zones.
* Organizer details.
* Attendee details.
* Location.
* Online meeting information.
* Teams meeting join URL, when available.
* Event ID.
* Recurrence information where supported.

Support pagination and appropriate filtering.

Use a clearly defined time-zone strategy. Avoid silently interpreting UTC timestamps as local time.

15. Create Calendar Events and Invitations

Use:

POST /v1.0/me/events

Support:

* Event subject.
* Event body.
* Start and end time.
* Time zone.
* Location.
* Attendees.
* Required and optional attendees where supported.
* Reminder configuration.
* Online meeting creation.

For Teams meetings, support:

* isOnlineMeeting: true
* onlineMeetingProvider: teamsForBusiness

Validate the user’s mailbox and licensing/configuration requirements before assuming Teams meeting creation is available.

Creating an event with attendees should send the appropriate calendar invitations through Microsoft.

Store the returned Graph event ID in the CRM.

16. Update Existing Events

Use:

PATCH /v1.0/me/events/{event-id}

Support modification of:

* Subject.
* Description.
* Start/end time.
* Location.
* Attendees.
* Other supported event properties.

Ensure that event IDs are mapped to the correct Microsoft connection and CRM organization.

Do not allow users to modify events belonging to another connected account unless explicitly authorized by the application.

17. Cancel or Delete Calendar Events

Use:

DELETE /v1.0/me/events/{event-id}

Implement the appropriate cancellation behavior for organizer-owned meetings.

Validate ownership and authorization before deleting.

Handle events that have already been deleted or cancelled.

Maintain an audit record of calendar modifications and cancellations.

18. Calendar Data Mapping

Maintain a CRM mapping between:

* CRM organization.
* CRM user.
* Microsoft Tenant ID.
* Microsoft User ID.
* Microsoft Calendar Event ID.
* CRM activity or meeting ID.
* Teams Meeting ID, where applicable.
* Teams Join URL, where applicable.

Do not assume the following identifiers are interchangeable:

* Outlook Event ID.
* Teams Online Meeting ID.
* Microsoft User ID.
* Teams Join URL.

Store and map them separately.

⸻

PHASE 5: Microsoft Teams Meeting Transcript Integration

19. Transcript Retrieval

Implement Teams meeting transcript retrieval through Microsoft Graph.

Initially prioritize scheduled Teams meetings, especially meetings created through the CRM.

Use:

List transcripts:

GET /v1.0/me/onlineMeetings/{onlineMeeting-id}/transcripts

Retrieve transcript content:

GET /v1.0/me/onlineMeetings/{onlineMeeting-id}/transcripts/{transcript-id}/content

Support:

* Listing available transcripts.
* Retrieving transcript content.
* Handling WebVTT transcript format.
* Preserving timestamps.
* Preserving speaker information where available.
* Storing transcript metadata.
* Storing transcript content securely.
* Handling meetings without transcripts.
* Handling processing delays before transcripts become available.

Do not assume that a transcript is immediately available when a meeting ends.

Implement suitable retry and status-handling logic.

20. Teams Meeting Permission Requirements

The required delegated permission is:

OnlineMeetingTranscript.Read.All

This permission requires administrator consent.

Document this clearly in the implementation and integration setup guide.

The application must distinguish between:

* Microsoft account connected successfully.
* Standard mail/calendar permissions granted.
* Teams transcript administrator consent granted.
* Transcript retrieval available.
* Transcript retrieval unavailable due to tenant policy or meeting configuration.

Do not represent a successful Microsoft OAuth connection as proof that transcript access is available.

Also document that customer Teams administrators may need to configure tenant-level Teams policies to enable the relevant transcript access.

Initially implement scheduled online meeting transcript retrieval.

Do not silently assume that ad-hoc Teams calls, channel meetings, and scheduled online meetings all have identical API support or permission requirements.

Treat ad-hoc call transcript support as a separate capability requiring validation before implementation.

21. Transcript-to-Meeting Association

Associate each transcript with the corresponding CRM meeting/activity.

Maintain mappings for:

* CRM Organization ID.
* CRM User ID.
* Microsoft Tenant ID.
* Microsoft Organizer/User ID.
* Outlook Event ID.
* Teams Online Meeting ID.
* Teams Join URL.
* Transcript ID.
* Transcript status.
* Transcript content.
* Transcript retrieval timestamp.

The meeting ID must be obtained and mapped reliably. Do not attempt to derive a Teams meeting ID from an Outlook event ID or join URL.

22. Transcript Notifications

Design the implementation so that it can support Microsoft Graph change notifications for transcript availability.

For CRM-created scheduled meetings, investigate and implement per-meeting transcript subscriptions where supported.

Subscription pattern:

communications/onlineMeetings/{onlineMeetingId}/transcripts

Important implementation considerations:

* Subscriptions must be established before transcription begins.
* Handle webhook validation requests.
* Validate notification authenticity according to Microsoft Graph requirements.
* Handle subscription expiration and renewal.
* Handle duplicate notifications idempotently.
* Do not assume delegated permissions provide tenant-wide transcript notification access.
* Do not introduce tenant-wide application permissions unless there is a separately approved requirement and security review.

If notifications are not feasible in the initial implementation, provide a clean polling-based mechanism as a fallback.

Do not introduce Event Hubs or a large asynchronous processing infrastructure unnecessarily in the initial phase.

Keep the implementation extensible so asynchronous processing can be introduced later.

⸻

PHASE 6: Frontend Integration and User Experience

23. Microsoft 365 Integration Settings

Add a Microsoft 365 integration section in the existing CRM settings area.

The interface should show:

Not Connected

* Microsoft 365 integration status.
* Connect Microsoft 365 button.
* Brief explanation of the permissions being requested.

Connected

Display:

* Connected Microsoft email address.
* Microsoft Tenant ID where appropriate for administrators.
* Connection status.
* Connected date.
* Granted permissions or feature availability.
* Last successful token acquisition or connection health indicator.

Provide:

* Disconnect Microsoft 365 button.
* Reauthorization action when required.
* Clear indication when administrator consent is missing.

Do not expose sensitive token information in the UI.

24. User Experience Requirements

The user should not have to authorize Microsoft repeatedly.

For a valid connection:

* CRM login should restore the integration status.
* Opening the email or calendar feature should use the existing Microsoft authorization.
* Backend Graph API calls should acquire tokens silently.
* Only when Microsoft requires interaction should the user see a reauthorization prompt.

Keep Microsoft integration status independent of PingFederate authentication status.

Ensure all UI components follow existing CRM design patterns and component conventions.

⸻

PHASE 7: Backend API Design

25. API Endpoints

Adapt endpoint naming to existing conventions, but provide equivalent functionality.

Connection and OAuth

* GET /integrations/microsoft/connect
* GET /integrations/microsoft/callback
* GET /integrations/microsoft/status
* DELETE /integrations/microsoft/disconnect

Emails

* GET /integrations/microsoft/emails
* GET /integrations/microsoft/emails/:id
* POST /integrations/microsoft/emails/send

Calendar

* GET /integrations/microsoft/calendar
* GET /integrations/microsoft/calendar/events/:id
* POST /integrations/microsoft/calendar/events
* PATCH /integrations/microsoft/calendar/events/:id
* DELETE /integrations/microsoft/calendar/events/:id

Teams Transcripts

* GET /integrations/microsoft/meetings/:meetingId/transcripts
* GET /integrations/microsoft/transcripts/:transcriptId
* POST /integrations/microsoft/meetings/:meetingId/transcripts/sync

Webhooks

* Implement the necessary Microsoft Graph notification endpoint for transcript notifications.

Protect all business APIs using the existing CRM authentication and authorization mechanisms.

Do not trust OrganizationId or CrmUserId supplied directly by the frontend. Derive authenticated identity and tenant context from the validated CRM session and authorization layer.

⸻

PHASE 8: Backend Module Structure

26. Service Organization

If the existing backend is NestJS, follow its established module conventions.

A suggested logical organization is:

src/
  integrations/
    microsoft/
      microsoft.module.ts
      controllers/
        microsoft-oauth.controller.ts
        microsoft-mail.controller.ts
        microsoft-calendar.controller.ts
        microsoft-transcript.controller.ts
        microsoft-webhook.controller.ts
      services/
        microsoft-oauth.service.ts
        microsoft-token.service.ts
        microsoft-token-cache.service.ts
        microsoft-graph.service.ts
        microsoft-mail.service.ts
        microsoft-calendar.service.ts
        microsoft-teams-transcript.service.ts
        microsoft-subscription.service.ts
      repositories/
        microsoft-connection.repository.ts
        microsoft-token-cache.repository.ts
      dto/
        connect-microsoft.dto.ts
        send-mail.dto.ts
        create-calendar-event.dto.ts
        update-calendar-event.dto.ts
      entities/
        organization-microsoft-integration.entity.ts
        user-microsoft-connection.entity.ts
        microsoft-meeting-mapping.entity.ts
        microsoft-transcript.entity.ts
      interfaces/
        microsoft-token-cache.interface.ts
        microsoft-graph.interface.ts
      config/
        microsoft.config.ts

This is a suggested structure, not a requirement to duplicate existing abstractions.

Maintain separation of responsibilities:

* OAuth Service: Authorization and callback handling.
* Token Service: Token acquisition and account selection.
* Token Cache Service: Secure persistent MSAL cache.
* Graph Service: Shared Graph API communication.
* Mail Service: Email-specific functionality.
* Calendar Service: Calendar-specific functionality.
* Transcript Service: Teams transcript retrieval.
* Subscription Service: Graph notification subscriptions.
* Webhook Service/Controller: Notification handling.

All Graph API services must use the common Token Service.

Do not duplicate OAuth or token-refresh logic across individual services.

⸻

PHASE 9: Security, Reliability and Production Readiness

27. Security Requirements

Implement:

* Strict organization-level tenant isolation.
* Strict user-level connection isolation.
* Secure OAuth state validation.
* PKCE.
* Secure server-side token handling.
* Encrypted token cache storage.
* Key Vault-backed encryption key management.
* No tokens in frontend responses.
* No tokens in application logs.
* No secrets committed to source control.
* Input validation for all APIs.
* Authorization checks before accessing emails, events, and transcripts.
* Audit logging for connection, disconnection, email sending, and calendar modifications.
* Secure webhook validation.
* Protection against duplicate processing.

Never use a user’s Microsoft connection to perform actions for a different CRM user without an explicit, authorized business requirement.

28. Reliability Requirements

Implement suitable:

* Graph API timeout handling.
* Retry policies for transient failures.
* Exponential backoff.
* Microsoft Graph throttling handling (429 and Retry-After).
* Idempotency for webhook-driven processing.
* Structured error logging.
* Connection health tracking.
* Safe token-cache persistence.
* Concurrent cache-update protection.

Do not blindly retry non-idempotent operations such as sending emails or creating calendar events. Use appropriate idempotency or duplicate-prevention mechanisms.

29. Observability

Add useful structured logs and metrics for:

* OAuth connection success/failure.
* Token acquisition success/failure.
* Silent token refresh.
* Reauthorization required.
* Graph API operation latency.
* Graph API failures.
* Graph throttling.
* Email sending.
* Calendar event creation/update/cancellation.
* Transcript retrieval.
* Webhook processing.

Never log access tokens, refresh tokens, authorization codes, or serialized token caches.

⸻

PHASE 10: Testing and Validation

30. Unit Tests

Add tests covering:

* OAuth authorization URL generation.
* OAuth callback and state validation.
* MSAL token cache serialization/deserialization.
* Persistent cache retrieval.
* Silent token acquisition.
* Token renewal scenarios.
* Invalid/expired authorization.
* Connection status changes.
* Tenant isolation.
* Mail retrieval and sending.
* Calendar retrieval and event creation.
* Calendar modification and cancellation.
* Transcript listing and retrieval.
* Webhook validation and duplicate notifications.
* Error handling and retry behavior.

Mock Microsoft Graph responses for unit tests.

31. Integration Tests

Validate the full OAuth and Graph integration using test Microsoft 365 accounts.

The most important acceptance test is:

1. Connect a Microsoft 365 account.
2. Verify that its connection and MSAL cache are persisted.
3. Log out of the CRM.
4. Log back into the CRM through PingFederate.
5. Verify that Microsoft still shows as connected.
6. Read emails without initiating OAuth again.
7. Send an email without initiating OAuth again.
8. Read calendar events.
9. Create a calendar invitation.
10. Update the invitation.
11. Cancel the invitation.
12. Restart the backend or recycle the AKS pod.
13. Repeat the operations without requiring the user to authorize Microsoft again.

Also test two separate Microsoft Entra customer tenants.

Validate that:

* Each tenant maintains its own connection context.
* User A cannot access User B’s connection.
* Organization A cannot access Organization B’s connection.
* A cache retrieved for one user cannot be used for another user.

For Teams:

1. Obtain administrator consent for transcript permissions.
2. Connect a test user’s Microsoft account.
3. Create a scheduled Teams meeting.
4. Enable transcription for the meeting.
5. Retrieve the meeting transcript after it becomes available.
6. Verify that transcript content and metadata are correctly associated with the CRM meeting.

Document any tenant-level setup needed to complete this test.

⸻

PHASE 11: Configuration and Deployment

32. Environment Configuration

Introduce configuration for the following values:

* Microsoft Entra Client ID.
* Microsoft Entra Tenant/Authority configuration.
* Client secret or certificate configuration.
* Redirect URI.
* Graph API base URL.
* Required Graph scopes.
* Key Vault configuration.
* Token cache encryption configuration.
* Webhook notification URL.
* Graph subscription renewal settings.

Do not commit actual secrets or production credentials.

Provide an .env.example or equivalent configuration template.

Use the existing configuration and secret-management conventions.

33. Azure and AKS Considerations

Ensure the integration is suitable for AKS deployment.

Specifically:

* MSAL cache must be durable across pod restarts.
* Cache updates must be safe across multiple replicas.
* Application secrets must be retrieved securely.
* Use Workload Identity for Key Vault access.
* OAuth callback URLs must be compatible with the deployed ingress and HTTPS configuration.
* Webhook URLs must be publicly reachable by Microsoft Graph where required.
* Subscription renewal must be supported by a reliable background mechanism.
* Background jobs must resolve the correct user’s persistent Microsoft authorization.

Do not make the integration dependent on a particular AKS pod or in-memory session.

⸻

PHASE 12: Documentation and Handover

34. Required Documentation

Create implementation documentation covering:

1. Overall architecture.
2. Microsoft Entra application registration.
3. Multi-tenant application configuration.
4. Redirect URI configuration.
5. Delegated Graph permissions.
6. Customer administrator consent process.
7. User-level Microsoft connection process.
8. Persistent MSAL token-cache architecture.
9. Token renewal and reauthorization behavior.
10. Outlook email APIs.
11. Outlook calendar APIs.
12. Teams transcript APIs.
13. Teams tenant-level prerequisites.
14. Environment configuration.
15. Azure Key Vault and Workload Identity setup.
16. AKS deployment considerations.
17. Troubleshooting common OAuth and Graph errors.

Include sequence diagrams for:

* Microsoft OAuth connection.
* Silent token acquisition.
* CRM logout and subsequent login.
* Sending an email using the persistent connection.
* Creating a calendar invitation.
* Retrieving a Teams meeting transcript.

⸻

13. Implementation Strategy and Phase Gates

Implement the solution in the following order:

Phase	Deliverable
0	Existing codebase assessment and architecture alignment
1	Multi-tenant Entra OAuth integration
2	Persistent encrypted MSAL token cache and authorization lifecycle
3	Outlook email read/send
4	Outlook calendar read/create/update/cancel
5	Teams meeting transcript retrieval
6	Frontend integration settings and connection experience
7	Production security, reliability, observability
8	Integration tests, deployment readiness, and documentation

The phases are implementation boundaries, not separate prompts.

Complete them sequentially within this implementation task.

At the end of every phase:

* Summarize what was implemented.
* List files created or modified.
* List database migrations.
* List configuration changes.
* Run relevant tests.
* Report test results.
* Identify unresolved dependencies or blockers.

Do not claim that a feature is complete if it has only been scaffolded or mocked.

Do not silently skip a requirement. If something cannot be implemented because an external Microsoft tenant, administrator consent, credential, license, or infrastructure dependency is unavailable, implement the supported parts, document the exact blocker, and provide the required validation steps.

Do not introduce unrelated refactoring or unnecessary dependencies.

Prefer Microsoft Graph v1.0 APIs and official Microsoft-supported MSAL libraries.

⸻

14. Final Acceptance Criteria

The implementation will be considered complete when the following end-to-end experience works:

A. One-time Microsoft connection

A CRM user logs in through PingFederate, connects their Microsoft 365 account, and completes OAuth authorization.

B. Persistent authorization

The Microsoft connection and encrypted MSAL cache are persisted on the backend.

The user logs out of the CRM and logs in again. The Microsoft connection remains available.

C. Outlook email

The user can read emails and send emails through their connected Outlook account without repeating OAuth authorization.

D. Outlook calendar

The user can read calendar events, create invitations, update existing events, and cancel events through Microsoft Graph.

E. Teams transcripts

The user can retrieve transcripts for supported scheduled Teams meetings, provided the required administrator consent and tenant-level configuration are in place.

F. Multi-tenant support

At least two independent customer Microsoft tenants can connect to the same CRM application registration, with strict data and token-cache isolation.

G. AKS resilience

The integration continues to work after backend restarts and across multiple AKS replicas, without losing the persistent Microsoft authorization.

H. Security

No Microsoft tokens are exposed to the frontend, and CRM logout does not revoke or delete the Microsoft integration.

⸻

Final Instruction to the Coding Agent

Treat this as an end-to-end implementation task, not merely an architecture proposal.

First inspect the existing repository and align the design with its current architecture. Then implement the phases sequentially, making actual code changes, database migrations, frontend changes, tests, and documentation as required.

Prioritize correctness, security, maintainability, and production readiness over speed.

The most critical architectural requirement is that Microsoft 365 authorization must be persistent, securely stored on the backend, independent of PingFederate CRM sessions, and reusable across application sessions and AKS restarts.

Do not weaken this requirement or replace it with a login-time OAuth flow.
