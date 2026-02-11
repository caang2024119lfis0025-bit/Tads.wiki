# 1. Visão Geral

O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações escolares. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

---

# 2. Diagrama de Classes

O diagrama de classes apresenta as principais entidades do sistema, destacando a classe Pessoa como superclasse abstrata, da qual a classe Aluno herda atributos comuns. As associações representam as interações entre os usuários e o processo de gestão de infrações.

<img width="958" height="814" alt="Image" src="https://github.com/user-attachments/assets/2da949c7-3094-4113-b693-55e5f1534146" />


---

# 3. Catálogo de Classes

A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

| Classe      | Descrição                                                                  | Atributos Principais          |
| ----------- | -------------------------------------------------------------------------- | ----------------------------- |
| Usuário     | Superclasse que representa qualquer usuário que interage com o sistema.    | id, nome, login, senha        |
| Aluno       | Subclasse de Usuário. Representa o aluno envolvido em infrações.           | dataNascimento                |
| Professor   | Subclasse de Usuário. Representa o professor que registra infrações.       | disciplina                    |
| Servidor    | Subclasse de Usuário. Representa servidores que podem registrar infrações. | setor, cargo                  |
| Responsável | Representa o responsável legal do aluno menor de idade.                    | id, nome, telefone            |
| Infração    | Representa a ocorrência disciplinar registrada no sistema.                 | id, descricao, data, status   |
| Penalidade  | Representa a sanção aplicada a uma infração.                               | id, tipo, descricao, duracao  |
| Coordenação | Responsável por analisar infrações e aplicar penalidades.                  | nomeCoordenador               |
| Pedagogia   | Responsável pelo acompanhamento pedagógico do aluno.                       | responsavel                   |
| Sistema     | Classe responsável pelo gerenciamento do sistema.                          | listaUsuarios, listaInfracoes |

---

# 4. Dicionário de Dados

Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

| Classe      | Atributo        | Tipo           | Descrição                                   | Regras/Restrições       |
| ----------- | --------------- | -------------- | ------------------------------------------- | ----------------------- |
| Usuário     | id              | int            | Identificador único do usuário.             | Chave primária          |
|             | nome            | String(100)    | Nome completo do usuário.                   | Obrigatório             |
|             | login           | String(50)     | Login de acesso ao sistema.                 | Obrigatório, Único      |
|             | senha           | String(100)    | Senha de autenticação.                      | Obrigatório             |
|             |                 |                |                                             |                         |
| Aluno       | dataNascimento  | Date           | Data de nascimento do aluno.                | Obrigatório             |
|             |                 |                |                                             |                         |
| Professor   | disciplina      | String(100)    | Disciplina ministrada.                      | Obrigatório             |
|             |                 |                |                                             |                         |
| Servidor    | setor           | String(100)    | Setor de atuação.                           | Obrigatório             |
|             | cargo           | String(100)    | Cargo ocupado.                              | Obrigatório             |
|             |                 |                |                                             |                         |
| Responsável | id              | int            | Identificador do responsável.               | Chave primária          |
|             | nome            | String(100)    | Nome do responsável legal.                  | Obrigatório             |
|             | telefone        | String(20)     | Telefone para contato.                      | Obrigatório             |
|             |                 |                |                                             |                         |
| Infração    | id              | int            | Identificador da infração.                  | Chave primária          |
|             | descricao       | String(255)    | Descrição da infração.                      | Obrigatório             |
|             | data            | Date           | Data da ocorrência.                         | Obrigatório             |
|             | status          | String(50)     | Status da infração.                         | Obrigatório             |
|             | aluno           | Aluno          | Aluno envolvido na infração.                | Obrigatório             |
|             | registradaPor   | Usuário        | Usuário que registrou a infração.           | Obrigatório             |
|             |                 |                |                                             |                         |
| Penalidade  | id              | int            | Identificador da penalidade.                | Chave primária          |
|             | tipo            | String(50)     | Tipo de penalidade.                         | Obrigatório             |
|             | descricao       | String(255)    | Descrição da penalidade.                    | Obrigatório             |
|             | duracao         | int            | Duração da penalidade (em dias).            | Opcional                |
|             |                 |                |                                             |                         |
| Coordenação | nomeCoordenador | String(100)    | Nome do coordenador responsável.            | Obrigatório             |
|             |                 |                |                                             |                         |
| Pedagogia   | responsavel     | String(100)    | Responsável pelo acompanhamento pedagógico. | Obrigatório             |
|             |                 |                |                                             |                         |
| Sistema     | listaUsuarios   | List<Usuário>  | Usuários cadastrados no sistema.            | Gerenciado pelo sistema |
|             | listaInfracoes  | List<Infração> | Infrações registradas no sistema.           | Gerenciado pelo sistema |
|             |                 |                |                                             |                         |

---