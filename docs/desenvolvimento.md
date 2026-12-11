# Desenvolvimento do TableTop

## Requisitos e dependências

O projeto usa HTML, CSS e JavaScript nativos. Para jogar, use Chrome, Edge ou Firefox atualizado, com JavaScript habilitado.

| Recurso | Uso no jogo |
| --- | --- |
| DOM e eventos | Renderização das telas, interação e transições entre fases. |
| Web Audio API e `Audio` | Trilha sintetizada, efeitos e reprodução do MP3 no encerramento. O áudio depende de uma interação inicial. |
| `Response.json()` | Respostas do adaptador local consumido pelas telas. |
| `structuredClone()` | Cópia dos dados do cenário e das respostas do motor. |
| `crypto.randomUUID()` | Identificador de cada tentativa da Fase 2. A API requer um contexto seguro, como um endereço de loopback (`127.0.0.1` ou `localhost`) ou HTTPS. |

Node.js, npm, Python, Docker e serviços de backend são dispensáveis para jogar. Git é necessário apenas se você escolher clonar o repositório. Os scripts clássicos e os caminhos relativos permitem abrir o jogo por `file://` no navegador.

## Prévia HTTP opcional

Se você já tem Python 3 instalado, execute o comando abaixo na raiz do repositório.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Abra [http://127.0.0.1:8000/](http://127.0.0.1:8000/) e encerre o servidor com **Ctrl+C** quando terminar. Use `python3` se esse for o nome do executável no seu sistema.

## Alterações comuns

| Alteração | Onde editar |
| --- | --- |
| Cenário, objetivos, perguntas e fichas dos servidores | [dados.js](../assets/js/nucleo/dados.js). Preserve os identificadores referenciados pelo motor e pelas telas. |
| Pontuação, condições de avanço e validação de ações | [motor.js](../assets/js/nucleo/motor.js). Atualize os textos da interface se a regra exibida mudar. |
| Aparência e animações | [assets/css/](../assets/css/). Parte dos estilos dos componentes dinâmicos é criada pelos scripts. |
| Trilha e efeitos das fases | [apoio_ui.js](../assets/js/interface/apoio_ui.js). |
| Música e créditos do encerramento | [encerramento.js](../assets/js/interface/encerramento.js) e [assets/audio/](../assets/audio/). Ao trocar a gravação, atualize os créditos e, se necessário, o caminho do arquivo. |

## Roteiro de verificação

1. Abra o jogo por `index.html` e, se a alteração afetar caminhos ou carregamento, repita em uma prévia HTTP. Confira o console do navegador e o carregamento dos recursos.
2. Clique em **Começar**, confirme o áudio e alterne o volume. Na Fase 1, teste ações, histórico, objetivos e avanço. Em uma tentativa separada, confirme que a formatação bloqueia o acesso à investigação.
3. Na Fase 2, consulte uma evidência, verifique a resposta e o desconto de pontos, classifique a evidência e registre uma anotação. Confira o caderno.
4. Em tentativas separadas, confira o resultado e o reinício depois de uma acusação errada. Com uma acusação certa, avance para o encerramento e abra o relatório das duas fases.
5. Confira a interface em uma janela estreita e confirme que recarregar a página limpa a tentativa.
