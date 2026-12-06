# spring-java-template

The template the AsyncAPI generator renders an adapter's code from: the Java classes of a `*-kafka`
module, its listeners and publishers with their configuration, generated from an AsyncAPI spec. The
rules of generation — what is generated, what is written by hand, and how a build runs the
generator — are the skill `api-first-codegen`'s.

## What it is

- A React-renderer template (`package.json`, `generator`) for the protocol `kafka`, with one
  required parameter, `javaPackage`.
- `template/` holds the files it renders, `hooks/` the generator's hooks, `lib/` the code they share.

## How it is released

- A Maven project of packaging `pom`, `com.lllbllllb.plugins:spring-java-template`, with no parent:
  parent-bom pins `spring-java-template.version`, so the template releases before parent-bom. Its
  version is `<revision>` in `pom.xml`; `package.json` carries none.
- Its build attaches two zips to the pom: classifier `template` — `package.json`, the lock file,
  `template/`, `hooks/` and `lib/` — and classifier `node-modules` — the production dependencies,
  installed by `npm ci --omit=dev` under `target/npm/`. The asyncapi mojo of api-generator resolves
  them by `spring-java-template.version`.
