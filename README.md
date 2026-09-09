# Usuários Especialistas, IA e Distribuição Segura de Dados

> Como usar Inteligência Artificial para gerar consultas SQL sem abrir mão da segurança, governança e disponibilidade no PostgreSQL.

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/docs/18/)
[![LGPD](https://img.shields.io/badge/conformidade-LGPD-green)](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm)
[![Mermaid](https://img.shields.io/badge/diagramas-Mermaid-FF3670?logo=mermaid&logoColor=white)](https://mermaid.js.org/)

## Sobre o trabalho

Ferramentas de IA ajudam usuários especialistas a transformar pedidos em linguagem natural em consultas SQL e relatórios. Essa facilidade também introduz riscos: SQL logicamente incorreto, exposição de dados pessoais, consultas pesadas, vazamento por prompts e uso de privilégios excessivos.

A proposta deste trabalho é manter o **PostgreSQL como última barreira de controle**. A IA pode sugerir a consulta, mas o banco decide quais dados cada identidade pode acessar, por quanto tempo a operação pode executar e quais eventos devem ser registrados.

```mermaid
flowchart LR
    U["Usuário especialista"] -->|"pedido em linguagem natural"| IA["Assistente de IA"]
    IA -->|"gera SQL"| C{"Controles do PostgreSQL"}
    C --> R["Roles e privilégios"]
    C --> V["Views autorizadas"]
    C --> L["RLS por linha"]
    C --> T["statement_timeout"]
    R --> DB[("Dados permitidos")]
    V --> DB
    L --> DB
    T --> DB
    DB -->|"resultado limitado"| U
    C -.-> A["Logs e auditoria"]

    classDef person fill:#ede9fe,stroke:#6d28d9,color:#2e1065
    classDef ai fill:#fce7f3,stroke:#db2777,color:#831843
    classDef control fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef data fill:#dcfce7,stroke:#16a34a,color:#14532d
    class U person
    class IA ai
    class C,R,V,L,T,A control
    class DB data
```

## Papel do DBA

DBA (*Database Administrator*) continua responsável pela administração e proteção do banco, mesmo quando consultas são produzidas por IA.

| Responsabilidade | Aplicação no cenário com IA |
|---|---|
| Esquema e integridade | Define tabelas, relacionamentos, tipos, chaves e restrições |
| Controle de acesso | Aplica menor privilégio com `roles`, `GRANT` e `REVOKE` |
| Distribuição segura | Expõe somente colunas e linhas necessárias por `views` e RLS |
| Desempenho | Revisa índices, planos de execução e consultas lentas |
| Disponibilidade | Limita operações com `statement_timeout` e controle de conexões |
| Auditoria | Registra autoria, horário, comando e erros relevantes |
| Continuidade | Mantém backups e testa recuperação dos dados |

## Perfis de usuários

- **Programadores de aplicações:** acessam o banco por APIs, bibliotecas ou SQL incorporado à aplicação.
- **Usuários sofisticados:** usam SQL e ferramentas analíticas diretamente.
- **Usuários especialistas:** trabalham com aplicações específicas e, neste cenário, assistentes de IA para consultas complexas.
- **Usuários navegantes:** utilizam telas, menus e formulários previamente definidos.

## Riscos e respostas

```mermaid
flowchart TB
    A["Uso de IA para gerar SQL"]
    A --> R1["Consulta incorreta"]
    A --> R2["Exposição de dados pessoais"]
    A --> R3["Consulta pesada"]
    A --> R4["Vazamento por prompt"]
    A --> R5["Privilégios excessivos"]

    R1 --> C1["Revisão, esquema e integridade"]
    R2 --> C2["Views, RLS e menor privilégio"]
    R3 --> C3["Índices, monitoramento e timeout"]
    R4 --> C4["Política de uso e dados anonimizados"]
    R5 --> C5["Identidade individual e roles"]

    classDef risk fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef answer fill:#dcfce7,stroke:#16a34a,color:#14532d
    class R1,R2,R3,R4,R5 risk
    class C1,C2,C3,C4,C5 answer
```

## Segurança em camadas

```mermaid
flowchart TD
    P1["1. Identidade individual"] --> P2["2. Role por perfil"]
    P2 --> P3["3. Menor privilégio"]
    P3 --> P4["4. Views e RLS"]
    P4 --> P5["5. Limites de execução"]
    P5 --> P6["6. Logs e auditoria"]
    P6 --> P7["7. Backup e recuperação"]

    classDef layer fill:#eff6ff,stroke:#1d4ed8,color:#1e3a8a
    class P1,P2,P3,P4,P5,P6,P7 layer
```

Essa estratégia segue princípios da LGPD, como necessidade, segurança, prevenção e responsabilização. Dados pessoais não devem ser enviados a serviços externos sem autorização.

## Exemplo prático

Num sistema de vendas, analista pede à IA os dez clientes que mais compraram no último trimestre. Consulta roda com `role_analista_vendas`, que acessa somente uma `view` sem CPF, endereço ou telefone.

```sql
CREATE VIEW clientes_visiveis AS
SELECT id_cliente, nome, cidade, segmento
FROM clientes;

CREATE ROLE role_analista_vendas NOLOGIN;
GRANT SELECT ON clientes_visiveis TO role_analista_vendas;
REVOKE ALL ON clientes FROM role_analista_vendas;

ALTER ROLE especialista_ia
SET statement_timeout = '10s';
```

Para restrição por região, RLS aplica filtro mesmo quando SQL gerado não contém condição esperada:

```sql
ALTER TABLE vendas ENABLE ROW LEVEL SECURITY;

CREATE POLICY vendas_regiao_norte
ON vendas
FOR SELECT
TO role_analista_norte
USING (regiao = 'NORTE');
```

> Senhas reais nunca devem ser armazenadas no repositório.

## Conclusão

IA acelera criação de consultas, mas não substitui governança. Uso seguro depende de identidade individual, permissões mínimas, exposição seletiva dos dados, limites de execução, auditoria e recuperação. DBA define essas barreiras; PostgreSQL garante sua aplicação durante cada consulta.

## Trabalho completo

Detalhes teóricos, exemplos SQL e referências bibliográficas estão em [`ATIVIDADE-teorica-ia-dba-grupo-02-cintra.md`](./ATIVIDADE-teorica-ia-dba-grupo-02-cintra.md).

## Autores

- Elias Gomes Rodrigues
- Jorge Miguel Rodrigues Crispim
- Luiz Victor Colares Fabricio
- Nycollas Alberto Bezerra de Menezes Cintra

**Turma:** Banco de Dados 2026  
**Data:** 17/08/2026

## Referências principais

- [Lei Geral de Proteção de Dados Pessoais — LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm)
- [NIST AI Risk Management Framework — Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)
- [PostgreSQL 18 — Roles and Privileges](https://www.postgresql.org/docs/18/user-manag.html)
- [PostgreSQL 18 — Row Security Policies](https://www.postgresql.org/docs/18/ddl-rowsecurity.html)
- SILBERSCHATZ, Abraham; KORTH, Henry F.; SUDARSHAN, S. *Database System Concepts*. 7. ed. McGraw-Hill, 2020.
