# Acompanhamento - Mini Desafio RAG VendeFácil

**Integrante 1:** Élcio Berilo Barbosa dos Santos Junior - [@usuario-github](https://github.com/usuario-github)
**Integrante 2:** Nome Completo - [@usuario-github](https://github.com/usuario-github)

**Repositório:** `rag-vendefacil-<sobrenome1>-<sobrenome2>`

---

## Como preencher

- Um bloco por encontro, em **ordem cronológica** - o encontro mais recente vai no **fim** do arquivo.
- O relato individual é escrito **pelo próprio integrante**, em primeira pessoa. Não escreva pelo colega.
- Escrever entre **17:30 e 17:40**. `commit` + `push` até as **18:00**, mesmo que o dia não tenha fechado.
- Mensagem de commit: `acompanhamento: AAAA-MM-DD`

**Um relato útil responde:** o que eu implementei, qual decisão técnica eu tomei e por quê, onde travei, e como (ou se) resolvi.

<details>
<summary>Exemplo de relato individual bom × ruim</summary>

❌ *"Trabalhei na parte de ingestão junto com meu colega. Avançamos bastante e conseguimos carregar os arquivos."*

✅ *"Implementei os loaders de CSV e JSONL em `src/ingest.py`. Decidi serializar cada linha do `customers.csv` como frase em linguagem natural em vez de manter o formato separado por vírgula, porque nos primeiros testes de similaridade os chunks CSV crus não recuperavam nada - o embedding não separa campo de valor. Travei ~40 min no `tickets.jsonl`: o `state` estava indo para o texto do chunk mas não para os metadados, então o filtro voltava vazio. Resolvi movendo a extração para antes da criação do `Document`. Usei o Claude para gerar o esqueleto do parser de JSONL; ajustei o schema de metadados na mão."*

</details>

---

## Encontro 1 - 2026-08-24

**Etapa:** 1 - Ingestão heterogênea, metadados e indexação vetorial

### Relato individual - Élcio Berilo Barbosa dos Santos Junior

Hoje comecei entendendo melhor a proposta da primeira etapa do desafio e como o projeto está organizado. Analisei os diferentes formatos de arquivos que serão usados, como CSV, JSON, JSONL, Markdown, PDF e TXT, e procurei entender como cada um deles deverá ser carregado e dividido.

Também vimos que cada tipo de documento precisa de uma forma diferente de tratamento e que todos os chunks devem seguir o mesmo padrão de metadados. Neste primeiro momento fiquei mais na organização e no entendimento da estrutura que vamos utilizar. Ainda não consegui partir para a implementação e os testes do código, então essa parte ficou para continuarmos depois.

Usei o ChatGPT como apoio para entender alguns pontos do enunciado e organizar melhor a sequência das atividades que precisamos desenvolver.

### Relato individual - [Nome do Integrante 2]

<!-- Escreva você mesmo, em primeira pessoa. O que implementou, que decisão tomou e por quê, onde travou. -->

### Resumo do dia (escrito em conjunto)

**Entregamos hoje:**
- Organizamos o repositório da dupla e revisamos o que é solicitado na primeira etapa.
Analisamos os formatos presentes na base e definimos que cada tipo de arquivo terá um tratamento adequado à sua estrutura.

**Ficou pendente:**
-Desenvolver os loaders para os diferentes formatos.
Gerar os chunks com seus respectivos metadados.
Criar, salvar e testar o índice utilizando FAISS.

**Bloqueios em aberto:**
- A parte de implementação ainda precisa ser iniciada e testada em Python.

**Próximo passo (início do encontro 2):**
- Iniciar a implementação dos loaders e conferir se os dados e metadados estão sendo carregados corretamente antes da criação do índice FAISS.
 
**Uso de assistentes de IA:**
- Utilizamos o ChatGPT para esclarecer partes do enunciado e ajudar na organização das atividades que precisam ser implementadas na Etapa 1.

---

## Encontro 2 - AAAA-MM-DD

**Etapa:** 2 - Busca híbrida e filtragem por metadados

### Relato individual - [Nome do Integrante 1]

### Relato individual - [Nome do Integrante 2]

### Resumo do dia (escrito em conjunto)

**Entregamos hoje:**
-

**Ficou pendente:**
-

**Bloqueios em aberto:**
-

**Próximo passo (início do encontro 3):**
-

**Uso de assistentes de IA:**
-

---

## Encontro 3 - AAAA-MM-DD

**Etapa:** 3 - Síntese estruturada, evidência e guardrails de LGPD

### Relato individual - [Nome do Integrante 1]

### Relato individual - [Nome do Integrante 2]

### Resumo do dia (escrito em conjunto)

**Entregamos hoje:**
-

**Ficou pendente:**
-

**Bloqueios em aberto:**
-

**Próximo passo (início do encontro 4):**
-

**Uso de assistentes de IA:**
-

---

## Encontro 4 - AAAA-MM-DD

**Etapa:** 4 - Avaliação (RAG Triad), interface e relatório

### Relato individual - [Nome do Integrante 1]

### Relato individual - [Nome do Integrante 2]

### Resumo do dia (escrito em conjunto)

**Entregamos hoje:**
-

**Ficou pendente:**
-

**Bloqueios em aberto:**
-

**Preparação para o Demo Day:**
-

**Uso de assistentes de IA:**
-

---

*TIC em Trilhas · PUC-Rio · Instituto ECOA · MCTI Futuro · Softex*
