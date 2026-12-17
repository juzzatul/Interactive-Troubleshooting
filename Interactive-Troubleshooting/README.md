# SignalDesk Interactive Troubleshooting

A local, vanilla JavaScript troubleshooting app for ten IT and network device categories. Open `index.html` directly in a current browser; no backend or build step is required. Google Fonts are optional and fall back to system fonts when offline.

## Use

Choose a device from the dashboard or sidebar. Read the active flowchart node and instructions, then select YES/NO on the decision itself or in the instructions panel. Actions lead to a retest decision. Use Previous step or Restart at any time. Resolved paths and escalation recommendations finish with a summary.

## Project structure

- `index.html` — app shell and module loading
- `style.css` — responsive enterprise interface
- `script.js` — shared graph navigation, renderer and progress
- `devices/*.js` — independent device graphs and diagnostic content

Each device graph contains start, power/hardware, network, service, corrective action, retest, safe-next-check, resolved, and escalation nodes. Validate model capabilities and site baselines before applying configuration changes; unsupported functions are N/A.

## GitHub Pages

Create a repository, commit the project files, and push the default branch. In repository Settings → Pages, choose deploy from a branch, select the default branch and root (`/`), then save. The site entry point is `index.html`.

## Notes

The shared diagnostic graph structure is intentionally conservative; device modules supply device-specific checks while model-dependent settings remain tied to the vendor/site baseline. The application stores no diagnostic data and requires no server.
