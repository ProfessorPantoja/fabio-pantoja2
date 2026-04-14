# portfolio-verticalcor.png

## Como ler esta pasta

1. Veja `overview.png` para entender a imagem inteira.
2. Consulte `manifest.json` para coordenadas e ordem dos blocos.
3. Leia os arquivos em `tiles/` na ordem de `row` e depois `col`.

- total_tiles: 6
- grid: 6 linhas x 1 colunas
- split_skipped: no

Os nomes dos blocos seguem o padrao:
`tile_r{linha}_c{coluna}_x{inicioX}_y{inicioY}_w{largura}_h{altura}.png`

Isso permite que outra IA reconstrua a ordem visual com facilidade.
