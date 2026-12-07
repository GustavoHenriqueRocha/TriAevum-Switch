# Histórico do estado do TriAevum (OoT3D e ctr-recomp), até 04/12/2026

Texto original, sem edição, retirado de projetos/triaevum/estado.md do ai-memory em 07/12/2026 ao compilar o estado (limite 4 KB). O diário do MM3D foi para o repo MM3D-Switch (docs/pesquisas/2026-12-07-historico-do-estado-mm3d.md).

## Foco (antigo)
- Market resolvido em 13/11: filtro de textura não-chão da grama (integra-john-2 5132a006), Market
  53,8 → 59,4 fps (mín 44,6 → 57,7), Kakariko 60 (repo: docs/pesquisas/2026-11-13-queda-guest-span-vfp.md).
- Grama DESLIGADA (Gustavo 13/11, "não vou gastar tempo nisso"): config/grass = off no SD; código no
  integra-john-2 até 7826c82d (repo: 2026-11-13-grama-desligada.md, 2026-11-13-portar-grama-pc-deko3d.md).
- Do John (13/11) entraram só a câmera livre que para nos pisos (e35456dd) e o seletor do D-pad segurando A
  (acc809de + ebb5d35d), testados no Switch (NRO camera-seletor); sombra e 0.2.4 fora (essência do jogo).
- O fork do John (JohnUzoka/TriAevum-Switch, v0.2.6 em 14/11, credita o nosso) circula pelo pack CNX
  (repo: 2026-11-16-port-oot3d-no-cnx.md).
- Em paralelo, conversor ctr-recomp: SM3DL jogável na W1-1 (render, som, saves, PiP); MK7 entra na corrida.

## Em uso (entradas não-MM3D e mistas)
- 27/11 17:00 FIM DO DIA. Para amanhã:
  - OoT3D 1.0.3 já no Switch (NRO 152528447, pack junto 35876096 no SD; reserva 1.0.0.nro.old; logs/deko3d_shaders antigos em deko3d_shaders.antigos-27-11). Falta teste rápido no console e `switch_release.py promover` (oot3dre-pessoal e público, `--repo GustavoHenriqueRocha/TriAevum-Switch`, out ~/oot3d-work/rel-1.0.3).
  - MM3D bisseção: b5983d1d (texturas) guest 24,19 vs 25,05 da 3b86e317 → a piora é da c29fa667 (plano); investigar mesmo com chaves desligadas. NRO ativa no Switch = b5983d1d.
  - Branches no mm3d (privado), sem revisão final/console: mm3d-minimapa (54dee469, minimapa 1,5x padrão) e mm3d-import (896fbe45, importação do dump + mods/ptbr + camada/fonte + zip ~/oot3d-work/conv/mm3d-release/mm3dre-0.1.0-switch.zip, NRO 47b7172e). Juntar na mm3d-tour, NRO, teste no console (importação do zero), depois release do MM3D.
  - Menu novo (abas do upstream, só nossas opções): PAUSADO 27/11. mm3d-menu = bac21b36 (no remote mm3d): biblioteca + integração no MM3D (abas VÍDEO, CONTROLES, JOGO + "Opções avançadas" = painel antigo), testes de host ok, guardas 313/313; falta compilar a NRO (Ryzen, pasta própria) e testar no console (texto, atlas Fira, B solto). OoT3D (oot3d-menu) não começou. Detalhe em docs/pesquisas/2026-11-27-menu-novo-do-upstream.md.
  - Vigia do Windows Temp no Ryzen: RESOLVIDA 27/11, quem cria as tmp* é o FlareSolverr (detalhe em global/maquinas/ryzen.md).
  - Lab do MM3D: corrigir `gameplay` aceitar a tela-título (exigir o Link), teste antes.
- 27/11 16:55 release v1.0.3 (build 4, canal test/pré-release) no oot3dre-pessoal e no TriAevum-Switch público (alvo bba20ce7 = generico-john + README): NRO generico-john 004af276, pack junto com o do John (4795, md5 8247b5bb; a 1.0.2 tinha saído com o v10 de 2255). Falta: NRO 1.0.3 no Switch, teste no console e `switch_release.py promover` nos dois. Os 2 shaders em logs/deko3d_shaders/ são sobra de 12-24/11 (já no pack).
- 27/11 15:50 repo público TriAevum-Switch: switch-port = integra-john-2 4fada9f6 (README próprio em pt-BR com 4 prints do Switch e créditos; CLAUDE.md com a regra nova); release pública v1.0.2 (mesmos arquivos da privada, SHA256 conferidos, alvo 2aea548a) https://github.com/GustavoHenriqueRocha/TriAevum-Switch/releases/tag/v1.0.2. Atualizador do console ainda lê o oot3dre-pessoal. MM3D: tour só com o fill (f106f9ed) 25,82 ms de guest médio (d46d79f1 22,74/24,89; c29fa667 27,70 desligadas/28,31 ligadas): caminhos rápidos pioram, causa não achada; d46d79f1 voltou a ativa no Switch. OoT3D generico-john 9b0daafb em build no Ryzen (JOBS=4, subagente).
- 24/11: no Switch só fica `oot3d_native_game.nro` (1.0.0, 152434239 B, tem o lab). A reserva `oot3d_native_game.p7e.nro` (NACP "OoT3D [saves-ff4fc3b8]", 149216374 B) saiu a pedido do Gustavo; backup em ~/oot3d-work/oot3d_native_game.saves-ff4fc3b8.nro. Pack do OoT3D no SD = o nosso + 2540 shaders do John (35876096 B; o anterior é shadercache/deko3d.antes-john.pack).
- No Switch: base p7e + pack v9 (2195 shaders); NRO ativa = 1.0.0 build 1 (17/11, release v1.0.0 STABLE em oot3dre-pessoal, testada no console; reserva grama-metade em .nro.old) — antes grama-metade (NACP "OoT3D [grama-metade]",
- 17/11 tarde: v1.0.1 build 2 e v1.0.2 build 3 (integra-john-2 2aea548a) publicadas como PRÉ-RELEASE em oot3dre-pessoal; estável segue v1.0.0. envio do NRO cancelado: o Gustavo atualiza pela aba Atualizações (canal Teste). Falta o teste do Gustavo para promover a 1.0.2. Pesquisa: docs/pesquisas/2026-11-17-codigo-morto-port.md.
  conferido pelo FTP em 17/11), reserva p7e (md5 43a6714c,
  cópia em ~/oot3d-work/oot3d_native_game.p7e.nro). config/lighting = native, config/grass = off.
- Console (FTP 17/11, IP 192.168.3.54): cnx.txt 22.5.0-4, package3 do grupo 1.11.0/1.11.1 (cabeçalho 00500a00; 1.11.2 = 00600a00, 1.12.x = 00700a00); a "atualização" de 17/11 não aplicou o CNX 23.5.0-2. FW 23.5: frame-tap com crash aberto (#83, #87).
- 17/11: o item do CNX Updater é o v0.1.0 do John (pack 1626112 B, mesmo sha) e instala em /switch/oot3dre, a mesma pasta do nosso; instalação pela metade trocou deko3d.pack e topscreen_ui.json: desfeito do backup ~/Documentos/backup-switch-2026-11-17 (hash conferido). Não instalar port do CNX por cima.
- Build pesado no Ryzen (WSL 6 GB/6 processadores e `-j 6` desde 24/11 17:05 por ordem do Gustavo, backup C:\Users\Flavin\.wslconfig.antes-6proc; antes JOBS=3 desde os BSODs de 13/11; ver global/maquinas/ryzen.md).

## Pendências (entradas não-MM3D)
- [ ] John: o PR #6 (toque) segue sem rebase desde 10/11. Candidatos do fork dele, todos com conflito no
  deko3d: cópias de textura crua (48eab28c + e1198bac: cutscene final travada, lag no chefe final), meia-quadro
  do Full 60 (336f2650), Joy-Con ao reconectar (5936f085, não pesa no Lite). Aguardando ele escolher.
- [ ] `enviar-switch.sh` manda a 10 MB/s (regra: 5) e chama um rotular_nro.py que só existe no topscreen-3.0.
- [ ] Crash do tour grama-pc (12/11): falha A32 pc=0x002C09D4, logs em ~/oot3d-work/bench/grama-pc-crash/.
  Market guest 14,9 ms desde a mescla do John; WaitSynchronizationN do John pendente.
- [ ] Gustavo testar jogando: p7e (Din's Fire, templos MQ, logs/deko3d_shaders) e patch PT-BR + upscale
  (`~/oot3d-work/ptbr/pack/itens.sh on|off`, desde 30/10). Saves seguros: testar no slot 1, nunca o save MQ.
- [ ] Bug HUD/pause no Prelude of Light (06/11, repo: 2026-11-06-song-of-time-hud-pause.md): parado, ele
  testa de novo; reprodução no Eden só se ele pedir.
- [ ] p7e: regerar o C++ no próximo build dela com a tradução mais barata nas 5 VFP (decisão 06/11).
- [ ] ctr-recomp: ligar discover() no build no lugar do CSV manual e testar o boot do OoT3D.
- [ ] SM3DL: W1-1 a 29,8 q/s sem VSync (1203e2ee); docs/pesquisas/2026-11-06-sm3dl-*.md. Capturas de cada
  rodada (só a tela do jogo, a pedido dele) em ~/oot3d-work/conv/sm3dl/progresso/<data>_<commit>_<assunto>/folha.png.
- [ ] MK7 (Ryzen /root/agentes/conv/mk7; janela só no notebook, ~/oot3d-work/mk7): corrida ok, release O2
  20,5 fps. Cai por falta de geometry shader (~vblank 7000): aguarda decisão do Gustavo; recomendação
  pular agora e GS na CPU depois (docs/pesquisas/2026-11-10-mk7-*.md). Teste na janela entra na pista com
  --disable-audio.
- [ ] Issues de 06/11 aguardando resposta: coccofresco/TriAevum#135 e JohnUzoka/TriAevum-Switch#1.
- [ ] NotRexed (Switch→PC): só se o Gustavo pedir.

## Não repetir
- Sem overclock não vale investir (27–28 fps a 1020/307), decisão de 26/10.
- Áudio adiado, pgo5o e NRO descoberta (CPU +4 %): superados pela p7e (docs/pesquisas e DEKO3D_PROGRESSO.md).
- Guarda de heap (p6r–p6u): a "corrupção" era uma linha repetida de sessão antiga.
