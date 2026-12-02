# 🏥 Projeto de Banco de Dados Hospitalar — Evolução do Modelo e SQL

Este repositório reúne os scripts SQL e os diagramas de modelagem conceitual/fluxo de um sistema hospitalar, preservando as etapas de construção e evolução da atividade (inclusive trechos com inconsistências propositalmente mantidos para documentar o processo de aprendizado).

## 🗺️ Visão Geral dos Diagramas e Fluxos

Os diagramas anexados representam a evolução da estrutura hospitalar e do fluxo de atendimento:

* **Atendimento e Pós-Consulta**: fluxo a partir de `Médico`, `Paciente`, `Especialidade` e `Convênio` (incluindo opções `Particular` com valores por atendimento e `Convênio` com número de carteirinha e data/hora) até `Marcar consulta`, `Consulta`, `Pós Consulta`, `Receita`, `Medicamentos` (com modo de uso) e emissão (`Imprimir Receita` / `Via Internet`)[cite: 2, 3].
* **Internação e Acomodação**: expansão do modelo com `Internação` (datas, previsão/data de alta, procedimentos), `Quarto` (`Ocupa`) ligado a `Tipo De Quarto` (`Possui`: Apartamentos, Quarto Duplo e Enfermaria com seus respectivos valores de diária) e `Enfermeiro` (`Requer`)[cite: 2].

## 🛠️ O que foi trabalhado no Script SQL

* **Cadastros principais (`CREATE TABLE` / `INSERT`)**: estrutura de `medico`, `pacientes`, `convenio`, `consultas`, `enfermeiro`, `internacao` e `quarto`.
* **Consultas e internações**: carga de médicos, pacientes, convênios, registros de consultas, profissionais de enfermagem, tipos de quarto e internações.
* **Alterações de schema e status (`ALTER TABLE` / `UPDATE`)**: adição da coluna `em_atividade` e atualização de status de atividade de médicos.

## 📝 Histórico de Evolução (Pontos em Aberto Mantidos para Estudo)

Como este material registra a evolução da atividade, alguns ajustes ficam evidentes ao comparar os requisitos, o SQL e os diagramas:

* **Nomes de tabelas e colunas em chaves estrangeiras**: há referências divergentes entre singular/plural e nomes de colunas (por exemplo, `pacientes` vs. `paciente`, `medico_id` vs. `id_medico`, `medicos` vs. `medico`) e uso de nome/texto em chaves onde normalmente se usaria ID.
* **Tipos de dados e formatação**: campos como `nascimento` com data fora do padrão (`'2001-19-09'`), `cpf` com mais de 11 caracteres em um registro, `horario` como `VARCHAR(5)` e `valor_quarto` como `VARCHAR(5)` (em vez de tipo numérico decimal).
* **Regras de negócio e cardinalidades**: relacionamento entre internação e enfermeiros modelado no script com duas colunas (`nome_enfermeiro` e `nome_enfermeiro2`) em vez de tabela associativa, além de consultas/internações com datas fora da janela `2015-01-01` a `2022-01-01` e medicamentos lançados como texto simples em vez de estrutura normalizada de receita/medicamentos.

## 🚀 Como executar

1. Abra seu cliente SQL (ex.: MySQL).
2. Revise ou execute os blocos de criação de tabelas e inserção de dados conforme a etapa de estudo desejada.
3. Compare os resultados das queries com os diagramas de entidade/fluxo para identificar melhorias de normalização e integridade referencial[cite: 2, 3].

---

## 👋 Sobre nós

Sou **Davi Farias**, estudante e desenvolvedor focado em bancos de dados, análise de dados e desenvolvimento de software. Na minha rotina prática, trabalho com modelagem e consultas SQL, tratamento de dados e aplicações web, além de projetos de eletrônica e sistemas embarcados.

Este repositório faz parte do meu histórico de estudos, registrando não apenas o resultado final, mas também os erros, testes e ajustes que fazem parte da evolução na modelagem de bancos de dados.
