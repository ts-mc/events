# Contributors and configuration

## Contributors

Git history currently credits `mihaiu`.

## Environment variable graph

The Events website documents one optional environment variable in `.env.example`.
Leave it unset to use the production canonical site URL.

```mermaid
flowchart TD
  A[NEXT_PUBLIC_SITE_URL optional] --> B[Canonical site origin]
  B --> C[Metadata and Open Graph URLs]
  B --> D[Sitemap and robots URLs]
  E[Unset] --> F[Production default origin]
```

`NEXT_PUBLIC_SITE_URL` is only needed when deploying behind a non-default canonical origin. It is a public URL, not a secret. The server address and other game facts are constants in `src/data/site.ts`, not environment variables.
