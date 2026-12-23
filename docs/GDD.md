# GDD — Distrito Zero

## Visão

RPG de gestão criminal fictícia para navegador. O jogador administra um pequeno império em uma cidade estilizada, escolhe atividades e transforma dinheiro em influência. Nome provisório do projeto.

## Referência e diferenciação

[The Crims](https://www.thecrims.com/) usa ações de texto, energia, respeito, grupos e rodadas. O [histórico oficial](https://thecrims.tawk.help/article/changelog) documenta missões, negócios e sistemas competitivos. Distrito Zero terá identidade visual própria, cidade com profundidade isométrica, navegação responsiva e resultados claros.

## Pilares

- Decisões rápidas com consequências econômicas previsíveis.
- Gestão de negócios e evolução visível da cidade.
- Sessões curtas, retomada fácil e progresso legível.
- Competição por influência em temporadas futuras.

## Ciclo principal

1. Consultar energia e saldo.
2. Escolher uma missão fictícia e gastar energia.
3. Receber dinheiro e influência.
4. Investir em negócios para melhorar a renda.
5. Repetir e desbloquear objetivos.

## Sistemas

### Recursos

Dinheiro financia negócios. Energia limita ações e recupera 1 ponto por minuto até 100. Influência mede a progressão. Nível sobe a cada 100 de influência.

### Missões

Serviços abstratos de risco e recompensa, com custo de energia e pagamento exibidos antes da ação. Sem instruções de execução no mundo real. O protótipo usa resultados determinísticos.

### Negócios

Três categorias com custos e renda passiva diferentes. Compras repetidas aumentam o preço. A renda é acumulada pelo tempo decorrido e limitada a oito horas offline.

### Progressão

Influência por missão, níveis e objetivos iniciais. Ranking competitivo e grupos são propostas para uma fase online.

## Interface e arte

### Direção de arte aprovada como referência

O moodboard aponta para uma Nova York urbana suja, inspirada no fim dos anos 1990 e início dos anos 2000, incluindo a atmosfera anterior e posterior a setembro de 2001. A cidade será fictícia, com referências arquitetônicas de bairros antigos, sem reproduzir eventos traumáticos.

- Becos estreitos, prédios de tijolos, escadas de incêndio, vitrines gastas e calçadas irregulares.
- Asfalto escuro, marcas de uso, poças e reflexos discretos.
- Luzes âmbar de postes e janelas, letreiros em verde e vermelho desbotados, sombras frias.
- Carros de época, cruzamentos e sinalização urbana ajudam a dar escala.
- Câmera isométrica elevada com profundidade leve, inspirada na composição do moodboard. Criar nomes e elementos gráficos próprios.
- Interface escura com contraste legível, controles responsivos, navegação por teclado e movimento reduzido.

### Implementação visual atual

O protótipo usa SVG com projeção isométrica, fachadas texturizadas, escadas externas, carros e iluminação noturna. A arte ainda é uma aproximação procedural. O mapa permite seleção de imóveis, zoom e deslocamento. Modelos 3D reais, ciclos de luz e arte final ficam para etapas futuras.

## Escopo do protótipo

Aplicação local para navegador com missões, energia, negócios, renda e salvamento no dispositivo. Sem contas, pagamentos ou multiplayer real.

## Arquitetura futura

Separar cliente e servidor, validar transações no servidor, persistir contas e eventos em banco e usar relógio autoritativo para temporadas. Definir regras de competição e moderação antes do multiplayer.

## Entregas

- [x] GDD inicial
- [x] Protótipo local jogável — Distrito Zero, HTML independente com missões, negócios, renda e cidade isométrica.
- [ ] Arte final baseada no moodboard
- [ ] Backend e testes de equilíbrio
- [ ] Grupos e temporadas online

## Critérios de aceitação

Ações impedem saldo ou energia negativos. Compras alteram renda. Recarregar preserva progresso. Interface funciona em telas pequenas. A cidade mostra a evolução dos negócios.

## Arquitetura recomendada

**Linguagem principal — TypeScript.** Permite compartilhar tipos e regras entre navegador e servidor. A compilação gera JavaScript para execução no navegador.

| Camada | Tecnologia proposta | Responsabilidade |
| --- | --- | --- |
| Cidade 3D | [Babylon.js](https://www.babylonjs.com/games/) | Câmera isométrica, iluminação, materiais e seleção de imóveis |
| Interface | React com TypeScript | Painéis de gestão, mapas e acessibilidade |
| Servidor | Node.js com TypeScript | Regras de economia, transações e progresso |
| Dados | PostgreSQL | Contas, imóveis, saldo e histórico |
| Tempo real | [Colyseus](https://docs.colyseus.io/) se necessário | Sincronização de sessões e estados multiplayer |

## Mapa funcional

O protótipo local permite selecionar imóveis pelo telhado, ampliar e deslocar a vista, comprar negócios e consultar a propriedade no painel Império. Cada imóvel mantém seu tipo e preço pago. A venda devolve 70% do preço pago. Os dados ficam no navegador.

Na versão 3D, usar câmera ortográfica, seleção por objeto, níveis de detalhe e materiais de fachadas reutilizáveis. Prever alternativa de lista para seleção por teclado e dispositivos com baixo desempenho.

## Gestão do império

- Caixa, influência, energia e renda passiva.
- Propriedade individual de imóveis, custos crescentes e limites por categoria.
- Compra e venda com atualização imediata do saldo e da renda.
- Próximas etapas incluem funcionários, manutenção, melhorias e objetivos estratégicos.
- No servidor, validar cada transação e calcular renda pelo relógio do servidor. Persistir alterações atomicamente para evitar compras duplicadas.

## Estado da entrega

O protótipo segue em HTML e JavaScript com SVG isométrico. A migração para TypeScript e Babylon.js permanece planejada. Multiplayer, contas, temporadas e banco de dados ainda não estão implementados.

## Interface e personagem

A interface usa tons de carvão, papel envelhecido e âmbar, bordas discretas e tipografia editorial inspirada em arquivos urbanos.

Na primeira abertura, o jogador cria uma ficha com nome ou apelido, tom de pele, cabelo, vestuário e origem. O retrato vetorial muda durante a edição. A ficha pode ser alterada pelo botão no cabeçalho e fica salva no navegador. A origem é narrativa e não modifica os recursos iniciais.

A criação de personagem é local. Contas e sincronização entre dispositivos permanecem planejadas.
