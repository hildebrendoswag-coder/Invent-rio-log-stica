# Inventário Logística

Aplicativo de inventário para o setor logístico, feito para contagem de estoque rápida no celular.

## O que faz

- Criação de inventários (ex.: "Corredor A", "Câmara fria")
- Cadastro de itens com SKU/código de barras, produto, endereço da prateleira, unidade e quantidade esperada do sistema (ou contagem cega, sem esperado)
- Contagem com botões grandes −/+ , +10 ou digitação com teclado numérico
- Divergência em tempo real: "Faltou −2 un", "Sobrou +3 un", "✓ Bateu"
- Busca por SKU, produto ou endereço e filtros de pendentes / divergentes / OK
- Importação de lista por CSV/TXT colado ou arquivo (SKU; Produto; Endereço; Esperado)
- Relatório com acurácia, divergências e pendentes, exportação CSV para Excel e resumo para WhatsApp
- Dados salvos no próprio aparelho (localStorage), sem servidor

## Como usar

Abra o `index.html` no navegador do celular. Para publicar de graça, ative o GitHub Pages deste repositório (Settings → Pages → Branch: main).

## Autor

Will Firino — conferente de logística construindo ferramentas para o setor.
