# Arquitetura proposta

## Escolha

TypeScript para o cliente e o servidor. Babylon.js para a cidade 3D, React para a interface e Node.js para a simulação. PostgreSQL guarda contas, propriedades, saldos e histórico. Colyseus é uma opção para sessões multiplayer em tempo real, caso sejam necessárias.

## Smartphone

Começar com interface responsiva e controles de toque. Capacitor pode empacotar o cliente web para Android e iOS. Medir tempo de carregamento, consumo de memória e bateria em aparelhos reais. Usar modelos simplificados, níveis de detalhe e limitar a resolução de renderização em aparelhos modestos.

## Etapas

1. Separar as regras de economia e propriedade em módulos TypeScript com testes.
2. Criar uma cena Babylon.js com câmera ortográfica, seleção de imóveis e controles de toque.
3. Migrar os painéis de gestão para React.
4. Implementar servidor com transações de compra e venda, relógio autoritativo e persistência PostgreSQL.
5. Adicionar contas, sincronização entre dispositivos e testes de concorrência.
6. Avaliar ranking, grupos, temporadas e sincronização em tempo real.
7. Preparar a distribuição móvel com Capacitor e validar em Android e iOS.

## Referências

- [Babylon.js](https://www.babylonjs.com/games/)
- [Capacitor](https://capacitorjs.com/docs)
- [Colyseus](https://docs.colyseus.io/)

## Estado atual

O arquivo HTML contém o protótipo local em JavaScript e SVG. As tecnologias propostas nesta página ainda não foram integradas.
