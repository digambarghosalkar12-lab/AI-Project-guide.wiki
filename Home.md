# AI-Native Development Framework — maintainer wiki

This GitHub-only documentation explains how to navigate and operate the framework. The public article introduces its rationale; this wiki is a practical reference. These pages are ordinary repository Markdown, not an automatically published GitHub Wiki.

## Read in order

1. [Architecture and terminology](Architecture.md)
2. [Directory and context model](Directory-and-Context.md)
3. [Builder workflow](Builder-Workflow.md)
4. [Validation, failure, and shadow evaluation](Validation-and-Failure.md)

## Architecture source and precedence

Source: the validated architecture summary in the “Validate Codex Handoff” conversation, retrieved October 4, 2026. Original handoff/master attachments were not present in that conversation. This documentation preserves the available locked decisions; it does not claim to reproduce missing source files or prescribe their undisclosed schemas.

Within the framework, `GLOBAL-RULES.md` has highest precedence. Newer locked Builder decisions override older placeholders: Agents must never be embedded in Plugins, and `PLAN.md` is not automatically loaded at runtime. Illustrative paths and state fields in this wiki are examples, not additional locked requirements.

## Documentation maintenance

The site uses static HTML and CSS. There is no package manifest, build pipeline, lint command, or test suite configured in the inspected repository. Serve the repository with a static HTTP server for previews. Check changed HTML, metadata JSON, SVG/XML, local paths, fragments, and the sitemap before publication. Inspect desktop and narrow-screen layouts.

The editable [diagram sources](../assets/articles/ai-native-framework/) are shared through relative image references. Keep diagram text consistent with the nearby prose. The PNG is a social preview derived from the capability SVG.

Keep wiki pages out of public article navigation and the sitemap. `/wiki/` is excluded in `robots.txt`; that is a crawler directive, not an access restriction. If hosting serves every repository file, configure the deployment to exclude `wiki/` when strict GitHub-only delivery is needed. No deployment configuration currently exists in this repository.
