Welcome to the milione-web wiki!
# Chacinados Milione — Sitio Web (`chacinados-milione.ar`)

Landing y catálogo dinámico en **Next.js 16.3.3** (`pnpm@12.3.4`), alimentado desde Google Sheets y medido con GA4 + registro propio de clics salientes. Release actual: `v1.0.0`.

## Arquitectura y entornos

| Entorno | Rama Git | Directorio en LXC 103 (`192.168.1.104`) | Proceso PM2 | Puerto |
| :--- | :--- | :--- | :--- | :--- |
| Producción | `main` | `/var/www/landing` | `milione-landing` | `3000` |
| QA | `desarrollo` | `/var/www/landing-qa` | `milione-qa` | `3001` |

* **Grillas de imágenes (`app/page.tsx`):**
  * Sección **Tradición** (`fotosContenido`, `seccion = tradicion`): grilla `grid-cols-2`, 4 tarjetas `aspect-square` (`tra-4` con `object-[25%_25%]`).
  * Sección **Nuestra Historia** (`fotosContenido`, `seccion = historia`): grilla `grid-cols-2`, 4 tarjetas `aspect-3/4` con encuadres manuales por índice.
* **Analítica y eventos (`Issue #7`):**
  * **GA4:** `@next/third-parties/google` (`<GoogleAnalytics />`) en `app/layout.tsx`, leyendo `NEXT_PUBLIC_GA_ID` (`G-L6G11NP834`) en tiempo de **build**.
  * **Clics salientes (`components/TrackedLink.tsx`):** registra solo clic izquierdo (`onClick`) vía `navigator.sendBeacon('/api/track', ...)` y dispara `gtag('event', 'click_<accion>')`.
  * **Acciones permitidas (`app/api/track/route.ts`):** `whatsapp`, `instagram`, `facebook`, `maps`, `telefono`, `feditec`. Ignora peticiones cuyo `host` incluya `localhost` o empiece con `qa.`.
  * **Destino en Google Sheets (`Milione - CMS Web`):** hace `append` en `eventosWeb!A:D` (`Fecha`, `Mes`, `Accion`, `Origen`) con hora `America/Argentina/Buenos_Aires`. La pestaña `resumenMensual` consolida `A1:H1` (`Mes`, `whatsapp`, `instagram`, `facebook`, `maps`, `telefono`, `feditec`, `Total`) con `=COUNTIFS(eventosWeb!$B:$B; $A2; eventosWeb!$C:$C; B$1)` en `B2:G2` y `=SUM(B2:G2)` en `H2`.

## Variables de entorno requeridas (`.env.production`)

No se suben a Git. Resguardar una copia en gestor de contraseñas:

```env
GOOGLE_SHEET_ID="182Z1a8BjcHj3aM2VYS3YcrEl7IkbtoHzuYRncnn-iE0"
GOOGLE_CLIENT_EMAIL="sheets-cms-reader@milione-web-cms.iam.gserviceaccount.com"
GOOGLE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nMIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQC9l1f157/bYTA2\nDNG0Q241y9T3/4RyXt/xQo3zgVsll0EwtfMZQQp3k3wxX4GCpOG6xuuAWZ9SGcwp\nxzwEaSqqV6sqovTMwC35eJdsF2Uizv4qw9n0tPlrMJQAOoEvuCmQsRgDdPn+EaYe\nKPVgFTXavHVgC5ewUOS0i3b9kqz2CfpFUadEoZEuczqnDteNHm1P3fXpen6AJnCI\nsWQdQPDDWkU9XewlxPmuTZG+HzO967mE2RV1tThLzu/PQ319oUXnhXL/dPNrkunf\nalHft+4RyCGVi2w05+V9ILsnD+Ojrq0DEyRcYmln+GuEXQnN+wDJ96AXDOYdDUOB\nN+HhzdNTAgMBAAECgf9WJ3AmpCmLMkm2Rh0FeEmc01j0BCkrz/FJW/UlsqK4x63Y\nH4FY+IrJITxOiMKm8PD4RMIVO/oqVOQcwsIt6Zx5zAenAxDl+m7p7uLgkRZkZavF\nGJBITfUJwLQrZmqjmgyes9s1tvKOLMxQPaHuXQpxW91QHUnRKvFtxJ1N8wP7dG+t\nFoZWTGMeeHTFNE8JC/N7DBMZn39o97umh2cB73uFiSmMIHEsziy2zSQWp9D7224F\nG6YKJx04oeFrg4lek0TEe1GpxeVKUAMkXQW4aBtcv/6ljWREJBlf2au/M70XJ3Uj\nnmGMPeOXFMHim/XePqR46yd6osKM3IF5gKp2nUECgYEA4Kfht8giZdg5TLtivCz5\ndES/VPhJ9u3BlZwtqqsuqhDWG+geiansxHdYqSdthYYbnytKMm3UyQz9pVJ5bQwm\nn+Vcjc0vk/ktIMzVVcO2dG9Yu0krqVlpZbHJP/BnmSKXJoCIXJytP3V3phV84HTK\nXLbO/czUw93h2aVKM7DaVGECgYEA2AsLu/AMnNkbUp3urwUjiR7tukqcgl1KIi6w\nWl+5LMBpt3QnM5uTOHkG1QajOC5DFvPhxV1nEIf+i6fu1gSr24jxsMwbzJpIgx71\ncsGSXBGDJxNsJYyRgCCKunMV/BteNHGA1VHGimiqjQakWi1174RamhRmjapdK4Dz\n+RXthDMCgYEAqcV0yCPQCtLqCliZdscuBHVnedjgXGC0KFGMGSuf6hkrFI/HdBUb\nviTKtZn8JCmCejiGq7FgWkcc73ByHrxN/Auic+6Zg+OL/PuORG/QVBFJJs9W1XWi\nNp2yDkWopIsFWq1LX2Fvc0NcFgCrDBx2SLZFmnrOVu44nPdSKdn+REECgYEAuAOo\nifpr88jkgdktbPvWibvDRvK4Hj3xn+3engt8gQaexPh1T3rKycYkMJxHt9mHoWw3\nOFFXMPh0smVmg/pUm1gobKtdXkdnTe+3pngD/tGXwVfEvLLfV5/gKfFOn358HfUz\ng/70Of3ujtJCeODR3CICvcx0kWOzmhNrOxUXSosCgYEAhCbJOPCgz8IIFCT1N/AD\nwhMc7tmPkWGYwTh+7ZMjBmnaOZR8ZcKaOfnTNkySMyBowa2sHkW/dhatoHGYLdD0\nfxOBpeJuMCUkutL8j9GA8gDQD2zVnhmm/XMJVe87UJqOCHoxPcRfvtMqn2O4+4K9\n+d/Boe0jSlOONJ1HHuNFoh0=\n-----END PRIVATE KEY-----\n"
NEXT_PUBLIC_GA_ID="G-L6G11NP834"
