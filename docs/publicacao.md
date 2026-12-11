# Publicação na Vercel

A versão web está em [tabletop-two-phi.vercel.app](https://tabletop-two-phi.vercel.app/). Para publicar o projeto em outro ambiente Vercel, importe o repositório Git e use a raiz como diretório do projeto.

| Campo | Valor |
| --- | --- |
| Framework Preset | `Other` |
| Root Directory | Raiz do repositório, onde está `index.html` |
| Build Command | Vazio |
| Output Directory | `.` |
| Install Command | Vazio |
| Environment Variables | Nenhuma |

O [vercel.json](../vercel.json) define a publicação estática a partir da raiz. Mantenha `index.html` e `assets/` na estrutura relativa esperada pelo navegador. Em um projeto conectado ao Git, as alterações enviadas à branch de produção configurada na Vercel geram novas publicações para o domínio do projeto.

Antes de divulgar uma publicação, abra o domínio de produção em uma janela privativa. Confirme o acesso público e siga o [roteiro de verificação](desenvolvimento.md#roteiro-de-verificação). Confira se você tem autorização para distribuir a gravação incluída no encerramento.
