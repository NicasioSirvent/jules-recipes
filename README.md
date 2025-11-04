# Jules Recipes

A collection of AI-assisted development prompts and recipes for common programming tasks.

## Everyday Dev Tasks
- Refactor {tal} file from {x} to {y} // general purpose, any lang or repo
- Add a test suite // repos lacking test coverage
- Add type hints to {tal} Python function // py code transition to typed code
- Generate mock data for {a specific} schema // API, frontends, test-heavy environments
- Convert these commonJS modules to ES modules // JS/TS project modernizing legacy code
- Turn this cb-based code into async/await // js or py to async logic
- Implement a data class for this dict structure // for py moving to more structured data handling w/ dataclasses or Pydantic
- Update dependencies to latest versions // keeping project dependencies up-to-date
- Add error handling to this function // improve code resilience
- Extract this method into a separate utility // improve code organization
- Add caching to this expensive computation // performance improvements
- Migrate this code from {old_framework} to {new_framework} // framework upgrades
- Add logging to track execution flow // debugging and monitoring
- Convert this configuration from JSON to YAML // standardizing configuration format
- Add input validation to this API endpoint // security improvements
- Implement retry logic for flaky external API calls // improve reliability
- Replace this deprecated library with a modern alternative // keeping code current
- Dockerize this application for consistent development and deployment environments // for creating portable and scalable applications.
- Implement internationalization (i18n) to support multiple languages // for applications targeting a global audience.

## Debugging
- Help me fix {tal} error // from any repo where you're stuck on a runtime or build error
- Why is {this code} slow? // Performance profiling for loops, or queries
- Trace why this value is undefined // frontend and backend js/ts bugs
- Diagnose this memory leak... // Server side apps or long-running processes
- Add logging to help debug this issue... // useful when fixing silent failures
- Find race condition in this async code... // Concurrent systems in js, python, go...
- Add print statements to trace the execution flow of this Python script // for debugging complex py scripts or understanding unexpected behaviour
- Identify the root cause of this timeout error // network or performance issues
- Debug why this test is flaky // intermittent test failures
- Find the source of this null reference exception // null safety issues
- Profile CPU usage in this application // performance optimization
- Analyze memory dumps to find allocation issues // memory debugging
- Trace execution path of this recursive function // stack overflow issues
- Check for infinite loops in this algorithm // algorithm debugging
- Identify bottlenecks in this database query // SQL optimization
- Debug why these tests pass locally but fail in CI // environment-specific issues
- Analyze and optimize database queries that are causing performance bottlenecks // for improving application speed and efficiency.
- Debug race conditions in a multithreaded application // for ensuring correctness in concurrent systems.

## Documentation
- Write a README for this project // Any repo lacking a basic project overview
- Add comments to this code // Improves maintainability of complex code
- Write API docs for this endpoint // REST or GraphQL backends
- Generate Sphinx-style docstrings for this Python module/class/function
- Create a changelog for the latest release // project release documentation
- Write a contribution guide for new team members // onboarding documentation
- Document the architecture of this system // high-level system understanding
- Add inline documentation to this complex algorithm // code clarity
- Write user guides for this feature // end-user documentation
- Create a style guide for this codebase // coding standards documentation
- Add JSDoc comments to this JavaScript module // frontend/backend JS documentation
- Write a technical specification for this feature // design documentation
- Document the deployment process // ops documentation
- Create diagrams explaining this system // visual documentation
- Add examples to this library's documentation // usage examples
- Create a tutorial for getting started with the project // to help new users quickly learn the basics.
- Document the project's coding style and conventions // to maintain a consistent and readable codebase.

## Testing
- Add integration tests for this API endpoint Express, FastAPI, Django, Flask apps
- Write a test that mocks fetch // Browser-side fetch or axios logic
- Convert this test from Mocha to Jest // js test suite migration
- Generate property-based tests for this function // functional or logic-heavy code
- Simulate slow network conditions in this test suite // Web and mobile apps
- Write a test to ensure backwards compatibility for this function // Library or SDK maintainers
- Write a Pytest fixture to mock this external API call... // for python projects using Pytest and needing robust mocking for testing
- Add unit tests for all uncovered functions // improve test coverage
- Create test data factories for this schema // test data generation
- Add end-to-end tests for this critical user flow // complete user journey testing
- Write snapshot tests for this component // UI stability testing
- Add performance tests for this API endpoint // load and performance testing
- Create parameterized tests for this function with various inputs // test different scenarios
- Add contract tests for this API // API contract validation
- Write security tests for this authentication flow // security validation
- Create load tests for this service // performance under stress
- Implement contract testing for microservices to ensure API compatibility // for maintaining reliable communication between services.
- Add accessibility testing to the CI/CD pipeline // to ensure the application is usable by people with disabilities.

## Package Management
- Upgrade my linter and autofix breaking config changes js/ts repos using ESLint or Prettier
- Show me the changelog for React 19 // Web frontend app using React
- Which dependencies can i safely remove? // Bloated or legacy codebases
- Check if these packages are still maintained // For seguridad or long-term projects
- Set up Renovate or Dependabot // best for active projects with CI/CD
- Audit dependencies for security vulnerabilities // security scanning
- Update lock files after dependency changes // dependency consistency
- Migrate from npm to yarn or pnpm // package manager changes
- Add a dependency graph visualization // understand project dependencies
- Split this monolithic package into smaller modules // package architecture
- Configure dependency caching in CI // build performance
- Add pre-commit hooks for dependency checks // code quality
- Set up automated dependency updates // maintain current dependencies
- Resolve conflicting dependency versions // dependency conflicts
- Create a package distribution build // publishing packages
- Configure a private package registry for internal libraries // for managing and sharing proprietary code.
- Automate the process of updating dependencies and running regression tests // to keep the project up-to-date and stable.

## AI-Native Tasks
- Analyze this repo and generate 3 feature ideas // Vision-stage or greenfield products
- Identify tech debt in this file // Codebases w/ messy or fragile logic
- Find duplicate logic across files // Sprawling repos lacking DRY practices
- Cluster related functions and suggest refactors // Projects with lots of utils or helpers
- Help me scope this issue so Jules can solve it // For working w/ Jules on real projects
- Convert this function into a reusable plugin/module // Componenting logic-heavy code
- Refactor this Python func to be more amenable to parallel processing (e.g., using multiprocessing or threading) // for optimizing performance in computationally intensive Python applications
- Suggest architecture improvements for scaling this application // system design
- Identify files that are frequently changed together // refactoring opportunities
- Find functions that violate single responsibility principle // code quality
- Analyze commit history to identify risky areas of code // maintenance insights
- Recommend design patterns for this problem // architectural guidance
- Identify code smells in this module // refactoring suggestions
- Suggest performance improvements for this algorithm // optimization
- Analyze test coverage and suggest important areas to test // testing strategy
- Find opportunities to apply functional programming concepts // code modernization
- Use AI to generate code documentation in multiple languages // to make the project accessible to a global audience.
- Automatically identify and refactor code that does not follow best practices // to improve code quality and maintainability.

## Context
- Write a status update based on recent commits
- Summarize all changes in the last 7 days
- Generate a weekly team update email // team communication
- Create a retrospective summary from this sprint // agile process
- Summarize the current project state for stakeholders // project reporting
- Write a technical blog post about this recent work // knowledge sharing
- Generate a presentation about system architecture // documentation
- Create a summary of lessons learned from this project // knowledge retention
- Write a handover document for this feature // team transitions
- Compile a list of decisions made this sprint // decision tracking
- Summarize the key issues from recent support tickets // quality insights
- Create a roadmap based on current development // planning
- Generate a summary of code review comments to identify common issues // to help improve the development process.
- Create a report on the project's technical debt and suggest a plan for addressing it // to improve the long-term health of the codebase.

## Fun & Experimental
- Add a confetti animation when {tal} action succeeds // Frontend web apps with user delight moments
- Inject a developer joke when {tal} build finishes // Personal projects or team tools
- Build a mini cli game that runs in the terminal // For learning or community fun
- Add a dark mode Easter Egg to this UI // Design-heavy frontend project
- Turn this tool into a GitHub App // Reusable platform-integrated tools
- Create an ASCII art logo for this project // terminal aesthetics
- Add a loading animation to the app // user experience enhancement
- Implement a secret cheat mode in this application // hidden features
- Create a visualizer for this data structure // educational tool
- Build a simple web-based game using this codebase // experimentation
- Add sound effects to button clicks // interactive enhancement
- Implement a virtual pet that appears during long operations // entertainment
- Create a meme generator based on this application // humor
- Add a color-changing theme system // customization
- Build an interactive tutorial within the application // user onboarding
- Create a command-line tool that generates a random project name and logo // to help developers get started with new projects.
- Add a feature that allows users to customize the application's theme // to provide a more personalized user experience.

## Start from Scratch
- What's going on in this repo? // Great for legacy repos or onboarding onto unfamiliar code
- Initialize a new Express app with CORS enabled // Web backend project using Node.js and Express
- Set up a monorepo using Turborepo and PNPM // Multipackage js/ts projects w/ shared dependencies
- Bootstrap a Python project with Poetry and Pytest // Python repos aiming for clean dependencies and test setup
- Create a starter template for a Chrome extension // Browser extension development
- I want to build a web scraper. start me off // Data scraping or automation using Python/Node
- Scaffold a React app with TypeScript and Tailwind // modern frontend development
- Initialize a new Django project with user authentication // web framework setup
- Create a basic GraphQL API with Apollo // API development
- Set up a database migration system for this project // data management
- Bootstrap a mobile app using React Native // mobile development
- Initialize a microservices architecture with Docker // system architecture
- Setup a CI/CD pipeline for this repository // deployment automation
- Create a CLI tool for this common task // utility development
- Build a static site generator for this content // publishing tools
- Initialize a machine learning project with proper structure // ML project setup
- Create a new project with a serverless architecture using AWS Lambda and API Gateway // for building scalable and cost-effective applications.
- Set up a new project with a JAMstack architecture using Next.js and a headless CMS // for building fast and secure websites.