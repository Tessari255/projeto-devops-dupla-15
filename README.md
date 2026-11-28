# Projeto DevOps: dupla-15

Site: https://tessari255.github.io/projeto-devops-dupla-15/ (status em /status.html)
Imagem: ghcr.io/tessari255/projeto-devops-dupla-15

## O fluxo completo
1. O código é alterado no Codespace e enviado com `git push` para a main.
2. O GitHub Actions roda o CI e os testes (pytest); se falharem, nada é publicado.
3. Com os testes verdes, o fluxo do Pages gera o `status.html` (commit, hora, testes) e publica o site.
4. Ao criar e enviar uma tag `v*`, o fluxo "Publicar imagem" testa de novo, constrói a imagem com a versão da tag e publica no ghcr.io.
5. Em qualquer máquina, `docker pull` + `docker run` colocam essa versão no ar, e o campo `versao` de `/saude` diz qual é.

## Linha do tempo
- v1: primeira imagem publicada, API em `/saude` com `versao: v1`. O primeiro envio ao ghcr.io falhou com `denied`; ao reexecutar o mesmo job ele passou.
- v2: "refatoração" que mudou a porta do `app.run` para 5016. CI, Pages e publicação da imagem ficaram verdes, mas o contêiner (mapeado em 5015) deu `Connection reset by peer`, e os logs mostravam a API em 5016.
- v3: o commit da porta foi desfeito com `git revert`; a API voltou a escutar na 5015 e `/saude` respondeu `v3`. O rollback operacional para a v1 levou cerca de 0,8 s (0,79 s e 0,76 s nas duas medições).

## O que os testes não pegaram
Os testes usam o cliente de teste do Flask, que nunca abre a porta real nem roda o contêiner, então não notaram a mudança de porta. Eu verificaria isso com um teste de fumaça no fluxo: subir a imagem recém-construída com `docker run` e fazer `curl` em `/saude` na porta esperada antes de publicar.

## Quem fez o quê
**Gabriel (aluno A, dono do repositório, porta 5015, mensagem "Olá da dupla 15"):** criou a página de status que roda os testes antes de publicar (passo 2), conferiu que a imagem do ghcr.io estava pública e reexecutou o job que tinha falhado (passo 5), fez o rollback no repositório com `git revert` e publicou a v3 (passo 10) e escreveu a primeira parte deste README.

**Ana Júlia (aluna B, colaboradora, porta 5015):** adicionou ao Dockerfile as linhas `ARG` e `ENV` para a API ler a versão e criou o fluxo que publica a imagem no ghcr.io a cada tag `v*` (passo 3), publicou a v1 (passo 4), simulou a falha publicando a v2 com a porta trocada para 5016 (passo 7), mostrou que o `curl` da v2 falhava e que os logs apontavam a porta errada (passo 8) e fez o rollback operacional para a v1 em cerca de 0,8 s (passo 9).
