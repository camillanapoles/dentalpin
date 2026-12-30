# camillanapoles/dentalpin (Mirror Intermediário)

Este repositório é o fork intermediário de sincronização entre `dentalpin/dentalpin` e `camillanapoles/csapp`:

- A branch `main` permanece como espelho puro e inalterado de `dentalpin/dentalpin:main`.
- A branch órfã `mirror-ops` (default branch) hospeda exclusivamente o workflow `.github/workflows/sync-upstream.yml`, acionado via `workflow_dispatch` pelo gate do `camillanapoles/csapp`.
