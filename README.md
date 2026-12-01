# 🏠 HomeStock

Sistema de gerenciamento doméstico de alimentos, estoque e listas de compras.

Projeto de estudo para aprender backend, SQL e desenvolvimento de sistemas, construído passo a passo.

## Objetivo
- Controlar os alimentos disponíveis em casa
- Acompanhar validade **por lote** (cada compra tem sua própria validade)
- Organizar listas de compras reutilizáveis
- Evitar desperdício

## Stack planejada
| Camada | Tecnologia |
|---|---|
| Frontend | HTML, CSS, JavaScript (PWA, mobile-first) |
| Backend | Python + FastAPI (API REST) |
| Banco de dados | PostgreSQL |

Arquitetura: `Celular/Navegador → Frontend → API REST (FastAPI) → PostgreSQL`

## Estrutura do repositório
```
homestock/
├── docs/        # modelagem, diagramas e anotações
├── database/    # scripts SQL (Fase 2)
├── backend/     # API em Python/FastAPI (Fase 3)
└── frontend/    # interface PWA (Fases 4 e 6)
```

## Fases do projeto
- [x] Fase 1: Modelagem do banco ([ver modelagem](docs/01-modelagem-conceitual.md))
- [ ] Fase 2: Implementação SQL *(próxima)*
- [ ] Fase 3: Backend
- [ ] Fase 4: Frontend
- [ ] Fase 5: Integração
- [ ] Fase 6: PWA
- [ ] Fase 7: Publicação
