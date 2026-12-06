# lebenslauf-redirect

Redirects `lebenslauf.slejska.eu` to `https://www.slejska.eu/lebenslauf/` and forwards legacy subpaths:

- `/` -> `https://www.slejska.eu/lebenslauf/`
- `/gaplingo/...` -> `https://www.slejska.eu/gaplingo/...`
- `/lebenslauf/...` -> `https://www.slejska.eu/lebenslauf/...`
- Any other path -> `https://www.slejska.eu/lebenslauf/<path>`
