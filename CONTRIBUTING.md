# Contributing Guidelines

## Branch Naming Convention

1. Consistency: Contributors should follow the same branch naming pattern throughout the project.
2. Easy Identification: Branch names should clearly describe the task being worked on.
3. Work categories: Use prefixes such as feat/, fix/, and docs/ to identify new features, bug fixes, and documentation updates.
4. Team collaboration: Consistent names make it easier for FUTMinna Campus Transit contributors to understand, find, and review each other's work.

## Commit Message Convention

### Meaning

A commit message describes the changes a developer saves in Git and may explain why those changes were made. It is a short note attached to a set of changes in Git, saying what changed and, when needed, why.

### Why Consistency Matters

1. It makes history easy to scan, because every entry reads the same way.
2. It makes reviewing and searching easier, and tools can use it to generate changelogs or version numbers.

### Commit Types

|TYPE  |CAMPUS TRANSIT EXAMPLE               |
|------|-------------------------------------|
|feat  |feat: add shuttle tracking           |
|fix   |fix: correct shuttle location display|
|docs  |docs: update transit API guide       |

### How It Helps Developers

1. It helps developers to see the type, area, and purpose of a change without reading code.
2. If a bug appears, they can trace which commit introduced it and why it was made.

## Pull Request Guidelines

### What Is a Pull Request?

A pull request is a proposal to merge the changes on one branch into another, usually a feature branch into main.

### Importance of Reviews

1. It spreads knowledge, so more than one person understands each part.
2. It keeps the code readable and consistent with the project's standards.
3. It catches bugs, security problems and design mistakes before they reach main.

### Conditions Before Merging

1. Documentation should be updated if behaviour has changed.
2. The pull request (PR) should clearly describe what changed.
3. Automated tests and checks should pass.
4. Review comments should be addressed and merge conflicts resolved.
5. Another person besides the author should review and approve it.

### Project Example: FUTMinna Campus Transit

A contributor develops a shuttle-tracking feature on a separate branch and opens a pull request to merge it into main. Before it's merged:

1. Another developer reviews the code and checks that the feature works and meets the project requirements.
2. The contributor fixes any bugs or problems found.
3. All automated tests pass.
4. The reviewer approves the Pull Request.
