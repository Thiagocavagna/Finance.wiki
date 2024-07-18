# Dicionário de Dados

## Tabela: dbo.Category

| Campo       | Tipo de Dado  | Nulo | Chave Primária | Chave Estrangeira | Descrição                                       |
|-------------|---------------|------|----------------|-------------------|-------------------------------------------------|
| CategoryID  | uniqueidentifier | Não  | Sim (Exclusivo) | Não               | Identificador único da categoria.               |
| Name        | varchar(100)  | Não  | Não            | Não               | Nome da categoria.                              |
| Description | varchar(200)  | Não  | Não            | Não               | Descrição da categoria.                         |
| Created     | datetime2(7)  | Não  | Não            | Não               | Data e hora de criação da categoria.            |
| Updated     | datetime2(7)  | Sim  | Não            | Não               | Data e hora da última atualização da categoria. |

## Tabela: dbo.EFMigrationsHistory

| Campo          | Tipo de Dado | Nulo | Chave Primária | Chave Estrangeira | Descrição                                        |
|----------------|--------------|------|----------------|-------------------|--------------------------------------------------|
| MigrationID    | nvarchar(150)| Não  | Sim (Exclusivo)| Não               | Identificador único da migração.                 |
| ProductVersion | nvarchar(32) | Não  | Não            | Não               | Versão do produto associada à migração.          |

## Tabela: dbo.Transaction

| Campo         | Tipo de Dado  | Nulo | Chave Primária | Chave Estrangeira | Descrição                                           |
|---------------|---------------|------|----------------|-------------------|-----------------------------------------------------|
| TransactionID | uniqueidentifier | Não  | Sim (Exclusivo) | Não               | Identificador único da transação.                   |
| Description   | varchar(200)  | Não  | Não            | Não               | Descrição da transação.                             |
| Amount        | decimal(18,2) | Não  | Não            | Não               | Quantia da transação.                               |
| RegisterDate  | datetime2(7)  | Não  | Não            | Não               | Data e hora do registro da transação.               |
| CategoryID    | uniqueidentifier | Não  | Não            | Sim (dbo.Category) | Identificador único da categoria associada.         |
| Type          | nvarchar(450) | Não  | Não            | Não               | Tipo da transação (ex.: Depósito, Saída).           |
| Created       | datetime2(7)  | Não  | Não            | Não               | Data e hora de criação da transação.                |
| Updated       | datetime2(7)  | Sim  | Não            | Não               | Data e hora da última atualização da transação.     |

## Tabela: dbo.User

| Campo      | Tipo de Dado    | Nulo | Chave Primária | Chave Estrangeira | Descrição                                        |
|------------|-----------------|------|----------------|-------------------|--------------------------------------------------|
| UserID     | uniqueidentifier | Não  | Sim (Exclusivo)| Não               | Identificador único do usuário.                  |
| Name       | varchar(100)    | Não  | Não            | Não               | Nome do usuário.                                 |
| Email      | varchar(200)    | Não  | Não            | Não               | Endereço de email do usuário.                    |
| Password   | varchar(256)    | Não  | Não            | Não               | Senha do usuário (armazenada de forma segura).   |
| Created    | datetime2(7)    | Não  | Não            | Não               | Data e hora de criação do usuário.               |
| Updated    | datetime2(7)    | Sim  | Não            | Não               | Data e hora da última atualização do usuário.    |
