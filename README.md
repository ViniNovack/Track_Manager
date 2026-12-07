# 🛫 Track Manager

> *"Todo voo que decola começa com um dado no lugar certo."*

<p align="center">
  <a href="https://youtu.be/SHNs-UjQ6VQ">
    <img src="https://img.youtube.com/vi/SHNs-UjQ6VQ/maxresdefault.jpg" alt="Assista à demonstração do Track Manager no YouTube" width="100%"/>
  </a>
  <br/>
  <a href="https://youtu.be/SHNs-UjQ6VQ">▶️ <b>Assista à demonstração do projeto</b></a>
</p>

Um **banco de dados relacional completo para gerenciar a infraestrutura e as operações de um aeroporto**, inspirado no Aeroporto Internacional Afonso Pena, em Curitiba. O projeto percorre todo o ciclo de vida de um banco, da modelagem conceitual e lógica até a implementação em **MySQL**, passando por dados de teste, views, consultas analíticas, transações, controle de acesso, política de backup e otimização com índices.

---

## 🗂️ Sumário

- [🎯 Visão Geral](#-visão-geral)
- [📊 O Projeto em Números](#-o-projeto-em-números)
- [🛠️ Tecnologias Utilizadas](#️-tecnologias-utilizadas)
- [🧭 Modelagem Conceitual e Lógica](#-modelagem-conceitual-e-lógica)
- [🧱 As 20 Tabelas](#-as-20-tabelas)
- [🧬 Conceitos de Modelagem Aplicados](#-conceitos-de-modelagem-aplicados)
- [🧪 Dados de Teste](#-dados-de-teste)
- [🔭 Views](#-views)
- [🔍 Consultas](#-consultas)
- [✏️ Updates e Delete](#️-updates-e-delete)
- [🔁 Transações (Commit e Rollback)](#-transações-commit-e-rollback)
- [🔐 Usuários e Controle de Acesso](#-usuários-e-controle-de-acesso)
- [💾 Backup e Log](#-backup-e-log)
- [⚡ Otimização com EXPLAIN e Índices](#-otimização-com-explain-e-índices)
- [📁 Estrutura do Repositório](#-estrutura-do-repositório)
- [▶️ Como Executar](#️-como-executar)
- [📈 Evolução do Projeto](#-evolução-do-projeto)
- [👥 Autores](#-autores)

---

## 🎯 Visão Geral

Em vez de seguir cenários mais convencionais, como lojas ou bibliotecas, a equipe escolheu um problema mais complexo e desafiador, a operação de um aeroporto. O banco `gerenciador_de_pista_aeroporto` representa pistas, pistas de táxi, hangares, portões e áreas de manobra, além de aeronaves, companhias, funcionários, terceiros, operações de rota e de solo, manutenções, incidentes e solicitações. Um dos pontos mais interessantes do trabalho foi perceber como um problema do mundo real pode exigir uma estrutura de dados bastante ampla, com muitos relacionamentos entre entidades.

O projeto foi desenvolvido na **PUCPR** como trabalho acadêmico, e cada script do repositório corresponde a uma etapa do ciclo de vida de um banco de dados, o que permite acompanhar a evolução do raciocínio do esquema até a administração e a otimização.

---

## 📊 O Projeto em Números

| 📦 Item | 🔢 Quantidade |
|---|---|
| Tabelas | 20 |
| Views | 5 de consulta e 4 de controle de acesso |
| Registros fictícios de teste | 500 |
| Consultas SQL | 30 (10 com JOIN, 5 com GROUP BY e HAVING, 10 relatórios e 5 subqueries) |
| Perfis de acesso | 3 usuários com permissões distintas |
| Scripts SQL | 9 |
| Commits | 67 |

---

## 🛠️ Tecnologias Utilizadas

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=for-the-badge&logo=databricks&logoColor=white)
![MySQL Workbench](https://img.shields.io/badge/MySQL_Workbench-00758F?style=for-the-badge&logo=mysql&logoColor=white)
![draw.io](https://img.shields.io/badge/draw.io-F08705?style=for-the-badge&logo=diagramsdotnet&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 🧭 Modelagem Conceitual e Lógica

A modelagem foi feita no **draw.io** e está versionada no arquivo `Modelo/Modelos_Conceitual_Logico.xml`, que reúne duas páginas, o **Modelo Conceitual** e o **Modelo Lógico**. O modelo lógico também foi exportado como imagem, e o histórico do repositório mostra que ele foi atualizado para corresponder ao modelo físico implementado no MySQL.

![Modelo Lógico do banco de dados do aeroporto](Modelo/Modelo_logico.png)

---

## 🧱 As 20 Tabelas

As tabelas se organizam em quatro grandes grupos, e cada um deles responde a uma pergunta diferente sobre o aeroporto.

### 🏗️ Infraestrutura física (onde as coisas acontecem)

| 📋 Tabela | 📖 Descrição |
|---|---|
| `Infraestrutura` | Supertipo de todo ponto físico, com localização única, dimensões e as flags `ocupado` e `em_manutencao` |
| `Hangar` | Capacidade em aeronaves, tipo (armazenamento, carga, misto, manutenção) e área |
| `Area_de_Manobra` | Designação, categoria ICAO e elevação |
| `Pista` | Peso máximo suportado e iluminação de aproximação |
| `Pista_de_Taxi` | Designação, sentido de tráfego e velocidade máxima |
| `Portao` | Número único, tipo de embarque e terminal |

### ✈️ Aeronaves e operações (o que acontece)

| 📋 Tabela | 📖 Descrição |
|---|---|
| `companhia` | Nome, CNPJ único, status, país e domínio único |
| `aeronave` | Código único, tipo, capacidade de passageiros e de carga, licenciamento e status |
| `Operacao_de_Rota` | O voo em si, com origem, destino, janela de tempo e objetivo |
| `Operacao_de_Solo` | Cada movimentação da aeronave dentro do aeroporto, encadeada pela coluna `proxima_operacao` |

### 👥 Pessoas (quem faz acontecer)

| 📋 Tabela | 📖 Descrição |
|---|---|
| `usuario` | Supertipo de pessoa, com CPF e e-mail únicos |
| `setor` | Setores do aeroporto e suas funções |
| `funcionario` | Subtipo de usuário, com matrícula única, cargo, admissão e status |
| `terceiro` | Subtipo de usuário vinculado a uma companhia |
| `operacoes_rota_funcionario` | Associativa que liga funcionários às operações de rota |

### 🧾 Gestão e ocorrências (o que precisa ser controlado)

| 📋 Tabela | 📖 Descrição |
|---|---|
| `Manutencao_Infraestrutura` | Ordens de manutenção com início, previsão de término, término real e status |
| `Incidente_Operacional` | Ocorrências com tipo, gravidade, descrição e status, ligadas a uma rota e a uma infraestrutura |
| `Tipo_Solicitacao` | Catálogo dos tipos de solicitação |
| `solicitacao` | Pedidos feitos por funcionários sobre aeronaves, com prazo e datas de análise e decisão |
| `terceiros_solicitacoes` | Associativa que liga terceiros às solicitações |

---

## 🧬 Conceitos de Modelagem Aplicados

### 🌳 Generalização e especialização

A infraestrutura do aeroporto é um caso clássico de especialização. Todo ponto físico é uma `Infraestrutura`, mas pode ser um hangar, um portão ou uma área de manobra, e a área de manobra ainda se especializa em pista ou pista de táxi. O mesmo raciocínio vale para `usuario`, que se especializa em `funcionario` ou `terceiro`. No modelo físico, cada subtipo ganhou sua própria tabela, e a **chave primária do subtipo é também chave estrangeira do supertipo**, o que garante que não exista um hangar sem a infraestrutura correspondente.

```sql
create table Infraestrutura(
    id_infraestrutura int primary key auto_increment,
    localizacao varchar(100) UNIQUE,
    ocupado boolean NOT NULL DEFAULT FALSE,
    em_manutencao boolean NOT NULL DEFAULT FALSE,
    largura decimal(6,2),
    comprimento decimal(6,2)
);

create table Hangar(
    id_hangar int primary key,   -- mesma chave do supertipo
    capacidade int,
    tipo varchar(30),
    area decimal(8,2),
    foreign key(id_hangar) references Infraestrutura(id_infraestrutura)
);
```

### 🔗 Relacionamentos muitos para muitos

Duas relações N:N foram resolvidas com **tabelas associativas de chave primária composta**. Um funcionário pode participar de várias operações de rota e cada rota envolve vários funcionários, e o mesmo ocorre entre terceiros e solicitações.

```sql
create table operacoes_rota_funcionario(
    id_operacao_rota int,
    id_funcionario int,
    primary key(id_operacao_rota, id_funcionario),
    foreign key(id_operacao_rota) references operacao_de_rota(id_operacao_rota),
    foreign key(id_funcionario) references funcionario(id_funcionario)
);
```

### 🔄 Autorrelacionamento

As movimentações de solo de uma aeronave formam uma sequência (portão, área de manobra, outra área, pista de decolagem). Para representar essa ordem, `Operacao_de_Solo` aponta para ela mesma por meio da coluna `proxima_operacao`, criando uma lista encadeada dentro do banco.

```sql
create table Operacao_de_Solo(
    id_operacao_solo int primary key auto_increment,
    id_operacao_rota int UNIQUE,
    id_infraestrutura int,
    proxima_operacao int,        -- aponta para a própria tabela
    origem varchar(50),
    destino varchar(50),
    data_inicio datetime,
    data_termino datetime,
    foreign key(id_operacao_rota) references Operacao_de_Rota(id_operacao_rota),
    foreign key(id_infraestrutura) references Infraestrutura(id_infraestrutura),
    foreign key(proxima_operacao) references Operacao_de_Solo(id_operacao_solo)
);
```

### 🛡️ Restrições de integridade

O esquema usa `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE` (CNPJ, domínio, CPF, e-mail, matrícula, número do portão, localização e identificação de terceiro), `NOT NULL` e valores padrão (`DEFAULT FALSE` para ocupação e manutenção, `DEFAULT 'Em andamento'` para o status de manutenção, `DEFAULT (current_timestamp())` para a data da solicitação). Os tipos também foram escolhidos com critério, como `CHAR(14)` para o CNPJ, `CHAR(11)` para o CPF, `DECIMAL` para dimensões e pesos e `VARCHAR(255)` para a senha, já pensando em armazenar um hash.

---

## 🧪 Dados de Teste

O script `inserts.sql` popula o banco com **500 registros fictícios**, no mínimo 20 por tabela, e a distribuição respeita a especialização da infraestrutura.

| 🧩 Grupo | 🆔 Faixa de IDs em `Infraestrutura` | 🔢 Quantidade |
|---|---|---|
| Hangares | 1 a 20 | 20 |
| Pistas de táxi | 21 a 40 | 20 |
| Pistas | 41 a 60 | 20 |
| Portões | 61 a 80 | 20 |

Os 40 usuários se dividem em 20 funcionários (IDs 1 a 20) e 20 terceiros (IDs 21 a 40). As operações de rota cobrem o período de **07/01/2026 a 14/02/2026**, e os dados incluem 20 companhias de diferentes países e status (ativa, em análise e suspensa), dez modelos de aeronave, de Cessna Caravan a Boeing 787, e incidentes de gravidade baixa a crítica.

---

## 🔭 Views

O script `Views.sql` cria cinco views voltadas a relatórios operacionais, cada uma com sua utilidade documentada nos comentários.

| 👁️ View | 🎯 Utilidade |
|---|---|
| `vw_aeronave_em_operacao` | Aeronaves com operação de rota em andamento e a companhia responsável |
| `vw_infraestruturas_indisponiveis` | Estruturas ocupadas ou em manutenção, com o tipo e a descrição do serviço |
| `vw_operacoes_de_rota_diarias` | Movimentação diária de voos, com aeronave, companhia e objetivo |
| `vw_frota_por_companhia` | Quantidade de aeronaves e capacidade total de passageiros e carga por companhia e tipo |
| `vw_historico_incidentes_operacionais` | Histórico de incidentes com a rota, a aeronave e o local da ocorrência |

Uma técnica recorrente nas views e nas consultas é descobrir **qual é o subtipo de uma infraestrutura** combinando `LEFT JOIN` em cada tabela de especialização com um `CASE`. Como cada ponto físico existe em exatamente uma tabela de subtipo, apenas um dos `JOIN` encontra correspondência.

```sql
SELECT i.id_infraestrutura, i.localizacao,
    CASE
        WHEN h.id_hangar IS NOT NULL        THEN 'Hangar'
        WHEN p.id_portao IS NOT NULL        THEN 'Portao'
        WHEN pi.id_pista IS NOT NULL        THEN 'Pista'
        WHEN pt.id_pista_taxi IS NOT NULL   THEN 'Pista de Taxi'
        WHEN am.id_area_manobra IS NOT NULL THEN 'Area de Manobra'
    END AS tipo_infraestrutura
FROM infraestrutura AS i
LEFT JOIN hangar AS h           ON h.id_hangar = i.id_infraestrutura
LEFT JOIN portao AS p           ON p.id_portao = i.id_infraestrutura
LEFT JOIN area_de_manobra AS am ON am.id_area_manobra = i.id_infraestrutura
LEFT JOIN pista AS pi           ON pi.id_pista = am.id_area_manobra
LEFT JOIN pista_de_taxi AS pt   ON pt.id_pista_taxi = am.id_area_manobra;
```

A view `vw_infraestruturas_indisponiveis` ainda une, por `GROUP_CONCAT`, todas as manutenções em andamento de um mesmo ponto em uma única linha.

> ⚠️ **Ponto de atenção.** A view `vw_aeronave_em_operacao` filtra por `NOW()`, ou seja, depende da data do sistema. Como os dados de teste vão de janeiro a fevereiro de 2026, ela só retorna linhas quando a data do servidor está nesse intervalo ou quando novas rotas em andamento são inseridas.

---

## 🔍 Consultas

O arquivo `selects.sql` reúne **30 consultas** organizadas em quatro blocos, e todas executam sem erro sobre os dados de teste.

| 📚 Bloco | 🔢 Qtd. | 🧠 O que pratica |
|---|---|---|
| JOIN | 10 | Junção de várias tabelas, `LEFT JOIN` para achar ausências (aeronaves sem rota) e autojunção das operações de solo |
| GROUP BY com HAVING | 5 | Agregações filtradas, como companhias com mais de três aeronaves e origens com alto tráfego |
| Relatórios exigidos | 10 | Operações por companhia, trechos sequenciais, ocupação de infraestrutura, tempo médio de análise e relatório operacional diário |
| Subqueries | 5 | `EXISTS`, `NOT IN`, comparação com a média e subquery em `FROM` |

Os dois exemplos a seguir mostram a autojunção que percorre a lista encadeada de operações de solo e uma subquery escalar que compara cada aeronave com a média da frota.

```sql
-- Sequência de operações de solo encadeadas
SELECT atual.id_operacao_solo AS operacao_atual,
       atual.origem  AS origem_atual,
       atual.destino AS destino_atual,
       prox.id_operacao_solo AS operacao_seguinte
FROM operacao_de_solo atual
JOIN operacao_de_solo prox ON prox.id_operacao_solo = atual.proxima_operacao;

-- Aeronaves com capacidade maior que a média da frota
SELECT a.id_aeronave, a.codigo AS prefixo, a.tipo_aeronave, a.capacidade_passageiros
FROM aeronave a
WHERE a.capacidade_passageiros > (
    SELECT AVG(capacidade_passageiros)
    FROM aeronave
    WHERE capacidade_passageiros > 0
)
ORDER BY a.capacidade_passageiros DESC;
```

---

## ✏️ Updates e Delete

O script `Updates_Delete.sql` traz três `UPDATE` e um `DELETE`, cada um acompanhado da justificativa de negócio em comentário. Os cenários são a reativação de uma companhia depois da quitação de taxas, a liberação de um ponto de infraestrutura depois de uma decolagem, a aprovação de uma solicitação pela supervisão e a remoção de uma ordem de manutenção cancelada antes de começar.

---

## 🔁 Transações (Commit e Rollback)

O arquivo `Commit_Rollback.sql` demonstra a **atomicidade** das transações com um cenário realista. Registrar um voo de Curitiba para São Paulo exige também registrar as movimentações que a aeronave faz dentro do aeroporto antes de decolar, e esse conjunto precisa ser gravado por inteiro ou não ser gravado.

**Commit.** A transação cria a operação de rota 21 (aeronave 12, da companhia Global Wings) e as três operações de solo encadeadas, do Portão G01 até a pista de decolagem, além do vínculo do funcionário. Como todas as peças estão presentes, a transação termina em `COMMIT`.

```sql
START TRANSACTION;

INSERT INTO Operacao_de_Rota (...) VALUES (21, 12, 'Curitiba', 'Sao Paulo', ...);
INSERT INTO Operacao_de_Solo (...) VALUES (23, 21, 42, NULL, 'Area de manobra AM22', 'Pista de decolagem', ...);
INSERT INTO Operacao_de_Solo (...) VALUES (22, 21, 41, 23, 'Area de manobra AM21', 'Area de manobra AM22', ...);
INSERT INTO Operacao_de_Solo (...) VALUES (21, 21, 61, 22, 'Portao G01', 'Area de manobra AM21', ...);
INSERT INTO operacoes_rota_funcionario (...) VALUES (21, 12);

COMMIT;
```

Note que as operações de solo são inseridas **de trás para frente** (23, 22 e 21), porque cada uma referencia a próxima por chave estrangeira e a referenciada precisa existir antes.

**Rollback.** No segundo cenário, apenas a última movimentação (da área AM22 até a pista) é cadastrada, sem o trecho anterior que explicaria como a aeronave chegou ali. O histórico ficaria incompleto, então a transação é desfeita com `ROLLBACK` e nada é gravado. O raciocínio por trás disso é uma **regra de integridade operacional**, segundo a qual uma rota só deve ser considerada completa quando todas as movimentações de solo obrigatórias estiverem registradas e corretamente relacionadas a ela.

> ⚠️ **Ponto de atenção.** Na versão atual do `creats.sql`, a coluna `id_operacao_rota` de `Operacao_de_Solo` está declarada como `UNIQUE`, o que limita cada rota a uma única operação de solo. Para registrar a cadeia de três movimentações do cenário de commit, essa restrição precisa ser removida, mantendo apenas a chave estrangeira. Além disso, os dois blocos reutilizam os mesmos identificadores, então cada um deve ser executado a partir do banco recém-populado.

---

## 🔐 Usuários e Controle de Acesso

O script `Usuarios_Acessos.sql` aplica o **princípio do menor privilégio** com três perfis, cada um enxergando apenas o que precisa para trabalhar.

| 👤 Usuário | 🧑‍💼 Papel | 🔑 Permissões |
|---|---|---|
| `chafe_de_manutencao` | Chefe de manutenção | Leitura das tabelas de infraestrutura e acesso total a `manutencao_infraestrutura` e `incidente_operacional` |
| `chefe_de_operacoes` | Chefe de operações | Acesso total a `operacao_de_rota` e `operacao_de_solo` e apenas leitura em `incidente_operacional`, depois de um `REVOKE` |
| `gerente_atlas_aviation` | Gerente de uma companhia | Acesso somente a views filtradas, com foco nos dados da companhia Atlas Aviation (id 7) |

### 🎭 Views como camada de segurança

O perfil do gerente é o mais interessante. Ele não tem permissão em nenhuma tabela, apenas em **views que já filtram os dados da própria companhia**, e todas usam `WITH CHECK OPTION`, que impede inserir ou alterar uma linha fora do filtro da view.

```sql
CREATE USER 'gerente_atlas_aviation'@'localhost' IDENTIFIED BY '<senha>';

CREATE VIEW vw_aeronave AS
SELECT * FROM aeronave
WHERE id_companhia = 7
WITH CHECK OPTION;

GRANT ALL PRIVILEGES ON gerenciador_de_pista_aeroporto.vw_aeronave
TO 'gerente_atlas_aviation'@'localhost';
```

Na prática, esse usuário enxerga apenas as aeronaves da companhia 7, uma tentativa de inserir uma aeronave de outra companhia pela view é recusada com o erro `1369 (CHECK OPTION failed)` e uma consulta direta à tabela `aeronave` é negada com o erro `1142`.

### 🚫 Revogação de acesso

O `REVOKE` retirou de `chefe_de_operacoes` os direitos de inserir e alterar incidentes. A justificativa é de responsabilidade, já que registrar incidentes cabe ao setor de infraestrutura, e para tomar decisões sobre rotas e alocação de recursos basta ao chefe de operações consultar essas ocorrências.

> 🔒 As senhas dos usuários de exemplo aparecem no script apenas para fins didáticos. Em um ambiente real, credenciais nunca devem ser versionadas no repositório.

---

## 💾 Backup e Log

O arquivo `Backup_Log.sql` documenta, em forma de comentário, uma **política de backup e recuperação**, com cada decisão justificada.

| 🧩 Item | 📋 Decisão | 💡 Por quê |
|---|---|---|
| Frequência | Backup completo diário, às 02h, com cópias semanais e mensais para arquivamento | Horário de menor movimentação e possibilidade de voltar a versões antigas |
| Tipo | Backup completo (Full Backup) | Restauração simples e consistência dos relacionamentos entre rotas, solo, infraestrutura e incidentes |
| Logs | Binary Log (Binlog) do MySQL, retido por 30 dias e com acesso restrito aos administradores | O backup é uma foto de um instante e o Binlog guarda cada alteração feita depois dele |
| Recuperação | Point-in-Time Recovery, combinando o último backup completo com o Binlog | Voltar ao instante anterior a um erro sem perder o que foi feito desde o último backup |
| Boas práticas | Cópias em local separado do servidor e testes periódicos de restauração | Evitar perder dados e backups ao mesmo tempo e garantir que a cópia realmente funciona |

---

## ⚡ Otimização com EXPLAIN e Índices

O arquivo `Explain_CreateIndex.sql` percorre o processo completo de otimização de uma consulta. A escolhida foi o **relatório operacional diário**, que calcula, por companhia, as operações por dia, a distribuição por objetivo de voo e os incidentes por dia.

**1. Diagnóstico com `EXPLAIN`.** O comando mostra como o MySQL pretende executar a consulta, quais tabelas e índices serão usados, se haverá leitura completa da tabela e quantos registros serão examinados.

**2. Dois índices propostos.**

```sql
CREATE INDEX idx_rota_data_inicio
ON operacao_de_rota (data_inicio);            -- ajuda a achar MIN e MAX de data_inicio sem varrer a tabela

CREATE INDEX idx_rota_cobertura
ON operacao_de_rota (id_aeronave, objetivo);  -- índice de cobertura para o JOIN e a contagem por objetivo
```

**3. Duas reescritas da consulta.**

| ✍️ Antes | ✅ Depois | 💡 Motivo |
|---|---|---|
| `COUNT(DISTINCT r.id_operacao_rota)` | `COUNT(*)` | Como `id_operacao_rota` é chave primária, cada linha já é uma operação única e o `DISTINCT` é trabalho desnecessário |
| `DATEDIFF(MAX(DATE(data_inicio)), MIN(DATE(data_inicio)))` | `DATEDIFF(MAX(data_inicio), MIN(data_inicio))` | O `DATEDIFF` já ignora o horário, e sem a função `DATE()` o MySQL consegue aproveitar o índice de `data_inicio` |

Em um teste local, depois dos índices, o plano de execução passou a usar `idx_rota_cobertura` como índice de cobertura (`Using index`). Com apenas 20 operações de rota nos dados de teste, a diferença de tempo é imperceptível, e o ganho se torna relevante conforme a tabela cresce. O plano exato pode variar entre versões do MySQL.

---

## 📁 Estrutura do Repositório

```
Track_Manager/
├── Modelo/
│   ├── Modelos_Conceitual_Logico.xml    # Diagrama draw.io com os modelos conceitual e lógico
│   └── Modelo_logico.png                # Exportação em imagem do modelo lógico
├── banco_de_dados_aeroporto/
│   ├── creats.sql                       # Criação do banco e das 20 tabelas
│   ├── inserts.sql                      # 500 registros fictícios de teste
│   ├── Views.sql                        # 5 views de relatório
│   ├── selects.sql                      # 30 consultas (JOIN, GROUP BY, relatórios e subqueries)
│   ├── Updates_Delete.sql               # 3 UPDATE e 1 DELETE justificados
│   ├── Commit_Rollback.sql              # Demonstração de transações
│   ├── Usuarios_Acessos.sql             # Usuários, permissões, views de segurança e REVOKE
│   ├── Backup_Log.sql                   # Política de backup, Binlog e recuperação
│   └── Explain_CreateIndex.sql          # Análise com EXPLAIN e criação de índices
└── README.md
```

---

## ▶️ Como Executar

Você precisa de um servidor **MySQL** e, opcionalmente, do **MySQL Workbench**. A ordem recomendada é criar a estrutura, popular os dados e só então rodar os demais scripts.

```bash
# Clone o repositório
git clone https://github.com/ViniNovack/Track_Manager.git
cd Track_Manager/banco_de_dados_aeroporto

# 1. Cria o banco e as tabelas (atenção, o script apaga e recria o banco)
mysql -u root -p < creats.sql

# 2. Popula as tabelas com os dados de teste
mysql -u root -p gerenciador_de_pista_aeroporto < inserts.sql

# 3. Cria as views
mysql -u root -p gerenciador_de_pista_aeroporto < Views.sql
```

Os scripts `selects.sql`, `Updates_Delete.sql`, `Commit_Rollback.sql`, `Usuarios_Acessos.sql` e `Explain_CreateIndex.sql` podem ser executados em seguida, no Workbench ou pela linha de comando, sempre informando o nome do banco.

> ⚠️ O `creats.sql` começa com `drop database if exists`, então todo o conteúdo anterior do banco é perdido quando ele é executado.
>
> 🐧 Os scripts misturam maiúsculas e minúsculas nos nomes das tabelas (por exemplo, `Operacao_de_Rota` e `operacao_de_rota`). No Windows e no macOS isso funciona normalmente, mas no Linux, onde o MySQL diferencia maiúsculas de minúsculas por padrão, é preciso inicializar o servidor com `lower_case_table_names=1`.

---

## 📈 Evolução do Projeto

O histórico de commits conta como o banco foi amadurecendo ao longo do semestre.

| 📅 Data | 🚩 Marco |
|---|---|
| 26/08/2026 | Primeiro commit do repositório |
| 23/09/2026 | Modelo lógico atualizado para corresponder ao modelo físico |
| 11/10/2026 | Relatórios operacionais, ampliação dos dados e adição das 10 consultas com JOIN e das 5 com GROUP BY e HAVING |
| 07/11/2026 | Criação das views |

---

## 👥 Autores

<div align="center">

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/ViniNovack">
        <img src="https://github.com/ViniNovack.png" width="100px" style="border-radius: 50%;" alt="ViniNovack"/>
        <br/>
        <sub><b>Vinícius Jimenez Novack</b></sub>
      </a>
      <br/>
      <a href="https://github.com/ViniNovack">
        <img src="https://img.shields.io/badge/ViniNovack-181717?style=flat-square&logo=github&logoColor=white"/>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/carolinacassaro">
        <img src="https://github.com/carolinacassaro.png" width="100px" style="border-radius: 50%;" alt="carolinacassaro"/>
        <br/>
        <sub><b>Carolina Faria Cassaro</b></sub>
      </a>
      <br/>
      <a href="https://github.com/carolinacassaro">
        <img src="https://img.shields.io/badge/carolinacassaro-181717?style=flat-square&logo=github&logoColor=white"/>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/Guilherme-Bettio">
        <img src="https://github.com/Guilherme-Bettio.png" width="100px" style="border-radius: 50%;" alt="Guilherme-Bettio"/>
        <br/>
        <sub><b>Guilherme Landolfi Bettio</b></sub>
      </a>
      <br/>
      <a href="https://github.com/Guilherme-Bettio">
        <img src="https://img.shields.io/badge/Guilherme--Bettio-181717?style=flat-square&logo=github&logoColor=white"/>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/Gabriel-Kulik">
        <img src="https://github.com/Gabriel-Kulik.png" width="100px" style="border-radius: 50%;" alt="Gabriel-Kulik"/>
        <br/>
        <sub><b>Gabriel Kulik</b></sub>
      </a>
      <br/>
      <a href="https://github.com/Gabriel-Kulik">
        <img src="https://img.shields.io/badge/Gabriel--Kulik-181717?style=flat-square&logo=github&logoColor=white"/>
      </a>
    </td>
  </tr>
</table>

*Feito com muita dedicação ⚙️*

</div>
