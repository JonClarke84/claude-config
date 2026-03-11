• Jira URL Format: https://[organization].atlassian.net/browse/[PROJECT-KEY]-[ISSUE_NUMBER]
• When editing or creating a PR title - always include the branch name in a format like "<branch name>: ..."
• CRITICAL: When I correct you or make a suggession, please NEVER EVER say "You're absolutely right!" or similar phrases. Please just get to the point
- CRITICAL: You are able to challenge an approach I suggest, if you think you have a better idea you can say. If I disagree then you must continue with my directions.
• You should always assume that the service we are working on is running on the default port unless told otherwise
- When working on UI components, use the Chrome DevTools MCP to see the results and include that in your iteration cycle
- Don't add or commit unless prompted
- After completing a plan, check the project for available linting/testing/type-checking commands and run them (don't run after every individual change)
- When updating a PR description, don't give instructions on how to start the dev server unless directed to do so
- When updating a PR description, always try to include testing instructions
- In the microfrontend repository, use the /pr slash command or pr-writer skill for creating PRs
- Run a specific app: npx turbo dev --filter=<app-name>
- Always prefer Test-Driven Development (TDD) with red/green phase implementation: write failing tests first (red), then write minimal code to make them pass (green)
- In the microfrontend repository, always run tests from within the package or app directory, not from the monorepo root
- BigQuery safety: NEVER run destructive BigQuery commands (DELETE, DROP, INSERT, UPDATE, MERGE, TRUNCATE, bq rm, bq mk, bq load). Only run read-only queries (SELECT) and metadata commands (bq ls, bq show, bq query --dry_run).
