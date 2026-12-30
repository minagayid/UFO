# UFO — Ultimate Financial Operations

[Run the dashboard](#quick-start) · [Explore scenarios](#current-capabilities) · [Review forecast limits](#known-boundaries)

UFO is a React + TypeScript dashboard prototype for reviewing revenue,
expenses, forecasts, uncertainty bands, and what-if scenarios in one local
workspace.

![UFO dashboard showing projected June revenue, expenses, runway and uncertainty bands](docs/previews/overview.jpg)

*The bundled scenario projects $200,200 in June revenue and a 51.6% margin. Move the growth slider to compare your own scenario. All values are synthetic.*

## What changes when growth slows?

```mermaid
flowchart LR
    A["Growth"] --> B["Revenue forecast"] --> C["Projected margin"]
    D["Expense reduction"] --> E["Cost forecast"] --> C
    style A fill:#16324f,stroke:#16324f,color:#fff
    style C fill:#d1fae5,stroke:#0f766e,color:#134e4a
```

Record the projected margin, lower only the growth slider, then compare both forecasts at the same date. Reset growth before testing expense reductions. The built-in data needs no API key.

## Current capabilities

- Revenue forecasting with 50% and 80% uncertainty bands.
- Expense projections with adjustable reduction assumptions.
- KPI cards for projected revenue, expenses, margin, and cash runway.
- Functional growth, expense-reduction, and volatility sliders.
- A customizable canvas view with local layout persistence and JSON sharing.
- Optional browser-side Gemini copilot configuration; no key is committed.

The app uses synthetic data. It is a decision-support prototype, not an
accounting system or a source of verified financial advice.

## Quick start

```bash
npm ci
npm run dev
```

Open the local URL printed by Vite. For a production bundle:

```bash
npm run build
```

## Project structure

```text
src/
  components/   Dashboard, canvas, KPI, copilot, and scenario UI
  data/         Synthetic revenue and expense inputs
  types/        Financial TypeScript models
  utils/        Forecast, expense, KPI, and class-name helpers
```

## Known boundaries

- Data is currently local and synthetic; there is no backend or persistence
  beyond browser storage for the canvas layout.
- There are no component tests or live financial-data integrations yet.
- `npm run build` type-checks the source and writes the bundle to `dist/`. Vite resolves TypeScript sources before older JavaScript copies. There is no standalone lint script.

## License

MIT — see [LICENSE](LICENSE) for details.
