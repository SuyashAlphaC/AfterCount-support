# AfterCount for Jira privacy notice

Effective December 8, 2026. AfterCount runs on Atlassian Forge. This notice explains the data the app uses when a site administrator installs it in Jira and optionally connects Confluence.

## What the app uses

When you open a review or ask AfterCount Investigator a question, the app uses your Jira permissions to check whether you can edit that issue. It uses the issue’s assignee to check who can record a decision. It reads the issue ID and key, project and issue type, attachment metadata and subtask references as needed to display the panel and create evidence requests.

The review stores the service, region, billing month, customer identifiers and names, contract references, credit terms, imported monitoring intervals and their source labels. An import from an existing Jira attachment also records the attachment ID. The app records the acting Atlassian account ID and time alongside review changes and signed decisions so the team can trace who recorded them. Reviewers choose what to include in free-text fields and evidence files.

When a reviewer pins an agreement, AfterCount reads the selected Confluence page version with that user’s permissions. Forge stores the page ID, version number, paragraph position, effective date and reviewer-confirmed Jira terms. New pins also store a SHA-256 fingerprint of the selected paragraph text. The panel and Rovo fetch the source again using the viewer’s permissions and check the fingerprint before revealing the citation. Reviewers should enter terms, dates and clause labels suitable for the issue’s editors.

## Where information goes

The installed app keeps reviews in Forge-hosted storage for the installation, keyed by Jira issue. Its backend calls Atlassian services. Issue editors can see the customer terms and evidence for the whole review. Requesting evidence creates a Jira subtask containing the customer name, service, region and monitoring window. Jira controls access to that subtask and the original attachments.

When you use the Rovo agent, it reads the authorized review and supplies the selected customer’s calculation, recorded decision status, contract reference, evidence windows and file citations to Atlassian Rovo. Rovo can also receive the credit comparison and, when the current user can read the pinned page version, its title, clause excerpt, effective date and link. Chat messages and answers are processed by Atlassian. The app code has no external model provider or analytics service. [Atlassian privacy policy](https://www.atlassian.com/legal/privacy-policy)

Atlassian provides Forge invocation and error logs. AfterCount uses available logs to troubleshoot failures. The app code does not write review contents or uploaded CSVs to those logs. Site administrators can manage vendor log access in Atlassian Administration.

The separate local preview saves its review in the browser’s local storage. Clearing site data for the preview removes that browser’s copy.

## Retention and requests

Review history retains prior terms, withdrawn evidence records and signed decisions while the review is stored. Withdrawing a batch changes the calculation and preserves the original records for audit. Jira manages native subtasks and attachments separately. Atlassian manages the retention and recovery of Forge-hosted data after uninstallation. [Forge-hosted storage lifecycle](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/)

For access, correction or deletion requests, contact your site administrator. For assistance from AfterCount, you or the administrator can request a private follow-up through the public support tracker. Keep names, account identifiers and the contents of the request out of the public issue. [AfterCount support](https://github.com/SuyashAlphaC/AfterCount-support/issues)
