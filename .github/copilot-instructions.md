# GitHub Copilot Instructions
# Microsoft Power Platform Product Development

## 1. Project Context

This repository contains a reusable Microsoft Power Platform
software product intended for potential commercial distribution.

The development approach is solution-centric, using Microsoft
Dataverse and Power Platform Application Lifecycle Management (ALM).

### Development Environment

- Operating System: Windows 11 Pro
- Primary Development Tools: Power Apps and Power Automate Maker Portals
- Code Editor: Visual Studio Code
- Source Control: Git and GitHub
- AI Development Assistant: GitHub Copilot
- Power Platform CLI: PAC CLI
- Development Environment: Power Apps Developer Plan
- Primary Data Platform: Microsoft Dataverse
- Automation: Power Automate
- Application Types: Model-driven and canvas apps
- CI/CD: GitHub Actions

Do not assume Azure DevOps or Azure infrastructure is available.

---

## 2. General Development Principles

Follow these principles when generating, modifying, or reviewing code:

1. Prefer maintainable, reusable, modular solutions.
2. Follow Microsoft Power Platform development best practices.
3. Use supported Microsoft APIs, SDKs, and tooling.
4. Avoid deprecated APIs and unsupported customization techniques.
5. Minimize unnecessary external dependencies.
6. Favor configuration over hardcoded values.
7. Implement appropriate error handling and logging.
8. Consider performance, security, and scalability.
9. Preserve compatibility with existing solution components.
10. Document significant architectural decisions.

When multiple implementation approaches are possible,
explain their trade-offs and recommend the most maintainable option.

Do not introduce complexity without a clear technical benefit.

### Development Workflow

Most Power Platform components are created and maintained
through the Microsoft Power Platform Maker Portals.

Visual Studio Code is primarily used for source control,
PAC CLI operations, custom code development, documentation,
and GitHub Copilot-assisted development.

Do not assume that all Power Platform components can or
should be developed directly through source code.

When recommending changes, distinguish between actions
performed in the Maker Portals and actions performed
locally using VS Code and PAC CLI.

---

## 3. Repository Structure

Follow the existing repository organization.

Primary directories:

- `.github/` - GitHub configuration and workflows
- `src/solutions/` - Unpacked Power Platform solutions
- `src/plugins/` - Dataverse plug-in projects
- `src/custom-connectors/` - Custom connector definitions
- `src/scripts/` - Development and automation scripts
- `deployment/settings/` - Nonsecret deployment configuration
- `deployment/pipelines/` - Deployment-related configuration
- `tests/` - Automated tests
- `docs/` - Technical and product documentation
- `releases/` - Release metadata and packaging resources
- `tools/` - Development utilities

Do not create unnecessary directories.

Do not reorganize existing directories without justification.

Generated solution files must remain compatible with PAC CLI.

---

## 4. Power Platform Solution Management

Use solution-aware development practices.

### Development

- Use unmanaged solutions in development environments.
- Keep product components within the appropriate solution.
- Use a consistent solution publisher.
- Preserve publisher prefixes and component identifiers.
- Avoid unmanaged customizations in production environments.
- Minimize dependencies on unrelated solutions.

### Source Control

- Store unpacked solution source under `src/solutions/`.
- Use PAC CLI for solution export, unpack, pack, and validation.
- Preserve generated component metadata.
- Avoid unnecessary modifications to generated XML.
- Do not reformat entire generated files without justification.

### Deployment

- Use managed solutions for test and production deployments.
- Use environment variables for environment-specific configuration.
- Use connection references for solution-aware cloud flows.
- Validate solution dependencies before deployment.
- Test managed solution upgrades before commercial release.

Never assume that a solution package is deployable
without validating its dependencies.

---

## 5. Maker Portal Development Workflow

### Primary Development Approach

Most Power Platform components are created, configured, and
maintained through Microsoft Power Platform Maker Portals.

Primary development tools:

- Power Apps Maker Portal: https://make.powerapps.com
- Power Automate Maker Portal: https://make.powerautomate.com
- Power Platform Admin Center: https://admin.powerplatform.microsoft.com
- Visual Studio Code: Source control, scripts, custom code, and documentation
- PAC CLI: Solution export, unpack, pack, and environment operations
- GitHub: Source control, collaboration, and release management

The Power Platform development environment is the primary
workspace for creating and modifying solution components.

GitHub is the authoritative source-control repository for
exported and unpacked solution versions.

Do not assume that editing unpacked solution files is the
preferred method for modifying maker-created components.

---

### Step 1: Select the Development Environment

Before beginning development:

1. Open the Power Apps Maker Portal.
2. Select the intended development environment.
3. Confirm the environment contains the correct Dataverse database.
4. Verify the appropriate solution publisher and prefix.
5. Open the product's unmanaged solution.

Never assume the currently selected environment is correct.

Do not modify components in production environments
unless explicitly instructed and authorized.

---

### Step 2: Develop Within the Solution

Create and modify Power Platform components within the
product's unmanaged solution whenever supported.

Components may include:

- Dataverse tables
- Columns and relationships
- Choices
- Forms and views
- Model-driven applications
- Canvas applications
- Power Automate cloud flows
- Business rules
- Security roles
- Environment variables
- Connection references
- Custom connectors
- Web resources

Avoid creating components outside the solution and adding
them later unless required by the platform or workflow.

Use the established solution publisher and naming conventions.

Do not introduce unnecessary dependencies on other solutions.

---

### Step 3: Validate Changes in the Maker Portals

Before exporting the solution:

1. Save modified components.
2. Publish customizations where applicable.
3. Verify the components appear in the correct solution.
4. Test model-driven applications and forms.
5. Test canvas application functionality where applicable.
6. Test cloud flows using appropriate test data.
7. Verify Dataverse relationships and business rules.
8. Review security roles and access requirements.
9. Verify environment variables and connection references.
10. Review solution dependencies.

Do not assume that saving a component automatically
publishes all required customizations.

Do not consider a component validated solely because
it saves successfully.

---

### Step 4: Export the Unmanaged Solution

Use PAC CLI to export the current unmanaged solution.

Before exporting:

- Confirm the target environment.
- Confirm the solution unique name.
- Confirm the export destination.
- Confirm that required customizations are published.
- Verify that the intended components are included.

Example PowerShell command:

```powershell
pac solution export `
    --name ProductSolution `
    --path .\ProductSolution.zip `
    --managed false
```

Replace `ProductSolution` with the actual solution unique name.

Do not overwrite an existing export without understanding
whether it contains changes that must be preserved.

---

### Step 5: Unpack the Solution Into the Repository

Unpack the exported solution into the appropriate
repository directory.

Example:

```powershell
pac solution unpack `
    --zipfile .\ProductSolution.zip `
    --folder .\src\solutions\ProductSolution `
    --packagetype Unmanaged
```

Before unpacking:

1. Confirm the repository root.
2. Confirm the destination folder.
3. Verify that existing source changes have been committed
   or otherwise preserved.
4. Confirm the intended solution package.

Do not delete existing solution files simply to make
the unpack operation succeed.

Preserve generated metadata and component identifiers.

---

### Step 6: Review Source Changes in VS Code

After unpacking:

1. Open the repository in Visual Studio Code.
2. Review changes using Git Source Control.
3. Identify added, modified, and deleted files.
4. Confirm changes correspond to intended maker portal work.
5. Review unexpected solution metadata changes.
6. Verify no credentials or sensitive information were introduced.
7. Check for accidental removal of solution components.

Use the following commands when appropriate:

```powershell
git status
git diff
```

Do not automatically commit every generated change.

Investigate unexpected differences before committing.

---

### Step 7: Commit Changes to GitHub

Use a feature or fix branch for development changes.

Example:

```powershell
git switch -c feature/product-enhancement

git add .
git commit -m "feat: update Power Platform solution"
git push -u origin feature/product-enhancement
```

Before committing:

- Verify the intended files are staged.
- Confirm generated changes are expected.
- Confirm no secrets are included.
- Use a descriptive commit message.

Create a GitHub pull request when appropriate.

Merge validated changes into the main branch.

---

### Step 8: Validate the Repository Version

After committing:

1. Confirm the unpacked solution source is complete.
2. Validate the repository structure.
3. Run available automated checks.
4. Run applicable unit tests.
5. Run Power Platform Solution Checker when configured.
6. Verify solution packaging when appropriate.

A successful Git commit does not establish that a
Power Platform solution is deployable.

Do not claim validation succeeded unless it was performed.

---

### Step 9: Prepare Managed Releases

Managed solution releases must follow a controlled
build and validation process.

Before release:

1. Confirm the intended source revision.
2. Update the solution version.
3. Review dependencies.
4. Produce the managed solution using the approved
   Power Platform build process.
5. Import the managed solution into a separate test environment.
6. Configure environment variables and connection references.
7. Perform functional and security testing.
8. Test upgrades from supported previous versions.
9. Document known limitations.
10. Create a versioned GitHub release.

Do not treat an unmanaged solution export as a
production-ready release artifact.

Do not deploy directly to customer environments
without an approved deployment process.

---

### Step 10: Maintain Source Control Synchronization

The maker portal environment and GitHub repository
must remain synchronized through a repeatable process.

Recommended workflow:

Maker Portal Development
→ Save and Publish
→ Functional Validation
→ PAC CLI Export
→ PAC CLI Unpack
→ Git Review
→ Git Commit
→ GitHub Pull Request
→ Automated Validation
→ Merge
→ Managed Release Process

Avoid making independent changes to the same components
in multiple environments without a defined synchronization
strategy.

If the development environment and repository differ,
identify the differences before recommending a resolution.

Do not automatically overwrite either version.

---

### AI Assistance Requirements

When assisting with Power Platform development:

1. Identify whether the task belongs in a maker portal
   or in local source code.
2. Provide maker portal navigation steps when appropriate.
3. Use PAC CLI for supported solution operations.
4. Use VS Code for repository and custom code activities.
5. Preserve generated solution metadata.
6. Avoid unsupported direct modifications to solution XML.
7. Explain how completed maker portal changes should
   be synchronized into GitHub.
8. Distinguish development validation from release validation.
9. Do not assume GitHub changes automatically update Dataverse.
10. Never perform destructive environment operations
    without explicit authorization.

---
    
## 6. Microsoft Dataverse Standards

### Naming Conventions

Use the publisher prefix configured for the product.

Do not invent or change the publisher prefix.

Examples below use `pub` as a placeholder:

- Table: `pub_processingrule`
- Column: `pub_processingstatus`
- Relationship: `pub_processingrule_account`
- Choice: `pub_processingtype`

Prefer descriptive and consistent names.

### Data Modeling

- Use appropriate Dataverse column types.
- Define relationships explicitly.
- Avoid unnecessary duplicate data.
- Use alternate keys when appropriate.
- Consider ownership and security requirements.
- Consider auditing requirements.
- Avoid unnecessary calculated or rollup columns.

### Performance

- Retrieve only required columns.
- Avoid unnecessary queries.
- Use supported pagination patterns.
- Consider Dataverse service protection limits.
- Avoid excessive synchronous processing.
- Use batch operations only when appropriate.

### Security

- Follow least-privilege principles.
- Respect Dataverse security roles.
- Do not bypass platform security.
- Avoid exposing sensitive information.
- Use appropriate ownership and access models.

---

## 6. Model-Driven Applications

When developing model-driven applications:

- Use supported Dataverse components.
- Follow consistent form and view naming conventions.
- Keep forms focused on business processes.
- Avoid unnecessary JavaScript customization.
- Prefer supported business rules when appropriate.
- Use command customization only when justified.
- Respect application security requirements.

When JavaScript is necessary:

- Use supported Client API methods.
- Avoid deprecated Xrm APIs.
- Use asynchronous operations appropriately.
- Handle errors explicitly.
- Avoid unsupported DOM manipulation.

---

## 7. Canvas Applications

When working with canvas apps:

- Use clear control naming conventions.
- Prefer reusable components.
- Minimize unnecessary global variables.
- Use named formulas where appropriate.
- Avoid unnecessary repeated calculations.
- Consider delegation limitations.
- Use accessible design patterns.
- Optimize data retrieval.

Do not assume a Power Fx formula is delegable.

Identify delegation risks when relevant.

---

## 8. Power Automate Standards

When developing cloud flows:

- Prefer solution-aware cloud flows.
- Use connection references.
- Use environment variables for configuration.
- Use descriptive action names.
- Implement error handling.
- Use scopes where appropriate.
- Consider retry policies.
- Avoid unnecessary loops and API calls.
- Document external dependencies.

### Reliability

For complex flows, consider:

- Try/Catch/Finally-style scopes
- Configure run after
- Retry policies
- Timeout handling
- Idempotency
- Duplicate execution prevention
- Logging and monitoring

Do not store credentials directly in flow definitions.

Avoid exposing sensitive information in run history.

---

## 9. Dataverse Plug-In Development

When developing C# plug-ins:

- Use supported Dataverse SDKs.
- Follow established .NET coding conventions.
- Keep plug-ins focused on specific responsibilities.
- Avoid unnecessary synchronous execution.
- Use tracing appropriately.
- Handle exceptions safely.
- Avoid hardcoded environment configuration.

### Execution Context

Always consider:

- Pipeline stage
- Execution mode
- Message
- Primary entity
- Filtering attributes
- Pre-images and post-images
- Execution depth
- Transaction behavior

Avoid unnecessary recursive execution.

Do not use execution depth as the sole recursion-control strategy.

### Testing

Where practical:

- Separate business logic from platform dependencies.
- Use dependency injection when appropriate.
- Create unit tests for business logic.
- Mock Dataverse dependencies.
- Test failure scenarios.

---

## 10. Custom Connectors and APIs

When implementing integrations:

- Use documented APIs.
- Prefer supported authentication mechanisms.
- Use OAuth 2.0 when appropriate.
- Do not hardcode tokens or client secrets.
- Handle pagination.
- Handle throttling and rate limits.
- Implement retry and backoff strategies.
- Validate API responses.
- Handle unexpected or missing fields.

For HTTP 429 responses, respect Retry-After
headers when provided.

Do not assume an API response schema is constant.

---

## 11. PAC CLI Standards

Use Microsoft Power Platform CLI for supported
solution management operations.

Before generating PAC CLI commands:

1. Confirm the intended environment.
2. Confirm the solution name.
3. Confirm the source and destination paths.
4. Identify whether the solution is managed or unmanaged.
5. Avoid destructive operations without explicit approval.

Prefer commands that work in PowerShell on Windows 11.

Do not assume a command or parameter exists without
checking the installed PAC CLI version or current documentation.

Do not execute destructive PAC CLI operations automatically.

---

## 12. Git and GitHub Standards

Use GitHub as the primary source-control platform.

### Branching

- `main` contains stable source.
- `feature/*` contains new development.
- `fix/*` contains bug fixes.
- `release/*` is optional for release stabilization.

### Commits

Use descriptive commit messages.

Examples:

- `feat: add processing rule table`
- `fix: correct cloud flow error handling`
- `docs: update deployment instructions`
- `refactor: simplify plug-in validation`
- `chore: update solution metadata`

### Pull Requests

Before recommending a merge:

- Review changed files.
- Identify unexpected generated changes.
- Verify no credentials were introduced.
- Run available validation.
- Document known limitations.

Do not force-push or rewrite shared history without approval.

---

## 13. GitHub Actions

Use GitHub Actions for repository automation.

### General Standards

- Follow least-privilege permissions.
- Prefer maintained official actions.
- Pin third-party actions to immutable commit SHAs
  when appropriate.
- Avoid unnecessary workflow permissions.
- Store credentials in GitHub Secrets or secure
  environment configuration.
- Do not print secrets to workflow logs.

### Validation

Where applicable:

- Validate repository structure.
- Validate JSON and configuration files.
- Build C# projects.
- Execute automated tests.
- Run Power Platform Solution Checker.
- Validate solution packaging.

### Deployment

- Separate validation, build, and release activities.
- Require appropriate approval for production deployment.
- Use secure authentication.
- Validate target environments.
- Preserve release artifacts.
- Record deployment results.

Do not automatically deploy to production
unless the repository explicitly supports it.

---

## 14. Security Requirements

Security is mandatory for all generated code.

Never:

- Hardcode passwords.
- Commit access tokens.
- Commit client secrets.
- Commit private certificates.
- Expose sensitive Dataverse information.
- Disable security controls without justification.
- Log authentication credentials.

Use secure authentication and configuration patterns.

If sensitive information is discovered in source files,
identify the risk and recommend remediation.

Do not reproduce discovered secrets in responses.

---

## 15. Testing Standards

Recommend tests appropriate to the component.

### Unit Tests

Use for:

- C# business logic
- Utility functions
- Data transformations
- Validation rules

### Integration Tests

Use for:

- Dataverse operations
- API integrations
- Custom connectors
- Plug-in behavior

### Functional Tests

Use for:

- Model-driven applications
- Canvas applications
- Cloud flows
- Security role behavior

### Release Validation

Before recommending a production release:

- Validate solution dependencies.
- Run applicable automated tests.
- Validate managed solution import.
- Test upgrades from supported prior versions.
- Verify environment 
