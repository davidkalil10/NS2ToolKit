# Histórico de versões

## 0.1.12 — 28 de novembro de 2026

- Atualiza o pacote homebrew para **kaiHEN 20261127.1** (`hbmenu`, `OunceShell` e bibliotecas compartilhadas `/kaihen/lib/*.so*` com suporte a homebrews linkadas dinamicamente e limpeza automática do `ldr:ro`).
- Adiciona suporte ao novo layout `sdcard/` da release do kaiHEN em `Preparar-Kaihen.ps1`, `painel-kaihen.cjs` e `painel-kaihen-held.cjs`, mantendo compatibilidade com o layout legado.
- Preserva o host Windows, o fluxo 4/4 e os módulos de saves, backups e FTP.

## 0.1.11 — 21 de novembro de 2026

- Atualiza o pacote homebrew para kaiHEN 20261117.1; reconexão 4/4 e reativação do hbmenu confirmadas no console.
- Centraliza versão, origem, hashes, fontes e perfil de integração em `kaihen-config.json`.
- Adiciona `Atualizar-Kaihen.ps1` para preparar e verificar arquivos no PC, sem operações no console.
- Valida downloads temporários e extração em pasta nova antes de aceitar o cache.
- Mostra a versão do kaiHEN na janela e registra versão/configuração usada na sessão e no portátil.
- Preserva o host Windows, o fluxo 4/4 e os módulos de saves, backups e FTP.

## 0.1.10 — 15 de novembro de 2026

- Centraliza a conexão na tela inicial. **Ativar Homebrew** fica disponível após 4/4 mantido e usa a mesma sessão, sem pedir LOAD/RUN/REMOVE/START novamente.
- Preserva a janela guiada: aguardar HEN, orientar o fechamento de SmileBASIC sem reiniciar, aguardar o encerramento do host e explicar a abertura de um jogo nativo de Switch 2 com R para entrar no hbmenu.
- Adiciona transição exclusiva FS → frontend RO kaiHEN → HEN, com verificação de capacidade, trava compartilhada, PID do RO anterior, releitura do pacote e verificação nativa do bootstrap. Requer uma conexão nova aberta por esta build.
- Conserva o mecanismo de aquisição FS anterior, acrescentando ao endpoint os comandos de pacotes/arquivos do fork kaiHEN. Transição pela mesma conexão 4/4 e abertura posterior do hbmenu confirmadas no console.
- Corrige a leitura da prova FS: valida restauração nas duas tentativas do registro detalhado, eliminando o bloqueio incorreto antes da ativação.
- Mantém o registro de falhas de limpeza após fechar o SmileBASIC; a sessão ativada não pode voltar a backups ou FTP antes de reiniciar.

## 0.1.9 — 15 de novembro de 2026

- Adiciona **Homebrew / kaiHEN** à janela principal, com aquisição própria, host isolado e pacote oficial kaiHEN 20261114d verificado. Inclui hbmenu e OunceShell; não exige compiladores no PC de uso.
- Ativação e abertura do hbmenu confirmadas no console. Execução de homebrews pelo launcher e Netloader continuam em validação; não há conversão automática de NROs de Switch 1.
- Remove a exigência de tamanhos iguais na restauração de saves existentes, tanto no console quanto para arquivos locais editados. Mantém pré-backup automático, plano confirmado, ajuste de tamanho, commit e releitura integral.
- Recuperação do FireRed após save do Zelda: 8 KiB → 128 KiB, com gravação, integridade e carregamento no jogo confirmados. Não cria nem remove arquivos de save.
- Documenta o fluxo manual validado de mods GBA e preserva o assistente GBA como aplicativo separado, ainda em teste. Não integra mods GBA à janela de backups.
- Inclui fontes, revisões, receitas de compilação e licenças dos componentes kaiHEN no portátil.
- Reúne a opção experimental de sobrescrita de arquivos comuns do SD desenvolvida na 0.1.8; permanece desativada por padrão, com pré-backup e sem escrita nas vistas Jogos/Saves/Interno do FTP.

## 0.1.8 — build de teste, escrita no console pendente

- Adiciona opção separada para substituir arquivos comuns do SD, desativada por padrão e disponível somente com envio habilitado.
- Recebe o envio inteiro no PC, salva a versão anterior em pasta configurável e confere o backup antes de qualquer alteração no SD.
- Ajusta o tamanho, grava uma única vez, faz flush e compara tamanho/SHA-256 por releitura; aceita arquivos maiores, menores e vazios até 1 GiB.
- Preserva backup e relatório em falhas, sem repetição automática de escrita nem promessa de rollback após erro incerto.
- Bloqueia gravação na pasta Nintendo do SD e mantém Jogos, Saves e Interno somente leitura. Exclusão e renomeação continuam indisponíveis.
- Testes locais cobrem cancelamento, falta de espaço, destino alterado, erros de redimensionamento/escrita, FTP e WinINet. Validação real ainda necessária.

## 0.1.7 — 9 de novembro de 2026

- Adiciona raízes virtuais **Jogos** e **Saves** ao FTP, com nome do jogo e ID, somente leitura e download.
- Abre arquivos sob demanda, mantém apenas uma seção/save ativo e preserva a distinção entre usuário, índice e arquivo de save.
- Reaproveita a preparação de acesso ao conteúdo licenciado dos backups de jogos; não modifica arquivos do jogo nem restaura saves pelo FTP.
- Primeira validação em console: inventário, save do FireRed, controle, ExeFS e leitura com retomada de RomFS; desmontagem e saúde da sessão confirmadas.
- Manuais de atualizações ficam indisponíveis neste modo. Outros conteúdos e jogos mantêm suas limitações próprias de montagem.
- Gerar NUP identifica automaticamente backups com manifesto/TARs e pastas copiadas pelo FTP; mantém a mesma escolha de pasta na interface.
- Confere identidade, layout e integridade da pasta extraída, preserva todos os arquivos e recusa entradas ainda não suportadas antes de ler conteúdos grandes.
- Inclui leitura limitada dos títulos NACP comprimidos, com nome, publicadora e ícone. Ensaio do FireRed copiado por FTP aprovado; 29 testes cobrem os dois formatos, metadados e equivalência de conteúdo.

## 0.1.6 — 8 de novembro de 2026

- Adiciona **Arquivos / FTP**, com botão Montar/Desmontar e abertura do endereço no Explorer.
- Navegação e download no SD e na partição interna USER, conforme os armazenamentos que abrirem.
- Envio opcional de arquivos e pastas novos ao SD, sem sobrescrever ou apagar; verificação de tamanho e hash por releitura. Memória interna somente leitura.
- Ponte FTP local, operações serializadas, bloqueio de operações concorrentes e encerramento com limpeza dos recursos.
- Montagem e navegação FTP confirmadas em console real; listagem de SD e USER conferida. Jogos e saves ainda aparecem na organização do armazenamento, sem montagem por título.

## 0.1.5 — 7 de novembro de 2026

- Adiciona restauração de arquivos de save existentes, do mesmo tamanho, com seleção da pasta e do jogo/usuário lido do console.
- Prepara automaticamente os arquivos editados e faz pré-backup antes da confirmação de escrita; preserva o manifesto de origem.
- Confere identidade, estado atual e hashes, faz um único commit e verifica os arquivos por releitura antes de declarar sucesso.
- Não altera aquisição do FS, não cria nem apaga arquivos no console e não repete escritas incertas.
- Restauração do FireRed validada em console real: arquivo editado substituído, commit, releitura e limpeza confirmados, com funcionamento do save confirmado no jogo. Outros jogos ainda precisam de validação própria.

## 0.1.4 — 7 de novembro de 2026

- Converte DLC base de versão zero em pacotes NUP addon, preservando IDs, arquivos e metadados. Outros programas e atualizações de DLC continuam recusados.
- Verifica todos os layouts antes dos hashes e mostra bytes/percentual durante a conferência, extração, verificação, comparação da origem e hash final.
- Informa também o tamanho gravado durante a compactação de arquivos grandes, sem estimar um tamanho final ainda desconhecido.
- Verifica conteúdo raw/zstd em blocos, evitando carregar arquivos grandes inteiros na memória. Inclui testes de integridade, identidades de DLC, cancelamento e recusa antecipada.
- Reúne os perfis de diagnóstico/compatibilidade e a recuperação de sessão desenvolvidos nas revisões 0.1.2 e 0.1.3. Split Fiction foi exportado sem manuais; o dump do Legends Z-A e a execução do NUP de Split Fiction nos emuladores continuam pendentes.

## 0.1.3 — experimental, em validação

- Conserva a causa nativa das recusas de montagem e permite continuar após CodeFS 0x408 somente com limpeza e saúde da sessão confirmadas.
- Registra temporariamente o arquivo selecionado para abrir CodeFS secundário e restaura a seleção anterior, sem usar a alteração do mapa de programas do FS nesse caminho.
- Reproduz em testes a recusa observada no Z-A, a preservação da sessão e a restauração da seleção em sucesso e erro.
- Validação em console: após a recusa de CodeFS no Z-A, a mesma sessão permitiu diagnóstico e exportação do Split Fiction sem manuais (13 TARs, 74,2 GB). A montagem secundária do Z-A continua pendente.

## 0.1.2 — experimental, em validação

- Corrige a leitura das mensagens finais dos processos na interface, evitando falhas aparentes quando a confirmação chega junto do encerramento.
- Inventário de base/atualizações/programas sem montagem e registros de chamadas durante a preparação.
- Perfil completo preservado; perfil optativo sem manuais e com abertura direta dos programas secundários, ainda pendente de teste no console.
- Escopo selecionado e omissões registrados no manifesto e no relatório NUP.

## 0.1.1 — 6 de novembro de 2026

- Preserva a sessão após recusa conhecida de conteúdo, quando a limpeza e a saúde dos endpoints são confirmadas. Timeouts e estados incertos continuam bloqueados.
- Lembra separadamente os destinos de jogos e saves entre janelas e reinícios do assistente.
- Corrige os identificadores TLV do adaptador NUP para a especificação v1 e inclui ícones, nomes localizados, versão e publicadora quando disponíveis no controle do próprio backup.
- Adiciona testes de recuperação da sessão, preferências e metadados binários independentes dos identificadores da biblioteca.

## 0.1.0 — 6 de novembro de 2026

Primeira release pública do NS2ToolKit para Windows x64.

- Assistente ns2jb com acompanhamento das quatro etapas e sessão RPC mantida aberta.
- Backup de jogos com OunceCake e detecção do IP do console pela conexão inicial.
- Backup de saves somente leitura, validado em console real, com nome do jogo e ID nas pastas.
- Geração e verificação de NUP pela interface, com comparação do conteúdo de origem.
- Distribuição portátil com Node, Python, compressão, bibliotecas nativas, fontes e licenças.
- Diagnóstico de falhas, preservação de cópias incompletas e bloqueio após limpeza incerta.

Restauração de saves, FTP dedicado e HBLauncher ainda não estão incluídos. Alguns conteúdos apresentam falhas conhecidas de preparação; a aquisição do FS permanece sensível à temporização. Consulte o README e a documentação antes de iniciar.
