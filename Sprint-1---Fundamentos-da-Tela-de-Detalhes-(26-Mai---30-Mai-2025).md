# Sprint 1: Fundamentos da Tela de Detalhes

**Período:** 26 de Maio de 2025 - 30 de Maio de 2025
**Status Atual:** `Planejada` *(Atualize para "Em Progresso" na segunda-feira e "Concluída" ao final)*

## 🎯 Objetivo Principal da Sprint

Concluir a definição dos modelos de dados (`DetailPokemonModels.swift`) e a implementação do serviço de API (`DetailAPIService.swift`) necessários para a funcionalidade da tela de detalhes do Pokémon. Esta sprint visa estabelecer a base de dados e acesso para que as próximas sprints possam focar na ViewModel e na construção da UI da tela de detalhes.

## 📋 Issues Selecionadas para esta Sprint

Abaixo estão as issues do GitHub selecionadas para serem trabalhadas durante esta sprint. O objetivo é concluir estas issues para alcançar a meta da sprint.

* [ ] **`feat(details): Implementar Modelos de Dados para Tela de Detalhes`** - Issue `#1` *(Substitua pelo número real da sua issue no GitHub)*
    * *Link direto:* `[Link para Issue #1]` *(Cole o link da issue aqui)*
* [ ] **`feat(details): Implementar Serviço de API para Tela de Detalhes`** - Issue `#2` *(Substitua pelo número real da sua issue no GitHub)*
    * *Link direto:* `[Link para Issue #2]` *(Cole o link da issue aqui)*

*(Opcional: Se você decidiu incluir o início do ViewModel)*
* [ ] *(Stretch Goal)* **`feat(details): Implementar PokemonDetailViewModel`** - Issue `#3` *(Substitua pelo número real da sua issue no GitHub)*
    * *Link direto:* `[Link para Issue #3]` *(Cole o link da issue aqui)*

**Lembre-se de marcar as checkboxes acima (ex: `- [x]`) conforme as issues são concluídas e movidas para "Done" no seu GitHub Project board.**

## 📝 Anotações de Planejamento (Sprint Planning - 26/05)

*(Espaço para suas anotações da cerimônia de Sprint Planning na segunda-feira)*

* **Confirmação do Escopo:** As issues #1 e #2 são o foco principal. A issue #3 é um objetivo secundário se houver tempo.
* **Abordagem para Modelos (Issue #1):**
    * Revisar a estrutura dos dados JSON dos endpoints `/pokemon/{id}` e `/pokemon-species/{id}` da PokeAPI.
    * Definir as structs `Decodable` (`APIPokemonDetailResponse`, `APISpeciesResponse` e suas auxiliares).
    * Definir a struct final `PokemonFullDetails` e `PokemonStatDetail` que será usada pela UI.
* **Abordagem para Serviço de API (Issue #2):**
    * Criar a classe `DetailAPIService`.
    * Implementar o método `WorkspacePokemonDetails(for id: Int) async throws -> PokemonFullDetails`.
    * Garantir chamadas assíncronas para os dois endpoints (pokemon e species).
    * Combinar os dados e fazer as transformações necessárias (ex: conversão de tipos, seleção de descrição).
    * Definir e usar `DetailAPIServiceError` para tratamento de erros.
* **Critérios de "Pronto" para a Sprint:**
    * Código para modelos e serviço de API implementado e commitado.
    * Testes unitários básicos para os modelos (se decidir fazê-los nesta sprint).
    * Issues correspondentes no GitHub Project movidas para "Concluído".

## 📓 Diário da Sprint / Progresso

*As principais atualizações e anotações do dia a dia podem ser encontradas no [[Diário de Desenvolvimento]]. Link para entradas específicas:*
* *[[Diário de Desenvolvimento#26052025-segunda]]* *(Exemplo de como você pode linkar para uma seção específica da página do diário quando começar a preenchê-la)*
* *[[Diário de Desenvolvimento#27052025-terca]]*
* *(etc.)*

## ✔️ Revisão da Sprint (Sprint Review - 30/05)

*(A ser preenchido ao final da sprint)*

* **O que foi concluído e demonstrável:**
    * [ ] Issue #X completada: (Breve descrição do que foi entregue)
    * [ ] Issue #Y completada: (Breve descrição do que foi entregue)
* **Feedback / Observações do "Cliente" (Você Mesmo):**
    * (O objetivo da sprint foi alcançado? Os modelos de dados cobrem tudo? O serviço de API está robusto?)

## 🧠 Retrospectiva da Sprint (30/05)

*(A ser preenchido ao final da sprint)*

* **O que funcionou bem nesta sprint?**
    * (Ex: "Consegui focar bem nas tarefas definidas", "A estrutura de pastas ajudou na organização")
* **O que poderia ter sido melhor? / Desafios:**
    * (Ex: "Subestimei o tempo para decodificar um dos JSONs", "Tive uma interrupção inesperada na terça")
* **Ações de Melhoria para a Próxima Sprint:**
    * (Ex: "Alocar um pouco mais de tempo para tarefas de integração com API", "Tentar técnica Pomodoro para manter o foco")