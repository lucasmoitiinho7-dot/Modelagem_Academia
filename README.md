# Modelagem_Academia

Este projeto consiste na modelagem de um banco de dados para uma academia com várias unidades. Foi desenvolvido utilizando o **Oracle SQL Developer Data Modeler**, com testes realizados no **Oracle APEX**.
O objetivo é praticar os conhecimentos adquiridos em modelagem de banco de dados, relacionamentos, cardinalidades, normalização e regras de integridade.

## O Projeto

O modelo contém **13 tabelas**, cada uma responsável por armazenar informações específicas do sistema.
Entre elas, temos as tabelas **UNIDADES, ALUNOS, INSTRUTORES, MODALIDADES, TURMAS e EXERCICIOS**, responsáveis pelos cadastros e pela organização das atividades da academia.
A tabela **PLANOS** armazena os planos oferecidos e seus respectivos valores. Já a tabela **PAGAMENTOS** mantém os registros dos pagamentos realizados.
A tabela **MATRICULAS** registra as informações contratuais dos alunos, incluindo data de início, data de término, valor contratado no momento da matrícula e situação atual.
Também foram utilizadas entidades associativas, como **ALOCACAO_INSTRUTOR, EX_FICHA e INSCRI_TURMA**, responsáveis por representar relacionamentos muitos-para-muitos (M:N) entre as entidades do sistema.

## Modelagem, Relacionamentos e Regras de Negócio

Durante a modelagem, foram utilizadas entidades associativas para resolver relacionamentos muitos-para-muitos (M:N), como:

- Um instrutor pode trabalhar em várias unidades.
- Um instrutor pode ministrar diferentes exercícios.
- Um aluno pode se inscrever em várias turmas.

Também foram definidos atributos com restrições de unicidade (**UNIQUE**) para evitar registros duplicados em informações que exigem identificação única.
As chaves primárias foram configuradas para permitir a geração automática de identificadores.

## Restrições e Integridade dos Dados

Foram implementadas constraints para garantir a consistência e a integridade das informações armazenadas.
Entre as validações aplicadas, destacam-se:
- **CPF:** validação da quantidade de dígitos, exigindo exatamente 11 quando informado.
- **Valores monetários:** impedimento de valores negativos em atributos financeiros.
- **Datas:** a data final da matrícula deve ser posterior à data inicial.
- **Situação da matrícula:** utilização de CHECK para aceitar somente os valores `ATIVA`, `CANCELADA`, `TRANCADA` e `VENCIDA`.
- **Identificadores:** geração automática das chaves primárias.

O projeto busca representar as principais operações de uma academia, aplicando conceitos de modelagem relacional e utilizando o próprio banco de dados para garantir o cumprimento das regras de negócio.


OBS.: Alguns aprimoramentos técnicos ainda não foram implementados, pois, até a data de publicação deste projeto, meus estudos sobre o assunto ainda estavam em estágio inicial.
