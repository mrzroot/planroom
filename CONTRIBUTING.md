# Contributing to Planroom

Thanks for helping! Issues and pull requests in **English or Persian** are welcome.

## Development setup

```bash
git clone https://github.com/mrzroot/planroom && cd planroom
docker compose up --build --wait
python tests/smoke.py
```

These are the same checks CI runs on every pull request.

## Pull requests

- Keep each pull request to one change, and describe what it fixes and how you checked it.
- Add or update a test when you change behaviour.
- If the change is user-facing, update README.md.

## Bugs and ideas

Use the [issue forms](https://github.com/mrzroot/planroom/issues/new/choose). For a bug, include the exact command or steps, the full output, and your OS.

## Security

Please report vulnerabilities privately via [GitHub security advisories](https://github.com/mrzroot/planroom/security/advisories/new).
