# MZN Sorteios

Sorteador de nomes gratuito, em uma única página (`index.html`), com React 18 e Bootstrap 5 via CDN (sem etapa de build), publicado via GitHub Pages:
https://marianomariodealmeida.github.io/mznsorteios/

## Recursos

- Lista de participantes com contador, ordenação A–Z, remoção de repetidos e embaralhamento
- Importação de arquivos `.txt` e `.csv` (separador: linha, vírgula ou ponto e vírgula)
- Nome do sorteio/prêmio editável
- Sorteio de 1 ou vários nomes, com contagem regressiva e roleta de nomes
- Opções: não repetir já sorteados e remover ganhadores da lista
- Aleatoriedade com o gerador seguro do navegador (`crypto.getRandomValues`), sem favorecimento
- Resultado em destaque com confete e modo tela cheia (bom para projetar em 16:9)
- Compartilhamento do resultado por link (resultado embutido na URL, sem servidor)
- Histórico de sorteios salvo no navegador, com exportação em `.txt`
- Lista e histórico persistem no `localStorage` do navegador

Projeto copiado da conta `mznsistems` (repositório `mznsorteios`) em dezembro de 2026 e modernizado.
