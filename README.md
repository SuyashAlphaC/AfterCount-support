# AfterCount for Jira support

AfterCount helps Jira teams review how an outage affects customer service credits. It reconciles monitoring intervals against a monthly uptime commitment, shows which missing minutes could change the credit, and lets the assigned reviewer record a decision.

Try the fictional November outage without an account. The demo saves the review in your browser. [Open the interactive demo](https://suyashalphac.github.io/AfterCount-support/)

A Jira site administrator can install AfterCount for the team. Open a Jira issue, choose **View app actions → AfterCount**, then **Load November example**. Sites with Rovo enabled can also use **Ask Rovo** to investigate a customer’s credit. [Install AfterCount for Jira](https://suyashalphac.github.io/AfterCount-support/install/)

To verify a contract, have a site administrator connect AfterCount to Confluence on the same site through Atlassian Administration. Back on the Jira issue, choose **Pin agreement version**, enter the page URL or ID, select the published version and clause, and confirm the effective date and credit terms. **View clause** opens the pinned text. The browser demo provides fictional page **4200** with November terms in version **1** and a December amendment in version **2**. [Atlassian’s guide to connecting an optional app](https://developer.atlassian.com/platform/forge/migrating-a-forge-app-to-support-multiple-atlassian-apps/#migrating-to-multi-app-compatibility)

**View clause** identifies the published version, paragraph number and reviewer-confirmed effective date. For new pins, the panel and Rovo verify the paragraph text against its saved fingerprint. Each viewer needs Confluence access to open the original. A change partway through the billing month requires a separate prorated calculation.

After a signed review changes, **What changed since sign-off?** shows the original and current credit, withdrawn files and their reasons, and the UTC minutes affected by missing, conflicting or maintenance records. Overlapping records count once within the billing month. After a second sign-off, use **History → Compare signed decisions** to inspect both results.

For help, open a support issue. Include the action you took, the result you expected and the message you saw. A fictional example works well. This tracker is public. Keep real contract amounts, account IDs, issue URLs, credentials and monitoring files in your own Jira site. [Open a support issue](https://github.com/SuyashAlphaC/AfterCount-support/issues/new)

For a question involving private information, contact your Jira site administrator first. You or your administrator can request a private follow-up through the tracker with a general description that identifies neither the site nor the people involved.

Read how the app handles Jira, Forge and Rovo data. [Privacy notice](PRIVACY.md)
