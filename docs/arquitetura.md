# Arquitetura do TableTop

O jogo é um site estático. O navegador carrega as duas fases a partir de `index.html` e mantém o estado da tentativa em memória.

```text
.
├── index.html              # Entrada do jogo
├── vercel.json             # Configuração da publicação estática
├── README.md               # Instruções para jogar
├── assets/
│   ├── audio/              # Música do encerramento
│   ├── css/                # Estilos das fases e componentes
│   └── js/
│       ├── nucleo/         # Dados e regras da partida
│       ├── fases/          # Telas da Fase 1 e da Fase 2
│       └── interface/      # Áudio, animações, encerramento e relatório
└── docs/                   # Documentação para desenvolvedores
```

## Responsabilidades dos arquivos

| Arquivo | Responsabilidade |
| --- | --- |
| [index.html](../index.html) | Estrutura da Fase 1, contêiner da Fase 2 e ordem de carregamento dos scripts e estilos. |
| [dados.js](../assets/js/nucleo/dados.js) | Define `TableTopDados` com cenário, ações, objetivos, servidores fictícios e perguntas. |
| [motor.js](../assets/js/nucleo/motor.js) | Define `TableTop`, controla a tentativa em memória, aplica regras e expõe o adaptador usado pelas telas. |
| [participante.js](../assets/js/fases/participante.js) | Abertura, ambiente simulado, ações, histórico e resultado da Fase 1. |
| [interrogatorio.js](../assets/js/fases/interrogatorio.js) | Abertura da Fase 2, prontuário dos servidores, consultas, caderno, classificação e resultado da acusação. |
| [controle_animacao.js](../assets/js/interface/controle_animacao.js) | Ciclo das animações, indicadores, temporizadores e esperas canceláveis. |
| [bloqueio_animacoes.js](../assets/js/interface/bloqueio_animacoes.js) | Gerencia cliques e foco enquanto as cenas automáticas estão ativas. |
| [apoio_ui.js](../assets/js/interface/apoio_ui.js) | Contexto de áudio compartilhado, trilha sintetizada, efeitos, volume, orientações e integração visual. |
| [encerramento.js](../assets/js/interface/encerramento.js) | Cenas finais, créditos e reprodução de `assets/audio/happy.mp3`. |
| [relatorio_final.js](../assets/js/interface/relatorio_final.js) | Exibe o histórico, as evidências e a pontuação das duas fases da tentativa atual. |
| [participante.css](../assets/css/participante.css) | Tela inicial, ambiente simulado e Fase 1. |
| [interrogatorio.css](../assets/css/interrogatorio.css) | Investigação, prontuário, caderno e cores das classificações. |
| [cinematica.css](../assets/css/cinematica.css) | Apresentação das cenas animadas. |
| [apoio_ui.css](../assets/css/apoio_ui.css) | Orientações, controle de volume, destaques e encerramento. |

## Fluxo de execução

1. **Carregamento.** O HTML carrega os scripts clássicos na ordem declarada. `dados.js` precisa vir antes de `motor.js`. O controle de animação, o relatório, o encerramento e o apoio de interface são carregados antes dos scripts das fases. O bloqueio de animações é carregado por último.
2. **Fase 1.** `participante.js` inicia a tentativa e envia ações a `TableTop.requisicao()`. O motor controla tempo, objetivos, histórico e pontuação. Cada ação pode ser usada uma vez. A formatação destrói evidências e impede a passagem para a Fase 2.
3. **Fase 2.** `TableTop.fase2()` alterna as telas e chama `iniciarInterrogatorio()`. O motor sorteia o servidor infectado e distribui duas pistas justificadas para cada inocente. Cada consulta inédita custa 25 dos 1.000 pontos iniciais. A classificação e a acusação valem zero ponto de bônus. O gabarito é exibido depois da acusação.
4. **Resultado e encerramento.** A conclusão da investigação dispara o evento `tabletop:atividadeConcluida`, usado por `apoio_ui.js` para tocar a vinheta do resultado. Com uma acusação correta, a Fase 2 oferece **Avançar para o encerramento**. O botão chama `iniciarEncerramento()`, que disponibiliza o relatório via `mostrarRelatorioFinal()`.

## Contrato e estado

- `TableTop.requisicao()` recebe identificadores como `/api/estado/...` e `/api/fase2`, processa a chamada em JavaScript e retorna um objeto `Response`. Esses identificadores são contratos internos do navegador, sem requisições HTTP.
- O motor guarda o estado da tentativa. `TableTop.memoria` é um mapa auxiliar para as telas, usado para valores como o identificador do participante. Cada aba tem sua própria partida e recarregar a página descarta o estado.
- Os valores internos `frio`, `morno` e `quente` representam **Normal**, **Estranho** e **Suspeito**, respectivamente. Se alterar essa correspondência, revise o motor, a Fase 2, o CSS e o relatório em conjunto.
