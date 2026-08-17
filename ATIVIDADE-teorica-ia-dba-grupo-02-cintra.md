# Atividade Teórica: Usuários Especialistas, IA e Distribuição Segura de Dados

**Aluno(s):** Elias Gomes Rodrigues, Jorge Miguel Rodrigues Crispim, Luiz Victor Colares Fabricio e Nycollas Alberto Bezerra de Menezes Cintra  
**Turma:** Banco de Dados 2026  
**Data:** 17/08/2026  
**Repositório Git:** https://github.com/nycollasalbert/atividade-bd

## Resumo Executivo

Ferramentas de Inteligência Artificial podem ajudar usuários a criar consultas SQL e relatórios com mais rapidez. Porém, uma consulta gerada automaticamente pode conter erros, acessar dados que não deveriam ser exibidos ou consumir muitos recursos do banco.

O grupo considera que o uso de IA pode ser permitido, mas o acesso aos dados deve continuar sendo controlado pelo PostgreSQL. O DBA deve definir permissões, criar `roles` e `views`, acompanhar consultas e manter regras de segurança e backup.

## 1. Desenvolvimento Teórico

### 1.1 O que é o DBA e quais são suas funções?

DBA (*Database Administrator*) é o profissional responsável pela administração do banco de dados. Entre suas funções estão a definição do esquema, o controle de acesso, a criação de regras de integridade, o acompanhamento do desempenho e a realização de backups (SILBERSCHATZ; KORTH; SUDARSHAN, 2020).

No cenário da atividade, essas funções também ajudam a controlar consultas criadas com apoio de IA.

#### Definição do esquema

O DBA organiza tabelas, relacionamentos, tipos de dados, chaves e restrições. Um esquema bem definido facilita a criação de consultas e reduz erros de interpretação.

Também é possível disponibilizar `views` específicas para relatórios, sem dar acesso direto a todas as tabelas do sistema.

#### Estrutura de dados e acesso

O DBA acompanha a forma como os dados são consultados e verifica índices e planos de execução. Isso é importante porque uma consulta gerada por IA pode fazer `JOINs` desnecessários ou percorrer tabelas grandes, prejudicando o desempenho.

#### Autorização de acesso

O PostgreSQL permite controlar permissões com `roles`, `GRANT` e `REVOKE`. Assim, cada usuário recebe apenas os acessos necessários para sua função (POSTGRESQL GLOBAL DEVELOPMENT GROUP, s.d.).

Uma ferramenta de IA não deve usar uma conta administrativa compartilhada. A consulta deve ser executada com as permissões do próprio usuário ou de uma `role` criada para aquele perfil.

#### Regras de integridade

Restrições como `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL` e `CHECK` ajudam a impedir dados inválidos. Essas regras continuam sendo necessárias mesmo quando o comando SQL foi produzido por IA.

#### Backup e recuperação

O DBA também deve manter backups e testar a recuperação dos dados. Caso ocorra uma falha ou alteração indevida, a empresa precisa ter uma forma segura de restaurar as informações (POSTGRESQL GLOBAL DEVELOPMENT GROUP, s.d.).

### 1.2 Perfis de usuários de banco de dados

Os usuários de banco de dados podem ser divididos de acordo com a forma como utilizam o sistema (SILBERSCHATZ; KORTH; SUDARSHAN, 2020).

#### Programadores de aplicações

Criam programas que acessam o banco por meio de APIs, bibliotecas ou comandos SQL incluídos na aplicação. O acesso costuma seguir as regras do sistema desenvolvido.

#### Usuários sofisticados

Interagem diretamente com o banco usando SQL ou ferramentas de análise. Analistas de dados são um exemplo comum. Têm maior liberdade para criar consultas, mas também podem executar comandos pesados ou acessar informações além do necessário se as permissões forem muito amplas.

#### Usuários especialistas

Na literatura de banco de dados, usuários especialistas são usuários que desenvolvem ou utilizam aplicações específicas para necessidades que não se encaixam em sistemas tradicionais, como ferramentas científicas, sistemas de conhecimento ou outras aplicações especializadas.

Na situação apresentada pela atividade, esses usuários também utilizam assistentes de IA para gerar consultas e relatórios. Isso merece atenção porque essas ferramentas podem criar SQL incorreto ou solicitar dados desnecessários. O cenário também apresenta características dos usuários sofisticados, pois existe geração e execução de consultas complexas.

#### Usuários navegantes

Usam telas, menus e formulários já preparados pelo sistema. Normalmente não escrevem SQL diretamente e possuem menos liberdade para criar consultas próprias.

### 1.3 Riscos do uso de IA por usuários especialistas

O uso de IA para gerar SQL pode trazer alguns riscos importantes. O NIST recomenda que riscos de sistemas de IA generativa sejam identificados e acompanhados durante seu uso (NIST, 2024).

#### 1. Consultas incorretas

A consulta pode estar correta na sintaxe e ainda apresentar um erro de lógica. Por exemplo, um `JOIN` feito de forma errada pode duplicar valores em um relatório de vendas.

**Impacto:** decisões podem ser tomadas com base em resultados incorretos.

#### 2. Exposição de dados pessoais

Uma consulta pode retornar CPF, endereço, telefone ou outras informações que não são necessárias para o relatório.

**Impacto:** aumenta o risco de acesso indevido e de descumprimento da LGPD.

#### 3. Consultas muito pesadas

A IA pode gerar consultas com vários `JOINs`, ordenações ou agregações sobre tabelas grandes.

**Impacto:** maior uso de CPU, memória e disco, deixando o sistema lento para outros usuários.

#### 4. Vazamento por prompts

Um usuário pode copiar dados reais de clientes e enviá-los para uma ferramenta externa de IA.

**Impacto:** a empresa perde parte do controle sobre essas informações e pode expor dados pessoais ou internos.

#### 5. Uso de privilégios excessivos

Se a ferramenta usar uma conta com permissões administrativas, uma consulta poderá acessar informações que o usuário normalmente não deveria visualizar.

**Impacto:** quebra do controle de acesso e maior possibilidade de uso indevido dos dados.

### 1.4 Distribuição segura de dados

A distribuição dos dados deve considerar a função de cada usuário e a necessidade real de acesso.

#### Menor privilégio

Cada usuário deve receber somente as permissões necessárias. Um analista de vendas, por exemplo, pode precisar consultar clientes e vendas, mas não precisa alterar esses registros ou acessar dados de outros setores.

#### Views

Uma `view` permite apresentar somente as colunas ou registros necessários. Isso ajuda a esconder informações sensíveis e também simplifica as consultas feitas pelos usuários (POSTGRESQL GLOBAL DEVELOPMENT GROUP, s.d.).

Quando a restrição de linhas precisa ser aplicada diretamente na tabela, o PostgreSQL também possui *Row-Level Security* (RLS). Esse recurso deve ser configurado com cuidado e não deve depender de contas com privilégios que possam ignorar a política.

#### Roles por perfil

As permissões podem ser agrupadas em `roles`, como:

- `role_analista_vendas`;
- `role_financeiro`;
- `role_auditoria`.

Isso facilita a administração e evita que cada usuário receba permissões diferentes sem necessidade.

#### Controle de execução e concorrência

O parâmetro `statement_timeout` pode cancelar consultas que ultrapassam um tempo definido. Também é possível limitar conexões de determinados usuários. Essas medidas ajudam quando uma consulta gerada automaticamente consome recursos por tempo excessivo (POSTGRESQL GLOBAL DEVELOPMENT GROUP, s.d.).

#### Auditoria e logs

O DBA deve conseguir identificar quem executou uma consulta, quando ela foi executada, qual comando foi enviado e se ocorreu erro. Os logs e as estatísticas do PostgreSQL ajudam nesse acompanhamento.

Também é importante evitar que os próprios logs armazenem dados pessoais sem necessidade.

#### LGPD

A LGPD apresenta princípios como necessidade, segurança, prevenção e responsabilização. O acesso aos dados deve ser limitado à finalidade necessária, e a organização deve adotar medidas para evitar acessos não autorizados (BRASIL, 2018).

No uso de IA, isso significa não enviar ou liberar todos os dados apenas porque uma ferramenta consegue processá-los.

### 1.5 Atuação do DBA no cenário de IA

O DBA não precisa aprovar manualmente toda consulta criada por IA. Isso seria difícil de manter em um ambiente com muitos usuários. O mais adequado é criar regras que limitem o que cada pessoa pode fazer e acompanhar situações fora do normal.

Nesse contexto, o DBA deve:

- manter esquemas e restrições de integridade;
- revisar permissões e `roles`;
- evitar contas administrativas compartilhadas;
- acompanhar consultas lentas ou incomuns;
- configurar limites de execução quando necessário;
- orientar os usuários sobre o envio de dados para ferramentas externas;
- manter backups, índices e estatísticas do banco.

### 1.6 Análise crítica: qual é a melhor abordagem?

O grupo considera que a IA pode ser usada como apoio para criar consultas, desde que as permissões sejam definidas pelo banco de dados.

A melhor abordagem é combinar identificação individual do usuário, menor privilégio, `views`, `roles`, limites de execução e registros de auditoria. Assim, mesmo que a IA gere uma consulta errada, ela continua limitada ao acesso permitido para aquele usuário.

Também é importante evitar o envio de dados pessoais para serviços externos sem autorização. Com esses controles, a empresa pode usar IA sem liberar acesso irrestrito ao banco.

## 2. Exemplos e Casos

### 2.1 Exemplo de view `clientes_visiveis`

Considere a tabela:

```sql
CREATE TABLE clientes (
    id_cliente BIGSERIAL PRIMARY KEY,
    nome       VARCHAR(120) NOT NULL,
    cpf        VARCHAR(14) NOT NULL,
    endereco   TEXT,
    telefone   VARCHAR(20),
    cidade     VARCHAR(100),
    segmento   VARCHAR(50)
);
```

Um analista de vendas não precisa consultar CPF, endereço ou telefone. O DBA pode criar uma `view` com apenas os dados necessários:

```sql
CREATE VIEW clientes_visiveis AS
SELECT id_cliente, nome, cidade, segmento
FROM clientes;
```

Assim, o relatório pode usar `clientes_visiveis` em vez da tabela completa.

### 2.2 Exemplo de role e permissões

Primeiro, cria-se uma `role` para o perfil de vendas:

```sql
CREATE ROLE role_analista_vendas NOLOGIN;
GRANT SELECT ON clientes_visiveis TO role_analista_vendas;
REVOKE ALL ON clientes FROM role_analista_vendas;
```

Depois, um usuário pode receber essa `role`:

```sql
CREATE ROLE especialista_ia LOGIN PASSWORD 'senha_de_exemplo';
GRANT role_analista_vendas TO especialista_ia;
```

Também pode ser aplicado um limite para o tempo das consultas:

```sql
ALTER ROLE especialista_ia
SET statement_timeout = '10s';
```

A senha acima é apenas ilustrativa. Senhas reais não devem ser colocadas em repositórios Git.

### 2.3 Exemplo simples de RLS

Se analistas da região Norte só puderem consultar vendas da própria região, primeiro pode ser criada a `role` usada pela política:

```sql
CREATE ROLE role_analista_norte NOLOGIN;

ALTER TABLE vendas ENABLE ROW LEVEL SECURITY;

CREATE POLICY vendas_regiao_norte
ON vendas
FOR SELECT
TO role_analista_norte
USING (regiao = 'NORTE');
```

Nesse caso, o filtro é aplicado pelo PostgreSQL mesmo que a consulta não inclua `WHERE regiao = 'NORTE'`.

### 2.4 Caso prático: sistema de vendas

Uma empresa possui dados de clientes, produtos e vendas. Os analistas utilizam um assistente de IA para pedir relatórios em linguagem natural.

Um usuário solicita os dez clientes que mais compraram no último trimestre. A IA gera o SQL, mas a conexão utilizada possui apenas a `role_analista_vendas`. Por isso, a consulta pode acessar a `view` autorizada, mas não pode consultar CPF ou endereço diretamente.

Se a consulta ultrapassar o tempo definido, o `statement_timeout` poderá cancelá-la. Depois, o DBA pode analisar o problema pelos registros do banco.

## 3. Referências

BRASIL. **Lei nº 13.709, de 14 de agosto de 2018: Lei Geral de Proteção de Dados Pessoais (LGPD)**. Brasília, DF: Presidência da República, 2018. Disponível em: <https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm>. Acesso em: 17 ago. 2026.

NATIONAL INSTITUTE OF STANDARDS AND TECHNOLOGY (NIST). **Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile: NIST AI 600-1**. Gaithersburg: NIST, 2024. Disponível em: <https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence>. Acesso em: 17 ago. 2026.

POSTGRESQL GLOBAL DEVELOPMENT GROUP. **PostgreSQL 18 Documentation: Database Roles and Privileges**. Disponível em: <https://www.postgresql.org/docs/18/user-manag.html> e <https://www.postgresql.org/docs/18/ddl-priv.html>. Acesso em: 17 ago. 2026.

POSTGRESQL GLOBAL DEVELOPMENT GROUP. **PostgreSQL 18 Documentation: CREATE VIEW**. Disponível em: <https://www.postgresql.org/docs/18/sql-createview.html>. Acesso em: 17 ago. 2026.

POSTGRESQL GLOBAL DEVELOPMENT GROUP. **PostgreSQL 18 Documentation: Row Security Policies**. Disponível em: <https://www.postgresql.org/docs/18/ddl-rowsecurity.html>. Acesso em: 17 ago. 2026.

POSTGRESQL GLOBAL DEVELOPMENT GROUP. **PostgreSQL 18 Documentation: Client Connection Defaults (`statement_timeout`)**. Disponível em: <https://www.postgresql.org/docs/18/runtime-config-client.html>. Acesso em: 17 ago. 2026.

POSTGRESQL GLOBAL DEVELOPMENT GROUP. **PostgreSQL 18 Documentation: Error Reporting and Logging**. Disponível em: <https://www.postgresql.org/docs/18/runtime-config-logging.html>. Acesso em: 17 ago. 2026.

POSTGRESQL GLOBAL DEVELOPMENT GROUP. **PostgreSQL 18 Documentation: Backup and Restore**. Disponível em: <https://www.postgresql.org/docs/18/backup.html>. Acesso em: 17 ago. 2026.

SILBERSCHATZ, Abraham; KORTH, Henry F.; SUDARSHAN, S. **Database System Concepts**. 7. ed. New York: McGraw-Hill, 2020. ISBN 9781260084504.

## 4. Conclusões

O uso de IA facilita a criação de consultas, mas não elimina a necessidade de controle dentro do banco. Uma consulta pode apresentar erros, expor informações pessoais ou consumir recursos em excesso.

O DBA continua sendo responsável por permissões, integridade, desempenho, auditoria e backups. O grupo conclui que o uso de IA é aceitável quando cada usuário possui acesso limitado ao necessário e quando o PostgreSQL continua aplicando as regras de segurança.

## Link do Repositório Git

https://github.com/nycollasalbert/atividade-bd
