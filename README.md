# Beyond Hospitality Brasil — Business Plan 2026–2030

Sistema interativo de apresentação do Business Plan (2026–2030) da **Beyond Hospitality Brasil**.
Arquivo único (`index.html`), sem etapa de build e sem dependências além de fontes web (Google Fonts).

## Conteúdo
- 11 telas navegáveis (setas do teclado, botões ou deslize no celular).
- Tela de acesso por código (**demo: 1234**), seletor de idioma (**PT / EN / ES**) e de cenário (**Adverso / Base‑Realista / Favorável**).
- Simulador de cenários ao vivo (fator de lotação e ritmo de portfólio) recalculando resultado, caixa e **Enterprise Value (DCF)**.
- Gráficos: contribuição por linha, ponte de resultado (waterfall), curva‑J de caixa, evolução do quadro de pessoas, CAPEX anual e composição do valuation.
- Responsivo para desktop e celular.

## Rodar localmente
Basta abrir o `index.html` num navegador (Chrome, Edge, Safari ou Firefox). Não requer servidor.

## Publicar no Render (site estático)
1. Suba este repositório no GitHub.
2. Em https://dashboard.render.com → **New +** → **Static Site**.
3. Conecte o repositório `beyond-business-plan`.
4. Configuração:
   - **Build Command:** *(deixe em branco)*
   - **Publish Directory:** `.`
5. **Create Static Site**. Em ~1 minuto o site fica no ar em `https://<seu-nome>.onrender.com`.

> Alternativa automática: o arquivo `render.yaml` permite criar via **Blueprint** (New + → Blueprint → aponta para o repo).

## ⚠️ Confidencialidade
Este material é confidencial. Ao publicar no Render o endereço fica **acessível na internet** — a senha `1234` é apenas demonstrativa e **não é segurança real**. Antes de compartilhar com terceiros:
- troque o código de acesso no `index.html` (procure por `'1234'`);
- considere manter o repositório do GitHub **privado**;
- o cabeçalho `noindex` já reduz a indexação por buscadores.

© Beyond Hospitality Brasil. Todos os direitos reservados.
