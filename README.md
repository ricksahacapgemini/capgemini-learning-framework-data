# Learning Framework Shared Counts

This public repository is the shared source for aggregate certification counts displayed by the Learning Framework. It must not contain employee names, email addresses, employee IDs, certification names, or other personal or confidential information.

The app reads `counts.json`. It is currently an unpublished template; approved aggregate counts have not been added.

## Granting edit access

Only approved editors need GitHub write access. The repository owner can add them under **Settings → Collaborators and teams**. Add editors to this data-only repository, not to the Learning Framework application repository.

## Publishing approved counts

1. Open `counts.json` and choose **Edit this file**.
2. Set `published` to `true`.
3. Set `updatedAt` to the current UTC time in ISO 8601 format, for example `2026-12-10T12:00:00Z`.
4. Replace `counts` with every learning area and its six level counts. Use non-negative whole numbers.
5. Commit the change. The framework refreshes the shared counts periodically and when a visitor returns to the page.

Example:

```json
{
  "version": 1,
  "published": true,
  "updatedAt": "2026-12-10T12:00:00Z",
  "counts": {
    "Architect": {
      "Level 0": 0,
      "Level 1": 0,
      "Level 2": 0,
      "Level 3": 0,
      "Level 4": 0,
      "Level 5": 0
    },
    "BA": {
      "Level 0": 0,
      "Level 1": 0,
      "Level 2": 0,
      "Level 3": 0,
      "Level 4": 0,
      "Level 5": 0
    },
    "Industry": {
      "Level 0": 0,
      "Level 1": 0,
      "Level 2": 0,
      "Level 3": 0,
      "Level 4": 0,
      "Level 5": 0
    },
    "Cloud": {
      "Level 0": 0,
      "Level 1": 0,
      "Level 2": 0,
      "Level 3": 0,
      "Level 4": 0,
      "Level 5": 0
    },
    "AI": {
      "Level 0": 0,
      "Level 1": 0,
      "Level 2": 0,
      "Level 3": 0,
      "Level 4": 0,
      "Level 5": 0
    },
    "Claude": {
      "Level 0": 0,
      "Level 1": 0,
      "Level 2": 0,
      "Level 3": 0,
      "Level 4": 0,
      "Level 5": 0
    },
    "Ocean": {
      "Level 0": 0,
      "Level 1": 0,
      "Level 2": 0,
      "Level 3": 0,
      "Level 4": 0,
      "Level 5": 0
    },
    "Agile": {
      "Level 0": 0,
      "Level 1": 0,
      "Level 2": 0,
      "Level 3": 0,
      "Level 4": 0,
      "Level 5": 0
    },
    "EM": {
      "Level 0": 0,
      "Level 1": 0,
      "Level 2": 0,
      "Level 3": 0,
      "Level 4": 0,
      "Level 5": 0
    }
  }
}
```

Only people with write access to this repository can change the file. The data is public, so only publish counts approved for internet-wide visibility.
