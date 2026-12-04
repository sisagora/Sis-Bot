# Changelog

## 1.6.4 — 04/12/2026
- **Liberar do respawn pela simulação:** a ordem `frota_respawn` não usa mais `start + respawnTime` em segundos (errado: a SOMBRA tinha respawnTime 196 e o jogo só liberou entre 87 e 131 min depois). Antes de assinar, simula a `respawnToLoadingBay`; com o erro 6079 (RespawnTimeNotElapsed) responde "o jogo ainda não liberou" sem enviar nada.
- **Código do erro nas respostas:** quando uma transação falha com erro de instrução, a resposta da ordem leva o resumo com o código do programa (ex.: `RespawnToLoadingBay — erro RespawnTimeNotElapsed (6079)`), em vez de só "ERROR: Ix Error".

## 1.6.3 — 03/12/2026
- **Frota destruída é liberada sozinha:** ordem nova `frota_respawn`. Quando uma frota com tarefa é destruída (à mão no jogo ou não) e o tempo de respawn termina, o Sis-Bot manda liberar a frota na doca da starbase central da facção (`respawnToLoadingBay`) e a tarefa segue dali. O script confere o estado e o tempo na blockchain antes de assinar; frota que não está em respawn é recusada.

## 1.6.2 — 03/12/2026
- **Ordem vencida não roda mais:** uma ordem do cérebro que ficou 20 min ou mais esperando na fila da frota (atrás de outra que não terminou) é recusada ("ordem vencida") em vez de executada horas depois. A execução que estoura o prazo também não começa salto novo. Em 03/12 a SOMBRA executou às 16:35 um "ir para [1,-12]" das 11:19 e ficou sem combustível para voltar à base.
- **Combustível da volta:** no `frota_mover` do Prospectar o cérebro manda as starbases da base (`volta`); a frota só sai se o tanque, lido na blockchain, der a ida e a volta do destino até a base mais barata (+2%). Antes só a ida era conferida. A recusa devolve o tanque lido ao cérebro.

## 1.6.1 — 03/12/2026
- **Tripulação da missão Crafting não fica mais presa:** a ordem `frota_craftar` que pede a coleta e recebe "ainda não terminou" (ou falha antes de embarcar) solta na hora a guarda da tripulação da missão. Antes a guarda valia 10 min a cada pedido e os trabalhos de crafting (craft1…) ficavam em "Waiting for crew" com tripulação livre na starbase (03/12, PHTM-1: 895 livres, o script contava 750).
- **Endereço do dashboard:** o script fala com `https://sis-agora.com/dashboard/bot.php` e o `@connect` passou a ser `sis-agora.com` (antes `clashofiris.com`). Na primeira sincronização o Tampermonkey pode pedir para permitir o domínio novo.

## 1.6.0 — 26/11/2026
- **Fuel no tanque aceito em qualquer tarefa:** a ordem `frota_carregar` que leva só Fuel para o tanque de combustível (`tanque`, sem nada no porão) passa a valer em qualquer tarefa (Abastecer, Garimpar, Prospectar…) e em qualquer starbase onde o reabastecer vale (das rotas ou da sua facção). Antes o script a recusava ("item fora das rotas aceitas") quando o Fuel não era item das rotas, e o cérebro do Sis-Bot não conseguia pôr a quantidade exata de combustível conferida na blockchain: em 26/11 a [EC] Kram Log ficou parada em MRZ-5. Nada sai da conta: o Fuel do jogador na starbase vai para o tanque da própria frota.

## 1.5.9 — 25/11/2026
- **Scan com piso de CU:** se a simulação do ScanForSurveyDataUnits der menos de 100 mil CU, o limite pedido é no mínimo 200 mil. Em 25/11 17:46 a simulação deu 29.659 CU, o limite saiu 69.659 e o scan falhou por "CU esgotado".
- `@namespace` passou de `https://sis-agora.realstudio.com.br/` para `https://sis-agora.com`.
- `@require` das bibliotecas aponta para este repositório (`lib/`), com os mesmos sha256 (antes: ImGroovin/SAGE-Lab-Assistant).
- RPC padrão do script: somente o RPC oficial do Star Atlas (os do dashboard e os do usuário continuam valendo por cima). Texto do painel corrigido (citava Ironforge/Helius).
- A partir desta versão o arquivo do script é a própria fonte (a pasta `fonte/` do projeto local ficou desatualizada desde a 1.5.1).

Versões anteriores (1.0.0–1.5.8) ficam só no projeto local.
