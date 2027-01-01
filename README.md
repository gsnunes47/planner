# Planner

Protótipo de planner mensal para tablet, feito em HTML, CSS e JavaScript puro.

Abra `index.html` no navegador. Para publicar no GitHub Pages, selecione a branch principal e a pasta raiz em Settings → Pages.

- Calendário mensal em português, com seletor de mês/ano e botão Hoje.
- Página de desenho de cada dia, usando Pointer Events, pressão da caneta e canvas em alta resolução.
- Os desenhos ficam apenas na memória da aba. Não há armazenamento local, backend ou sincronização. Ao recarregar ou fechar a aba, o conteúdo é perdido.
- Ao detectar uma caneta, o canvas ignora toques para reduzir marcas da palma da mão. O comportamento exato depende do navegador e do dispositivo.
