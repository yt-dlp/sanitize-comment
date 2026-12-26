# sanitize-comment
GitHub Action to sanitize suspicious comments

## Usage
```yml
name: Sanitize comment

on:
  issue_comment:
    types: [created, edited]

permissions: {}

jobs:
  sanitize-comment:
    name: Sanitize comment
    permissions:
      issues: write # Needed by yt-dlp/sanitize-comment to edit comments
    if: vars.SANITIZE_COMMENT && !github.event.issue.pull_request
    runs-on: ubuntu-latest
    steps:
      - name: Sanitize comment
        uses: yt-dlp/sanitize-comment@d8158de5f42d5ca63bee0f914b2e0a83ebd77c45 # v1.1.0
```
In the above example, the sanitize-comment action is only triggered if the repository has a `SANITIZE_COMMENT` variable set.
Additionally, the second condition restricts it to run on issues only. It can be removed if you want to sanitize pull request comments as well.

## Options

Set the `ALLOW_EXEMPTIONS` environment variable to `true` to exempt the repository owner or organization members from comment sanitization. Note that enabling this option will result in an additional GitHub REST API request to check if the commenter has org membership, unless the commenter is the sole owner of the repository.

e.g.:
```yml
jobs:
  sanitize-comment:
    name: Sanitize comment
    permissions:
      issues: write # Needed by yt-dlp/sanitize-comment to edit comments
    runs-on: ubuntu-latest
    steps:
      - name: Sanitize comment
        env:
          ALLOW_EXEMPTIONS: true
        uses: yt-dlp/sanitize-comment@v1
```

Set the `REPLY_TO_ISSUE` environment variable to `true` to enable the action to reply to the issue upon sanitization of a suspicious comment. This can be useful to notify users who are only following the issue via email or webhook notifications, since they may never see the sanitized version of the suspicious comment.

e.g.:
```yml
jobs:
  sanitize-comment:
    name: Sanitize comment
    permissions:
      issues: write # Needed by yt-dlp/sanitize-comment to edit comments
    runs-on: ubuntu-latest
    steps:
      - name: Sanitize comment
        env:
          REPLY_TO_ISSUE: true
        uses: yt-dlp/sanitize-comment@v1
```
