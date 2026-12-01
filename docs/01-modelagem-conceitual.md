# Fase 1: Modelagem do banco (versão final)

Status: **concluída**. Modelo na **3ª Forma Normal (3FN)**.

## Decisões tomadas

| # | Decisão |
|---|---|
| 1 | Produtos, listas de compras e itens pertencem a uma **residência** (cada casa edita os seus, sem afetar as outras) |
| 2 | **Categorias** já vêm de base (as mais populares) e são copiadas para cada residência ao ser criada; cada casa pode editar |
| 3 | Lote consumido por inteiro **não é apagado**: fica com quantidade 0. O alerta de estoque zerado usa a **soma** dos lotes do produto (valor calculado, não é coluna) |
| 4 | **Duplicar lista** cria uma lista nova copiando os itens; listas antigas ficam guardadas, com opção de o usuário excluir |
| 5 | `papel` (dono/membro) já na v1, na tabela `membro` |
| 6 | Chave primária com **ID numérico sequencial** |

## Entidades e colunas

**usuario**: `id` (PK), `nome`, `email` (UNIQUE), `senha_hash`

**residencia**: `id` (PK), `nome`, `data_criacao`

**membro** (tabela do meio, N:N): `usuario_id` (PK, FK), `residencia_id` (PK, FK), `papel`

**categoria**: `id` (PK), `residencia_id` (FK), `nome`

**produto**: `id` (PK), `residencia_id` (FK), `categoria_id` (FK), `nome`, `unidade_medida`

**lote**: `id` (PK), `produto_id` (FK), `quantidade`, `data_entrada`, `data_validade` (opcional), `data_estimada_fim` (opcional, experimental na v1)

**lista_compras**: `id` (PK), `residencia_id` (FK), `nome`, `data_criacao`, `periodo` (opcional: 1, 2 ou 3 semanas, ou mês)

**item_lista** (tabela do meio, N:N): `id` (PK), `lista_id` (FK), `produto_id` (FK), `quantidade`, `comprado`

## Relacionamentos

- usuario N:N residencia (via `membro`)
- residencia 1:N categoria, produto e lista_compras
- categoria 1:N produto
- produto 1:N lote
- lista_compras N:N produto (via `item_lista`)

## Diagrama ER

```mermaid
erDiagram
  USUARIO ||--o{ MEMBRO : participa
  RESIDENCIA ||--o{ MEMBRO : tem
  RESIDENCIA ||--o{ CATEGORIA : possui
  RESIDENCIA ||--o{ PRODUTO : possui
  RESIDENCIA ||--o{ LISTA_COMPRAS : possui
  CATEGORIA ||--o{ PRODUTO : classifica
  PRODUTO ||--o{ LOTE : tem
  LISTA_COMPRAS ||--o{ ITEM_LISTA : contem
  PRODUTO ||--o{ ITEM_LISTA : aparece_em
  USUARIO {
    int id PK
    string nome
    string email UK
    string senha_hash
  }
  RESIDENCIA {
    int id PK
    string nome
    date data_criacao
  }
  MEMBRO {
    int usuario_id PK, FK
    int residencia_id PK, FK
    string papel
  }
  CATEGORIA {
    int id PK
    int residencia_id FK
    string nome
  }
  PRODUTO {
    int id PK
    int residencia_id FK
    int categoria_id FK
    string nome
    string unidade_medida
  }
  LOTE {
    int id PK
    int produto_id FK
    decimal quantidade
    date data_entrada
    date data_validade "opcional"
    date data_estimada_fim "opcional"
  }
  LISTA_COMPRAS {
    int id PK
    int residencia_id FK
    string nome
    date data_criacao
    string periodo "opcional"
  }
  ITEM_LISTA {
    int id PK
    int lista_id FK
    int produto_id FK
    decimal quantidade
    boolean comprado
  }
```

Os tipos do diagrama são provisórios e serão definidos no PostgreSQL na Fase 2.

## Normalização (resumo)

- **1FN**: cada coluna guarda um único valor (itens da lista ficam em `item_lista`, uma linha por item).
- **2FN**: em chaves compostas (`membro`), o `papel` depende do par inteiro.
- **3FN**: nenhum dado se repete por depender de outra coluna comum (ex.: o nome da categoria mora só em `categoria`; o nome do produto só em `produto`).

## Funcionalidades futuras (fora da v1)

- Votação para adicionar/remover membros
- Senha e código enviado por e-mail para confirmar alterações sensíveis
- Mostrar as compras de todos os membros (exige registrar quem comprou)
- Lembrete para verificar certos produtos e decidir se entram na lista
- Opção de adicionar item "na próxima compra" (recompra)
- "Experimentar" um produto novo e decidir depois se fica (ex.: coluna `ativo` no produto)
- Catálogo global de produtos (ex.: por código de barras)
- UUID, caso no futuro existam dados criados offline no celular

## Próximo passo

**Fase 2: implementação em SQL** (criar o banco no PostgreSQL, as tabelas, as constraints e inserir dados de teste).
