<div align="center">
  <a href="https://brickkit.dev">
    <picture>
      <source srcset="./logo-dark.svg" media="(prefers-color-scheme: dark)"/>
      <source srcset="./logo-light.svg" media="(prefers-color-scheme: light)"/>
      <img src="./logo-light.svg" alt="Brick" width="120"/>
    </picture>
  </a>

  <h1>The backend framework for Effect</h1>

  <p>Write actions, tables and events in TypeScript. Brick serves the HTTP API, the OpenAPI document,<br/>a typed client, MCP tools and a dev dashboard from the same code, on Bun.</p>

  <p>
    <a href="https://www.brickkit.dev/docs">Docs</a>
    ·
    <a href="https://www.brickkit.dev/tutorial">Tutorial</a>
    ·
    <a href="https://www.brickkit.dev/examples">Examples</a>
    ·
    <a href="https://www.brickkit.dev/blog">Blog</a>
  </p>
</div>

```ts
import { brick, defineService } from "@brickkit/core";
import { Effect, Schema } from "effect";

const pages = defineService("pages");

pages.action({
  name: "get",
  method: "GET",
  public: true,
  input: Schema.Struct({ id: Schema.String }),
  output: Schema.Struct({ id: Schema.String, title: Schema.String }),
  execute: ({ input }) => Effect.succeed({ id: input.id, title: "Home" }),
});

export default brick({ services: [pages] });
```

This serves `GET /api/pages/get?id=home`, with its OpenAPI entry at `/openapi.json` and a reference at `/docs`.

Start a new app, with a database, tests and lint:

```sh
bunx @brickkit/cli new my-app
```

## Projects

| Project | What it is |
| --- | --- |
| [**brick**](https://github.com/get-brickkit/brick) | The framework and its CLI: services, validated actions, CRUD, events, schedules, workflows and a typed client. |
| [**uptime-kit**](https://github.com/get-brickkit/uptime-kit) | A self-hosted uptime monitor with alerts and public status pages, built with Brick. [uptime.brickkit.dev](https://uptime.brickkit.dev) |
| [**ui**](https://github.com/get-brickkit/ui) | Components for observability, devops and internal tools, for React and Effect. [ui.brickkit.dev](https://ui.brickkit.dev) |
| [**plaq**](https://github.com/get-brickkit/plaq) | Renders code to a PNG, in Brick's style or any ray.so theme. One Rust binary, no browser. [plaq.brickkit.dev](https://plaq.brickkit.dev) |
| [**evals**](https://github.com/get-brickkit/evals) | Reproducible evals for coding agents on real repos, with every run and grade published. |

## Take part

- Found a bug or have an idea? Open an issue in that project's repository.
- Want to change Brick itself? Start with the [contributing guide](https://github.com/get-brickkit/brick/blob/main/CONTRIBUTING.md).
- Found a security problem in Brick? Report it privately, as the [security policy](https://github.com/get-brickkit/brick/security/policy) describes.
