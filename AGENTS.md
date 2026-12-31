# AGENTS.md · Taller-CI-CD

Guía para agentes de código. `CLAUDE.md` solo importa este fichero: edita este.

## Qué es

Última sesión del Taller Proyecto Web: integración y despliegue continuos sobre la app completa.

Documentación para alumnos: https://taller-threepoints-docs.netlify.app/docs/cd-ci/intro

## Estructura

- `api/`: API en Express + TypeScript (`src/components`, `src/routes`, `src/config`; contrato en `swagger.json`)
- `ui/`: cliente en React + Vite + styled-components, con i18n (`src/locales`)
- `delivery/`: manifiestos de Kubernetes con Kustomize
- `nginx/`, `docker-compose*.yml`: despliegue en contenedores
- `.github/workflows`: `ci.yml` (lint y tests con MongoDB); `cd.yml` está obsoleto (Okteto)

## Comandos

En la raíz: `npm install` instala también `api/` y `ui/`; `npm run dev` lanza los dos.

```bash
cd api
npm ci
npm run dev
npm run lint
npm run build
npm run test
```

```bash
cd ui
npm ci
npm run dev
npm run lint
npm run build
npm run test
```

## Reglas

- Es material docente: prima que se entienda. No refactorices ni cambies de librería sin que se pida.
- Los `.env` de este repo están versionados porque son parte del ejercicio: solo pueden llevar valores ficticios. Una credencial real (Atlas, Firebase, tokens) nunca se sube.
- Los tests y scripts de la API escriben en la base de datos configurada: comprueba que apunta a un MongoDB local antes de ejecutarlos.
- Dependencias: usa `npm ci` y sube siempre el `package-lock.json`. Dependabot agrupa las actualizaciones menores y las de seguridad; las mayores se revisan a mano.
- Antes de dar algo por hecho, ejecuta `lint` y `build` donde existan.
