# Traçador de Rotas de Ônibus

*[Read in English](./README.md)*

Uma ferramenta de página única, sem backend, para traçar manualmente rotas
reais de ônibus em um mapa interativo. Criada porque APIs de rotas raramente
sabem a rua exata que um ônibus local realmente percorre — então, em vez de
adivinhar, você clica no trajeto real, ponto por ponto.

Tudo é configurável pela interface: origem, destino, paradas intermediárias e
qualquer número de linhas de ônibus com sua própria cor e sentido. Não há
localização fixa no código — o app começa vazio e se adapta a qualquer lugar
que você precise.

## Funcionalidades

- **Locais totalmente configuráveis** — defina uma origem, um destino e
  quantas paradas intermediárias quiser, clicando no mapa ou digitando
  coordenadas.
- **Linhas de ônibus personalizadas** — adicione quantas linhas precisar,
  cada uma com seu próprio nome, cor, sentido ("ida" / "volta", renomeie como
  quiser) e pontos de origem/destino escolhidos entre os locais configurados.
- **Traçado manual de rotas** — clique ponto por ponto no mapa para desenhar
  o trajeto exato que uma linha percorre; arraste os pontos para ajustar,
  clique em um ponto para removê-lo.
- **Visibilidade e cor por linha** — ative/desative linhas, recolora-as
  instantaneamente e filtre por sentido.
- **Exportação em PNG** — exporte as rotas atualmente visíveis (mapa +
  legenda) como uma imagem recortada e pronta para compartilhar.
- **Backup/restauração em JSON** — exporte toda a sua configuração (locais,
  linhas, cores, rotas traçadas) como um arquivo `.json` e importe-o depois,
  ou em outro dispositivo/navegador.

## Começando

Sem etapa de build, sem dependências para instalar. É um único arquivo HTML
que carrega Leaflet, leaflet-polylineDecorator e html2canvas de CDNs
públicos.

1. Baixe o `index.html`.
2. Abra-o diretamente no navegador, ou sirva-o com qualquer servidor de
   arquivos estáticos (por exemplo, GitHub Pages, ou
   `python3 -m http.server`).

## Uso

1. Abra o painel **⚙️ Locais e linhas**.
2. Defina sua **origem** e **destino** (clique em "📍 Marcar no mapa" dentro
   do formulário, depois clique no mapa — ou digite latitude/longitude
   diretamente).
3. Adicione quaisquer **paradas intermediárias** da mesma forma.
4. Adicione uma **linha**: dê um nome, escolha os locais de "de" e "para", um
   sentido e uma cor.
5. Clique em **✏️ Traçar** ao lado da linha e clique ao longo do mapa para
   desenhar seu trajeto real. Salve quando terminar.
6. Use os filtros de sentido, a exportação em PNG e os botões de backup no
   controle flutuante no canto inferior esquerdo do mapa conforme
   necessário.

## Dados e privacidade

Todos os dados ficam no `localStorage` do seu navegador — nada é enviado a
um servidor. Use o botão **Exportar backup** para salvar uma cópia em texto
puro (`.json`) da sua configuração (útil antes de limpar os dados do
navegador, ou para levar sua configuração para outro dispositivo), e
**Importar backup** para restaurá-la.

## Exemplo

[`examples/backup-tracados-casa-fatec-2026-08-25.json`](./examples/backup-tracados-casa-fatec-2026-08-25.json)
é um backup real — um trajeto casa-faculdade com 9 linhas de ônibus entre 9
paradas — que você pode importar pra ver o app já populado com dados reais.

Veja como fica a exportação em PNG com esses dados carregados — ida (casa →
faculdade) à esquerda, volta (faculdade → casa) à direita:

<p>
  <img src="./examples/casa-fatec-ida.png" alt="Rotas de ida: casa para a faculdade" width="49%">
  <img src="./examples/fatec-casa-volta.png" alt="Rotas de volta: faculdade para casa" width="49%">
</p>

## Stack técnica

- JavaScript, HTML e CSS puros — sem framework, sem ferramentas de build.
- [Leaflet](https://leafletjs.com/) para o mapa.
- [leaflet-polylineDecorator](https://github.com/bbecquet/Leaflet.PolylineDecorator)
  para as setas de sentido nas linhas traçadas.
- [html2canvas](https://html2canvas.hertzen.com/) para exportação em PNG.
- [OpenStreetMap](https://www.openstreetmap.org/) para os tiles do mapa.

## Licença

MIT — veja [LICENSE](./LICENSE).
