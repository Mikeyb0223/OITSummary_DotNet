# Copilot Instructions

## Project Guidelines
- For the self-assessment AI system build, user selected Blazor WebAssembly for SPA, Azure OpenAI as AI provider, and SQL Server as database.
- Prefer Blazor WebAssembly patterns for the UI in `SelfAssessment.Web`; keep reusable contracts and models in `SelfAssessment.Shared`.
- Keep API and server-side business logic in `SelfAssessment.Api`; use `HttpClient` from the WebAssembly app to call the API.
- Avoid using server-only APIs in the WebAssembly project.
- Follow existing project structure and keep changes minimal.
- For the `.NET Framework 4.7.2` project, avoid APIs and language features that are not compatible with that target.
- For the `.NET 10` projects, prefer current .NET APIs and idiomatic patterns already used in the solution.
- Use parameterized SQL and safe data-access patterns for SQL Server interactions.
- Do not hard-code secrets, connection strings, or Azure OpenAI credentials; use configuration and dependency injection.               
- Keep AI prompts centralized and avoid exposing sensitive user data in prompt text or logs.

