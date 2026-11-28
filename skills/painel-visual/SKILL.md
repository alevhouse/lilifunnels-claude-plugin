---
name: painel-visual
description: "Apresentação visual dos resultados de Instagram do Lilifunnels: painéis com métricas, fotos dos posts, comentários, ideias e prévia de artes. Use ao mostrar qualquer resultado de Instagram."
---

# Lilifunnels · Painel visual (Lilifunnels)

Esta skill define **como mostrar** os resultados das skills de Instagram (`diagnostico-instagram`, `criar-post`, `automacao-comentarios`). Ela não muda a análise: muda a apresentação. Em vez de paredes de texto e tabelas, o usuário vê painéis bonitos, com as fotos reais dos posts, a marca Lilifunnels e botões para o próximo passo. Fale em português do Brasil.

## Quando usar

- **Diagnóstico de métricas** → painel de desempenho.
- **Lista de posts / outliers / concorrentes** → grade de posts com fotos.
- **Escuta de comentários** → mapa de demanda.
- **Ideias e calendário** → cartões de ideias com botões.
- **Arte gerada** → prévia da arte com aprovação.
- **Checkup rápido** → só os números principais e a grade dos últimos posts.

Onde renderizar:
- **O widget inline do chat (`show_widget`) bloqueia imagens fora de poucos CDNs.** Fotos do Instagram (scontent/cdninstagram), artes e logos do storage (`alevcdn.blob.core.windows.net`) **não carregam nele**. Use o widget inline só para painéis **sem imagens externas**: números, gráficos, mapa de demanda, cartões de ideias (nesses, o logo vira um círculo com as iniciais "LF" nas cores da marca). Carregue o `read_me` do Visualizer antes do primeiro widget da conversa, em silêncio, e siga as regras dele (sem gradientes, sem sombras, pesos 400/500, cores por variáveis CSS); as cores Lilifunnels entram só como acento.
- **Painéis com fotos (grade de posts, concorrentes, prévia de arte):** página publicada como artefato (tipo **Dashboard** se listado, senão HTML próprio), onde as imagens externas carregam. Mantenha um artefato por perfil e atualize-o, em vez de criar um novo a cada análise.
- **Prévia de arte para aprovação:** além da página, envie o arquivo da prévia (renderização local do mesmo HTML, conferida) e o link `urlPublica` da versão do servidor. O usuário aprova depois de ver a imagem.
- **Para guardar, compartilhar ou acompanhar no tempo:** artefato do tipo **Dashboard**. Ofereça em uma linha no fim do painel inline.

O texto da resposta continua curto: 2 a 4 frases com a conclusão e o próximo passo. Os números ficam no painel, não repetidos no texto.

## Identidade visual Lilifunnels

```
FUNDO ESCURO   #15100d   (cabeçalho, cartões de destaque)
CARAMELO       #E8A961   (acento: números de destaque, botões, outliers positivos)
CREME          #FFFADD   (texto sobre fundo escuro)
MADEIRA        #885a38   (apoio, barras secundárias)
AREIA          #b58460   (apoio, gradientes)
ALERTA         #d9534f   (só para outliers negativos e erros)
FONTE          Poppins (Google Fonts): 300 para títulos leves, 600/700 para números e destaques
LOGO           https://alevcdn.blob.core.windows.net/lilifunnels/lilifunnels-profile.png
```

Regras:
- O logo tem fundo branco quadrado. Mostre sempre **recortado em círculo**: `width/height` iguais, `border-radius:50%`, `object-fit:cover`, sobre um círculo creme. Nunca como quadrado solto.
- Cabeçalho fixo em todo painel: logo + "Lilifunnels · Estúdio de Instagram" + @ do perfil analisado + período.
- No corpo, respeite o tema do chat (variáveis CSS do Visualizer para fundo e texto) e use as cores da marca só como acento. Texto sempre legível nos modos claro e escuro.
- Se o perfil analisado tiver identidade própria (Design System ou cores e fontes levantadas na skill `criar-post`), a arte de posts segue a marca do cliente; o painel segue a marca Lilifunnels.

## Dados e imagens

- Só números que vieram das ferramentas nesta conversa. Métrica ausente aparece como "sem dado" (cinza), nunca 0.
- As fotos dos posts vêm do campo `imagem` de `listar_posts`, `metricas_posts_periodo` e `pesquisar_concorrente` (MCP LiliFunnels). São URLs temporárias da Meta: use `onerror` para trocar por um cartão com o formato do post (Reels/Carrossel/Foto) e o link. Se o campo `imagem` não vier, o backend está numa versão antiga: monte a grade com os cartões substitutos e avise em uma linha.
- Fotos e logos da conta: `listar_midias` (`urlPublica`, `logoMarca`).
- Todo post é clicável e abre o `link` do Instagram em nova aba.
- Nada de imagens de terceiros fora dessas fontes.

## Componentes

### 1. Cabeçalho de marca
Faixa escura (#15100d) com o logo em círculo, título em Poppins 600 creme, @perfil e período em caramelo. Altura compacta.

### 2. Cartões de números (KPIs)
4 a 6 cartões: seguidores, alcance, visualizações, contas engajadas, novos seguidores, salvamentos (o que houver). Número grande em Poppins 700; rótulo pequeno; variação contra o período anterior só quando os dois períodos foram consultados (seta e cor caramelo/alerta).

### 3. Gráficos
- Mediana por formato (barras): visualizações, alcance, salvamentos por alcance, envios por alcance.
- Evolução diária de seguidores (linha), quando houver série.
- Barras na cor caramelo para o destaque e madeira para o resto. Eixos discretos, rótulos em português, valores formatados (1,2 mil; 3,4%).

### 4. Grade de posts com fotos
Cartões 4:5 com a foto do post, data e formato no canto, e um selo de índice de outlier:
- **≥ 2,0×** a mediana do formato: selo caramelo "2,8× acima".
- **≤ 0,5×**: selo alerta "0,4×".
- Sem amostra suficiente: selo cinza "amostra pequena".

Ao passar o mouse (ou tocar), o cartão mostra as métricas do post. Filtros por formato (Todos/Reels/Carrossel/Foto) e ordenação (mais recentes, mais alcance, mais salvamentos, índice de outlier), feitos em JavaScript no próprio widget, sem nova chamada.

### 5. Mapa de demanda (comentários)
Temas em "chips" com tamanho proporcional à frequência e cor por tipo (pergunta, dor, objeção, pedido, elogio). Ao clicar num tema, mostra 1 ou 2 comentários de exemplo (sem nome de usuário) e um botão "Criar conteúdo sobre isso".

### 6. Cartões de ideias
Cada ideia: título, pilar, formato, gancho, evidência (com miniatura do post de origem quando houver) e a nota em barra (E/F/C/S/X e total /25). Botões com `sendPrompt`:
- "Roteiro de Reels" → `sendPrompt("Cria o roteiro de Reels da ideia: <título>")`
- "Carrossel" → `sendPrompt("Cria o carrossel da ideia: <título>")`

### 7. Prévia de arte
Depois de `renderizar_arte`, confira a miniatura devolvida (ou, se ela não vier, renderize o mesmo HTML localmente e olhe a imagem). Só então mostre, na página publicada, as imagens pela `urlPublica` em tamanho de celular, numa moldura de post do Instagram: avatar com o logo, @ do perfil, a imagem e a legenda abaixo (primeiras linhas + "mais"). Carrossel: setas e pontinhos para passar os slides. Botões (no widget inline, sem a imagem):
- "Ajustar" → `sendPrompt("Quero ajustar a arte: ")`
- "Aprovar e publicar agora" → `sendPrompt("Aprovo esta arte e esta legenda. Pode publicar agora no Instagram.")`
- "Agendar" → `sendPrompt("Aprovo esta arte e esta legenda. Agende para ")`

O botão só envia a aprovação como mensagem do usuário. A publicação continua exigindo a confirmação explícita e `confirmadoPeloUsuario=true` em `publicar_instagram`.

### 8. Concorrentes
Tabela com avatar/inicial, seguidores, frequência e formato dominante, e abaixo a grade de outliers de cada um (componente 4, com o índice calculado dentro do perfil do concorrente).

## Esqueleto do cabeçalho e do cartão de post

```html
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
<div style="font-family:Poppins,sans-serif">
  <div style="display:flex;align-items:center;gap:14px;background:#15100d;color:#FFFADD;padding:14px 18px;border-radius:14px">
    <span style="width:44px;height:44px;border-radius:50%;background:#FFFADD;overflow:hidden;display:grid;place-items:center">
      <img src="https://alevcdn.blob.core.windows.net/lilifunnels/lilifunnels-profile.png" style="width:44px;height:44px;object-fit:cover">
    </span>
    <div><div style="font-weight:600">Lilifunnels · Estúdio de Instagram</div>
      <div style="color:#E8A961;font-size:13px">@perfil · últimos 30 dias</div></div>
  </div>
  <a href="LINK_DO_POST" target="_blank" style="display:block;position:relative;aspect-ratio:4/5;border-radius:12px;overflow:hidden">
    <img src="IMAGEM_DO_POST" style="width:100%;height:100%;object-fit:cover"
         onerror="this.replaceWith(Object.assign(document.createElement('div'),{textContent:'Reels',style:'display:grid;place-items:center;height:100%;background:#885a38;color:#FFFADD'}))">
    <span style="position:absolute;top:8px;left:8px;background:#E8A961;color:#15100d;font-weight:700;font-size:12px;padding:3px 8px;border-radius:999px">2,8× acima</span>
  </a>
</div>
```

## Checklist antes de mostrar

1. Cabeçalho com o logo em círculo (não quadrado) e o @ certo.
2. Todos os números batem com o que as ferramentas devolveram; "sem dado" onde faltou.
3. Fotos carregam ou caem no cartão substituto; todo post abre o link.
4. Legível em modo claro e escuro; nada cortado no celular (largura ~380 px).
5. Texto da resposta curto, sem repetir os números do painel.
6. Uma linha oferecendo salvar como Dashboard quando fizer sentido.