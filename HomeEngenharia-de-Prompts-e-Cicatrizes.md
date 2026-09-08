# 🧠 Engenharia de Prompts, Raciocínio & "Cicatrizes" (Troubleshooting)

Este documento registra a metodologia de interação com Modelos de Linguagem e ferramentas de IA (incluindo o [Caderno de Pesquisa no NotebookLM](https://notebooklm.google.com/notebook/ce96a3d1-ae83-4aed-9b2a-d16aa6dbfb41)) para extração, análise e estruturação dos dados da **Política Nacional de Educação Especial Inclusiva (PNEEI)**, instituída pelo Decreto nº 12.686/2025 e detalhada nos [Cadernos Pedagógicos do MEC](https://www.gov.br/mec/pt-br/pneei/cadernos-pedagogicos).

---

## 🎯 Caso de Uso 1: Diferenciação de Instrumentos Pedagógicos (Estudo de Caso, PAEE e PEI)

* **Objetivo:** Extrair a definição e a finalidade de cada instrumento do Caderno 3 sem permitir que a IA reproduza o viés médico-patológico de exigir laudo clínico para o atendimento educacional especializado.

### Iterações de Prompts

#### 🔴 V1 — Prompt Ingênuo (Zero-Shot Genérico)
> *"Explique o que é Estudo de Caso, PAEE e PEI segundo a educação especial e me diga quais documentos o aluno precisa trazer de um médico."*

* **Resposta Obtida:** O modelo listou definições genéricas de planos individualizados e sugeriu a necessidade de CID (Classificação Internacional de Doenças) e laudo médico assinado para abertura do processo na escola.
* **Problema Encontrado (Cicatriz):** O modelo sofreu de **alucinação por viés histórico de treinamento**, baseando-se em práticas antigas e contrariando a legislação vigente.

#### 🟡 V2 — Prompt com Atribuição de Papel e Escopo
> *"Atue como um formador pedagógico do MEC. Com base no material de Educação Especial Inclusiva, defina Estudo de Caso, PAEE e PEI em tópicos, focando na prática escolar."*

* **Resposta Obtida:** A estrutura melhorou e o tom tornou-se pedagógico, mas a resposta ainda permaneceu ambígua quanto à dependência de diagnóstico clínico para adequação curricular.
* **Problema Encontrado (Cicatriz):** Falta de restrições negativas explícitas (*negative constraints*).

#### 🟢 V3 — Prompt Estratégico com Restrições Negativas e Base Legal (Golden Prompt)
> *"Você é um especialista em legislação educacional brasileira e na Política Nacional de Educação Especial Inclusiva (Decreto nº 12.686/2025). Com base estritamente no Caderno 3 da PNEEI:*
> 1. *Defina os objetivos de cada um dos três instrumentos: Estudo de Caso, PAEE e PEI.*
> 2. *Regra Obrigatória: Destaque explicitamente que a avaliação é estritamente pedagógica e independe de diagnóstico clínico ou laudo médico, conforme o Modelo Social da Deficiência.*
> 3. *Apresente o resultado em uma tabela comparativa com: 'Instrumento', 'Finalidade Principal', 'Responsáveis' e 'Momento de Aplicação'."*

* **Resultado Validado:** Resposta alinhada com as diretrizes do MEC, destacando que a barreira à aprendizagem — e não a patologia — é o objeto de intervenção do AEE.
* **Referência Documental:** [Caderno Pedagógico nº 3 (MEC) — Documentação do AEE na Escola Inclusiva](https://www.gov.br/mec/pt-br/pneei/arquivos/cadernospedagogicospneeivol3.pdf).

---

## 🎯 Caso de Uso 2: Mapeamento Sistemático dos 14 Cadernos Pedagógicos

* **Objetivo:** Obter a catalogação completa dos 14 volumes da coleção com seus títulos exatos, público-alvo e eixos temáticos.

### Iterações de Prompts

#### 🔴 V1 — Pergunta Direta
> *"Quais são os 14 livros da educação especial do MEC de 2026?"*

* **Resposta Obtida:** A IA listou 10 livros antigos do programa de 2008 e complementou com títulos inventados para fechar o número 14.
* **Problema Encontrado (Cicatriz):** Efeito de preenchimento artificial de lacunas (*confabulation*) devido ao corte de conhecimento e falta de ancoragem a fontes primárias (Grounding).

#### 🟢 V2 — RAG / Busca Ancorada em Fontes Primárias
> *"Acesse a estrutura dos Cadernos Pedagógicos da PNEEI publicados pelo Ministério da Educação (MEC/SECADI/DIPEPI) sob o Decreto nº 12.686/2025. Extraia do Sumário e das fichas catalográficas oficiais o título exato de cada um dos 14 volumes da coletânea, associando a temática central de cada tomo."*

* **Resultado Validado:** Recuperação precisa de todos os volumes (do Vol. 1 ao Vol. 14), cobrindo desde o Modelo Social da Deficiência, DUA, TEA, Altas Habilidades até Gestão e Profissional de Apoio.
* **Referência Documental:** [Portal MEC — Cadernos Pedagógicos da PNEEI](https://www.gov.br/mec/pt-br/pneei/cadernos-pedagogicos).

---

## 🩹 Tabela de "Cicatrizes" & Troubleshooting (Lições Práticas)

| Desafio Encontrado | Causa Técnica | Solução Implementada |
| :--- | :--- | :--- |
| **Alucinação sobre exigência de laudos médicos** | Bases de dados pré-treinadas associam historicamente educação especial ao modelo médico da deficiência. | Inclusão de instrução negativa explícita (*"não mencione diagnósticos clínicos ou laudos como pré-requisitos"*) e citação da LBI e PNEEI 2025. |
| **Truncamento de PDFs com mais de 150 páginas** | O limite de atenção em documentos densos causava perda de detalhes dos últimos capítulos. | Segmentação da consulta por capítulos específicos e extração prévia do Sumário para indexação orientada. |
| **Uso de termos capacitistas ou obsoletos** | O modelo recorria a expressões ultrapassadas como "portadores de necessidades especiais" ou "alunos especiais". | Definição prévia de persona e glossário de termos aceitos (*"estudante público da educação especial"* / *"estudante com deficiência"*). |
| **Generalização excessiva em estratégias práticas** | Quando questionado sobre sala de aula, o modelo sugeria atividades genéricas (ex: "tenha paciência"). | Exigência de aplicação dos princípios do Desenho Universal para a Aprendizagem (DUA) com múltiplos meios de engajamento, representação e ação. |

---

## 📖 Fontes Primárias Utilizadas para Validação dos Resultados

1. [Decreto nº 12.686/2025 e Cadernos Pedagógicos — Ministério da Educação (MEC)](https://www.gov.br/mec/pt-br/pneei/cadernos-pedagogicos)
2. [Portal Oficial da Política Nacional de Educação Especial Inclusiva (PNEEI)](https://www.gov.br/mec/pt-br/pneei)
3. [Jeduca — Análise da Política de Educação Especial Inclusiva](https://jeduca.org.br/noticia/entenda-a-nova-politica-de-educacao-especial-e-inclusiva-lancada-pelo-governo)
4. [Toda Matéria — Fundamentos da Educação Inclusiva](https://www.todamateria.com.br/educacao-inclusiva-entenda-o-que-e-e-seus-objetivos-com-exemplos/)
5. [Caderno de Trabalho no NotebookLM](https://notebooklm.google.com/notebook/ce96a3d1-ae83-4aed-9b2a-d16aa6dbfb41)