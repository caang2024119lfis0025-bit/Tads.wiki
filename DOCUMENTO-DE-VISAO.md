# 1. Escopo do projeto 
Esse projeto tem o objetivo de fazer com que o processo de registro e comunicação de advertências disciplinares ocorra de forma mais automática no ambiente escolar. O principal objetivo desse projeto é criar um sistema novo, para facilitar o registro da  indisciplina que atualmente é feito por meio do SUAP. 

# 2. Problema
##  2.1 Instrução do Problema
|    |    |
|---|---|
|**O problema é**| A dificuldade no processo de registro das advertências aplicadas aos alunos e a comunicação aos responsáveis |
|**O que afeta** | Afeta a coordenação, setor pedagógico e os responsáveis pelos alunos.  |
|**O impacto do problema é**| Falta de controle na reincidência de advertências (oral, escrita, suspensão, cancelamento de matricula), Atraso na comunicação aos responsáveis.|
|**Uma solução seria**| Desenvolver um sistema que registre as advertências de forma mais prática, controle o número de ocorrências e comunique aos responsáveis. |



## 2.2 Problemas a serem resolvidos 
|    |    |
|---|---|
|**Problema**| **Descrição** 
|Comunicação ineficiente| A informação nem sempre chega de forma rápida e completa aos responsáveis.|
|Sobrecarga dos setores| O registro manual e duplicado pode consumir tempo da equipe pedagógica.|
|Dificuldade no acompanhamento historico| A falta de um sistema proprio para registrar indisciplina impede vizualizar facilmente o historico de advertencias ou reincidencias do aluno durante o ano.|
|Risco de perda de informaçoes|Documentos físicos podem ser danificados ou esquecidos, correndo o risco de perder o registro oficial de cada incidente.|
|Falta de padronizaçao nos registros| Cada profissional pode registrar ocorrencias de forma diferente, criando inconsistencias de informacoes e dificuldade na hora de analizar cada caso.

# 3. Descrição da Parte Interessada e do usuário 

| Parte interessada | Descrição | Função |
|-------------------|-----------|--------|
| Sistema SUAP | Plataforma que recebe registros institucionais | Sistema paralelo ao novo sistema |
| Equipe escolar | Relatam incidentes de indisciplina | Registrar ocorrências |
| Coordenação | Acompanha o histórico do aluno | Avaliar e aplicar medidas disciplinares |
| Responsáveis | Pais ou tutores legais | Receber notificações |


# 4. Visão Geral do Produto
## 4.1 perspectiva do Produto
O sistema descrito funcionará como uma plataforma de registro e comunicação, conectando os diferentes setores da escola. Ele pode operar de forma a parte do SUAP.

## 4.2 Resumo dos Recursos 
|    |    |
|---|---|
|Registro eletrônico das advertências.|
|Classificação do tipo de advertência (oral, escrita, suspensão, cancelamento de matrícula).|
|Controle de reincidências automáticas.|
|Comunicação automática aos responsáveis.|
|Geração de relatórios para acompanhamento pedagógico.|

# 5. Recursos do Produto(Funcionalidades)
|    |    |
|---|---|
|**Requisito**|**Descrição**|
|Registar ocorrencia | Esse sistema pode facilitar o registro da ocorrencia atráves de registros digitais.|
|manter advertencia | Permite registrar de forma mais detalhada os incidentes de  indisciplina, com anexos, data, horário, envolvidos e descrição mais completa.|
|Aplicar Penalidade |O servidor pode aplicar penalidade do tipo oral, escrita ou suspensão, vinculando ao aluno e ao registro da ocorrência.|
|Dar ciencia ao aluno |O aluno acessa o sistema e visualiza a penalidade aplicada, confirmando que foi informado.|
|Notificar responsáveis|  Permite a comunicação de indisciplinas aos responsáveis via e-mail ou pelo próprio sistema, informando qual é o tipo de indisciplina. |
|Assinatura dos responsáveis |Os responsáveis acessam a plataforma, leem o documento e assinam digitalmente a penalidade aplicada.|
|Concluir infração|Permite que a coordenação finalize oficialmente o processo disciplinar após todas as etapas obrigatórias terem sido cumpridas. O sistema verifica se a penalidade foi aplicada, se o aluno tomou ciência, se os responsáveis foram notificados e, quando necessário, se a assinatura dos responsáveis foi coletada. Após concluída, a infração é marcada como “Encerrada” no sistema, não podendo mais ser alterada, garantindo integridade do histórico escolar. A conclusão também dispara o registro final no histórico permanente do aluno e gera um resumo para anexar à pasta digital do estudante.|
|Controlar advertencias| Monitora a quantidade de advertencias do aluno e exibir o histórico.|
|Aumentar advertência| Aplica progressão de acordo com o nível de cada advertencia (oral - escrita - suspensão - cancelamento da matricula)|
|Consulta e pesquisa |Permite pesquisar por nome, matrícula, tipo de penalidade e quantidade de suspensões.|
|Controle de acesso |Cada usuário vê apenas o que é permitido: aluno vê a penalidade; pais, o histórico; coordenação, tudo.|
|Registro de atas |Permite registrar atas de reuniões pedagógicas, vinculá-las a alunos e penalidades e armazenar na plataforma.|
|Classificação e analise de penalidades |A coordenação pode classificar a gravidade, categorizar e adicionar análise pedagógica.|
|Histórico permanente| Todas as penalidades ficam registradas para que nunca sejam perdidas, com backup e organização cronológica|
# 6. Casos de uso

## 6.1 diagrama de caso de uso
 
[Diagrama de Caso de Uso](https://drive.google.com/file/d/1XOObVptZ7d1IxJIPxmbljZ1GlktO4XuB/view?usp=sharing)

## 6.2 Fluxo de casos de uso

**1. Registrar Ocorrência**
Ator: Equipe escolar / Coordenação
Objetivo: Registrar digitalmente um incidente de indisciplina.
Fluxo Principal: O ator acessa o sistema, informa os dados do aluno, descreve a ocorrência, seleciona o tipo de advertência inicial e confirma o registro. O sistema armazena a ocorrência no histórico do aluno.

**2. Aplicar Penalidade**
Ator: Qualquer servidor autorizado
Objetivo: Registrar oficialmente o tipo de penalidade atribuída ao aluno.
Fluxo Principal:
O servidor seleciona a ocorrência registrada.
Escolhe o tipo de penalidade (oral, escrita, suspensão).
Informa detalhes adicionais (justificativa, contexto, regras violadas).
O sistema vincula a penalidade à ocorrência e registra quem aplicou

**3. Dar Ciência ao Aluno**
Ator: Aluno
Objetivo: Confirmar que o aluno tomou conhecimento da penalidade.
Fluxo Principal:
O aluno acessa o sistema com seu login restrito.
Visualiza apenas o tipo de penalidade aplicada (sem detalhes sensíveis).
Confirma ciência digitalmente.
O sistema registra data e hora da ciência.

**4. Notificar Responsáveis(Notificação Detalhada)**
Ator: Sistema
Objetivo: Comunicar os responsáveis sobre a penalidade aplicada.
Fluxo Principal:
Após a aplicação da penalidade, o sistema gera automaticamente uma notificação completa contendo:
tipo da penalidade
descrição da infração
data, hora, servidor aplicador
reincidências anteriores
O sistema envia a notificação por e-mail e disponibiliza no portal do responsável.
Registra a confirmação de entrega.

**5. Assinatura dos Responsáveis**
Ator: Responsáveis (Pais/Tutores)
Objetivo: Assinar a penalidade aplicada ao aluno.
Fluxo Principal:
O responsável acessa o sistema com login próprio.
Visualiza a notificação e detalhes completos da infração.
Realiza assinatura digital segura.
O sistema registra a assinatura e salva no histórico permanente do aluno.

**6. Controlar Advertências**
Ator: Coordenação / Sistema
Objetivo: Monitorar a quantidade de advertências do aluno.
Fluxo Principal: A coordenação consulta o histórico de um aluno e o sistema apresenta todas as advertências registradas, contabilizando automaticamente reincidências e exibindo o nível atual de advertência do estudante.

**7. Aumentar Advertência**
Ator: Sistema
Objetivo: Aplicar progressão automática do nível disciplinar.
Fluxo Principal:
O sistema identifica quantidade de reincidências.
Avalia o nível atual da penalidade.
Aplica automaticamente o próximo nível:
Oral → Escrita → Suspensão → Cancelamento de matrícula
Atualiza o histórico com o novo nível.
Gera nova notificação para responsáveis.

**8. Manter Advertência**
Ator: Coordenação / Setor Pedagógico
Objetivo: Complementar ou atualizar informações da ocorrência.
Fluxo Principal:
O ator acessa a ocorrência já registrada.
Adiciona anexos, fotos, relatórios, testemunhas, horário, etc.
O sistema atualiza o registro mantendo todas as versões anteriores.

**9. Consultas Avançadas**
Ator: Coordenação / Servidores autorizados
Objetivo: Buscar informações específicas.
Fluxo Principal:
O usuário pode pesquisar por:
nome
matrícula
tipo de penalidade
datas
quantidade de suspensões
reincidências
O sistema retorna os registros filtrados.

**10. Registro de Atas**
Ator: Coordenação
Objetivo: Registrar atas de reunião pedagógica.
Fluxo Principal:
A coordenação abre o módulo de atas.
Redige a ata vinculando alunos e penalidades discutidas.
O sistema salva a ata como documento oficial.

**11. Classificar Penalidades**
Ator: Coordenação
Objetivo: Categorizar ou reclassificar penalidades.
Fluxo Principal:
A coordenação abre uma penalidade registrada.
Classifica o tipo (leve, média, grave).
Adiciona observações pedagógicas.
O sistema salva a classificação.

**12. Concluir Infração** 
Ator: Coordenação
Objetivo: Encerrar oficialmente o processo disciplinar.
Fluxo Principal:
A coordenação acessa a ocorrência para conclusão.
O sistema verifica automaticamente se todas as etapas foram cumpridas:
penalidade aplicada
ciência do aluno
notificação enviada aos responsáveis
assinatura dos responsáveis (quando exigida)
Se tudo estiver completo, a coordenação confirma a conclusão.
O sistema marca a infração como Encerrada.
O registro é congelado (não pode mais ser editado).
O sistema gera automaticamente um resumo final e arquiva no histórico permanente.

# 7. Restrições 

## 7.1 Restrições de Design

• A plataforma deve ser responsiva, funcionando em computadores, tablets e celulares.
• Deve seguir padrões visuais padronizados (cores da instituição ou tema definido).
• O design deve priorizar rapidez no registro: poucos cliques para registrar uma advertência.
• A navegação deve ser minimalista, evitando telas complexas ou excesso de menus.
• Toda advertência deve ser exibida em ordem cronológica e agrupada por aluno.

## 7.2 Restrições de Segurança 

•  O sistema deve exigir login para todos os usuários.
•  Apenas coordenação e setor pedagógico podem visualizar o histórico completo do aluno.
•  Professores só podem registrar ocorrências, não excluir ou alterar registros existentes.
•  Todas as informações devem ser armazenadas em banco de dados com criptografia de dados sensíveis.
•  O sistema deve impedir alterações indevidas, registrando logs de qual usuário fez cada ação.
•  O acesso dos responsáveis deve ser restrito apenas aos dados do seu próprio filho.
•  O envio de notificações deve garantir que somente o responsável receba a comunicação.

## 7.3 Restrições de Metodologia (Processos e Ferramentas)
As restrições de metodologia exigem que o sistema seja desenvolvido utilizando práticas ágeis, com ferramentas e tecnologias de código aberto, versionamento obrigatório em GitHub, documentação mínima padronizada e uma arquitetura simples, modular e fácil de manter, garantindo que o projeto possa evoluir e ser atualizado por qualquer equipe no futuro.

