# traducao-dlge-ptb — Dados de Localização Comunitária (PT-BR)

Repositório público de dados de localização comunitária em **Português do Brasil**
(Beta Comunitária), sem fins lucrativos.

> **Ferramenta de aplicação:** para aplicar estes dados localmente sobre os arquivos
> extraídos da sua própria cópia, utilize o construtor open-source em
> [`Dialover-PTBR/stcm2l-bea-patcher`](https://github.com/Dialover-PTBR/stcm2l-bea-patcher).

## Aviso legal

Este é um projeto comunitário feito por fãs, sem fins lucrativos e sem qualquer afiliação
com os detentores das marcas ou direitos autorais da obra original.

Este repositório **não contém**:
- imagens de disco/cartucho, chaves de criptografia ou ferramentas de descriptografia;
- textos originais da obra em idioma fonte (`source`);
- binários proprietários ou ilustrações completas originais.

## Estrutura

- `text/`: arquivos CSV em UTF-8 (sem BOM) com exatamente 3 colunas: `id,source_hash,target`
  (1 entrada por linha; quebras de linha escapadas como `\n`).
- `textures/erase_patches/`: recortes mínimos gerados por diferença CIELAB usados apenas
  para substituir rótulos de interface, acompanhados de `manifest.json`.
- `fonts/`: fonte livre `ManufacturingConsent-Regular.ttf` sob licença SIL OFL 1.1 (`OFL.txt`).
- `manifest.json`: índice completo com hash SHA-256 de todos os arquivos.

## Como contribuir com revisões

1. Edite apenas a coluna `target` nos arquivos CSV de `text/` usando um editor UTF-8 sem BOM
   (evite salvar pelo Excel, pois ele altera codificação, delimitador e prefixos de fórmula).
2. Não altere `id`, `source_hash` nem códigos de controle (`#...`, `{...}`).
3. Respeite o limite de 42 caracteres por linha e 3 linhas por caixa de diálogo.
4. Abra um Pull Request — a validação automática verificará o formato, os limites e a integridade.
