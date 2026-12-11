# TableTop

TableTop é um jogo educativo de resposta a incidentes. Na primeira fase, você toma decisões para conter um incidente em uma máquina simulada. Na segunda, investiga três servidores fictícios e registra evidências. Ao identificar corretamente o servidor comprometido, você pode avançar para o encerramento e consultar o relatório.

## Jogar pela web

Abra o [TableTop na Vercel](https://tabletop-two-phi.vercel.app/) e clique em **Começar**.

## Jogar localmente

1. Clone o repositório ou baixe o ZIP pelo menu **Code → Download ZIP** no GitHub. Se baixar o ZIP, extraia todo o conteúdo.
2. Na pasta do projeto, abra `index.html` no Chrome, Edge ou Firefox atualizado. Mantenha a pasta `assets/` ao lado de `index.html`.
3. Clique em **Começar**. O primeiro clique habilita o áudio e o ícone de volume permite silenciá-lo.

Para clonar pelo terminal com Git instalado, execute os comandos abaixo.

```sh
git clone https://github.com/elyzel/TableTop---Web.git
cd TableTop---Web
```

O jogo roda no navegador, inclusive offline depois de baixado. A partida fica na memória da aba. Recarregar ou fechar a página apaga o progresso, as anotações e o relatório.

## Documentação para desenvolvedores

| Documento | Conteúdo |
| --- | --- |
| [Arquitetura](docs/arquitetura.md) | Estrutura de pastas, responsabilidades dos arquivos e fluxo da partida. |
| [Desenvolvimento](docs/desenvolvimento.md) | Requisitos do navegador, prévia HTTP local, manutenção e roteiro de testes. |
| [Publicação](docs/publicacao.md) | Configuração estática da Vercel e verificação da versão publicada. |
