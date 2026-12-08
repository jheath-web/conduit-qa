# conduit-qa

A test automation portfolio project built on the [RealWorld](https://docs.realworld.show) "Conduit" app
(a Medium-style blogging platform): a React + TypeScript frontend and an Express + TypeScript + PostgreSQL
backend, containerised and tested at every layer.

## Goals

- Unit and component tests (Jest, React Testing Library, MSW)
- Integration tests against a real PostgreSQL database, with SQL assertions on stored data
- API tests (Playwright)
- End-to-end UI tests (Playwright, page objects)
- Docker Compose for the full stack (postgres + api + web)
- GitHub Actions CI running every layer on each push

## Structure

```
frontend/            React + TypeScript app (forked, see Credits)
backend/             Express + TypeScript + Prisma API (forked, see Credits)
tests/integration/   API + real database, SQL assertions
tests/api/           Playwright API tests against the running stack
tests/e2e/           Playwright UI tests against the running stack
```

## Credits

This project builds on two MIT-licensed open-source RealWorld implementations. Their original
licence files are kept in `frontend/LICENSE` and `backend/LICENSE`.

| Folder | Upstream | Imported at |
|---|---|---|
| `frontend/` | [yurisldk/realworld-react-fsd](https://github.com/yurisldk/realworld-react-fsd) | `969709a379b13935b4e1caae0ad8cad548e5879a` (2026-05-25, v2.1.0) |
| `backend/` | [SeuRonao/realworld-express-prisma](https://github.com/SeuRonao/realworld-express-prisma) | `1f5a21ed6eec656410655cab9d5d3c7148b57a93` (2025-10-31) |

RealWorld spec and project: [realworld-apps/realworld](https://github.com/realworld-apps/realworld).
