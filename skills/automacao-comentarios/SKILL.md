---
name: automacao-comentarios
description: Cria automações do Lilifunnels que respondem comentários com palavra-chave e levam a pessoa ao Direct (link, captura de e-mail, lista). Use quando o usuário pedir "comenta X que eu te mando", automação de comentário, Direct automático ou captura de leads pelo Instagram.
---

# Lilifunnels · Automação de comentários

Monte a automação "comentou a palavra → resposta pública → Direct → captura do lead" com as ferramentas do conector LiliFunnels.

## Antes de criar
1. `listar_automacoes`: veja se já existe automação para a mesma palavra e para os mesmos posts.
2. `listar_posts`: pegue o `id` dos posts certos (ou use "qualquer publicação" se o usuário pedir).
3. `listar_listas`: escolha a lista onde o lead entra quando deixar o e-mail.

## Regras
- **Sempre** inclua a resposta pública no comentário com **3 variações** (estratégia aleatória), para nenhum comentário ficar sem resposta.
- Palavra-chave com correspondência **exata**, ignorando maiúsculas e acentos, e variações comuns ("ia", "ia!", "quero ia", "ia 🔥"). Correspondência "contém" com palavras curtas pega comentários errados ("dia" contém "ia").
- Direct com botão de link (até 20 caracteres no título) e, se o usuário quiser leads, um segundo botão de postback ("Me avisa por e-mail") que leva à coleta do e-mail e à entrada na lista.
- A resposta ao comentário pelo Direct só pode ser enviada uma vez. Mensagens seguintes dependem de a pessoa responder: deixe a coleta de e-mail depois de uma espera por resposta ou postback.
- Escreva as mensagens na língua do público (regras de texto da skill `criar-post`); sem jargão técnico.

## Aprovação
Mostre a configuração final (palavra, posts, as 3 respostas públicas, o texto do Direct, o link, a lista e se fica ativa ou em rascunho) e só chame `criar_automacao` com `confirmadoPeloUsuario=true` depois de um "sim" explícito do usuário para essa configuração.
