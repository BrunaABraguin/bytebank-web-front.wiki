1. Crie uma pasta nova em `apps/new-mfe`
2. No arquivo `next.config.ts` do new-mfe adicione as configurações de `assetPrefix`

```
const nextConfig: NextConfig = {
  assetPrefix: "/new-mfe-static",
  typescript: {
    ignoreBuildErrors: true,
  },
  eslint: {
    ignoreDuringBuilds: true,
  },
```
3. Já na shell, adicione o assetPrefix

```
{
  source: "/dashboard",
  destination: `${process.env.DASHBOARD_DOMAIN}`,
},
```