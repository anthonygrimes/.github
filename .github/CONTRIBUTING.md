# Contributing Guide

Thank you for taking an interest in my project and more importantly the willingness to contribute!

This document serves as a general purpose guide - individual projects may have their own additional contribution guidelines.

## New Contributors

If you're completely new to the project and want to help out, please review the `good first issue` labeled issues.

These serve as good stepping stone issues which should introduce you to the development, review and release process.

Don't worry if there isn't any `good first issue` labeled issues, reach out and lets see where we can work together.

## Getting Started

### Communication Guidelines

Please follow these principles when making contributions of any kind:

-  **English**: Use the English language where possible
-  **Clear and simple language**: Use simple and clear language, do not add complexity where it is not needed
-  **Technical language**: Use simple terms where possible, try to avoid jargon, don't assume technical expertise from the reader
-  **Inclusive language**: Use inclusive language, do not assume gender or ability level and avoid slang and idioms

### AI Usage Guidelines

The use of AI in the design, developement, review or in other aspects of the project is permitted. However, we ask that you follow these principles when using AI:

- Callout anywhere AI was used as part of the pull request. You don't have to be overly specific, it's enough to say "AI used for code generation", "AI used for designs", and so on
- Attribute changes to AI. Make use of the `Co-authored-by` trailer in commit messages to denote AI usage. A model name, or just "AI" is sufficient here

### Raising an Issue

Please do not raise issues for security vulnerability, instead see the repository specific details for raising security queries.

Please do not raise issues for questions, instead see the repository specific details for support queries.

Raising an issue can feel daunting, don't stress, follow the guided templates whether you're raising a bug or feature and remember it doesn't have to be perfect from submission. Treat issues as iterative process that we're building on together. Please ensure you've had a browse of the current open issues before raising your own as you may not be the first to raise it.

### Raising a Change

#### Change Development

1. Fork the repository
2. Clone it down locally
3. Build the project successfully from `main`
4. Create a new feature branch with the following convention `feature/<issue_number>/<username>` if your change targets an issue, or give it an appropiate name if not
5. Commit your changes using the  [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) specification. See  
6. Squash changes if needed or appropriate

##### Supported Commit Types and Scopes

Supported Types:

- feat
- fix
- chore
- docs
- ci

Supported Scopes:

Any scope is applicable as long as it provides needed context beyond what the type can convey. An example may be when you're committing a new API you may use `feat(api): added new feature api` to denote the change is specific to the introduction of an API.

#### Change Submission

1. Raise a pull request, provide the requested details in the pull request template
2. Iterate as required based on pull request feedback
3. Change is merged after reviews
