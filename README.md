# Urban Routes — Testes de regressão

Projeto independente da Sprint 1 da formação em QA da TripleTen, aprovado após revisão.

## Contexto e objetivo

O Urban Routes é um aplicativo que monta rotas e estima o tempo e o custo da viagem. O objetivo do projeto foi executar testes manuais de regressão, comparar o comportamento do aplicativo com os resultados esperados e documentar as falhas encontradas.

## O que fiz

- Executei casos de teste manuais e comparei os resultados esperados com os observados.
- Registrei os defeitos e vinculei os relatórios aos casos de teste reprovados.
- Revisei os relatórios a partir do feedback recebido na avaliação do projeto.

## Exemplos de bugs registrados

| Cenário | Como reproduzir | Resultado esperado | Resultado observado |
| --- | --- | --- | --- |
| Zoom no mapa ao buscar um endereço | Pesquisar `East 2nd Street, 601` no campo **De** | O mapa aproxima a visualização do pino do endereço. | O mapa não aproxima a visualização do pino. |
| Lista de estações de metrô na busca | Pesquisar `Subway` no campo **Para** | A lista de estações de metrô é exibida. | A lista de estações de metrô não é exibida. |

## Aprendizados

O feedback da revisão me ajudou a escrever títulos que descrevem o problema com mais clareza. Também aprendi a vincular um único relatório a vários casos de teste quando todos revelam o mesmo defeito.

## Próximos passos

Adicionar exemplos completos dos casos de teste e incluir capturas de tela dos comportamentos observados.
