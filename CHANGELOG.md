# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e versionamento [SemVer](https://semver.org/lang/pt-BR/).

## [3.6.0] - 2026-12-18

### Adicionado

- **Nuvem Fronteira** (`jogos/nuvem-fronteira.html`): jogo de inspeção de fronteira inspirado em Papers, Please, com conteúdo original. Você é o inspetor de compliance do Posto 07 e analisa cinco dias de plantão com quatro viajantes cada (20 casos), cada um com 🛂 passaporte, 📋 formulário de entrada e 📎 anexo técnico em abas.
- **Regras que evoluem por dia:** validade do passaporte, identidade e serviço adequado desde o Dia 1; criptografia em repouso para dados sensíveis (Dia 2), backup e recuperação de desastre para missão crítica (Dia 3), residência em `sa-east-1` (Dia 4) e suporte Business/Enterprise para missão crítica (Dia 5), com selo **NOVA** e destaque no Livro de Regras.
- **Decisão e motivo:** carimbo LIBERAR ou NEGAR com escolha obrigatória entre sete motivos de recusa; acertar a decisão com o motivo errado não paga. Casos-armadilha testam quando uma regra não se aplica, e um viajante acumula duas irregularidades (qualquer uma das duas fundamenta a recusa).
- **Guia rápido de serviços:** 22 finalidades ligadas ao serviço AWS correspondente, usado para validar a regra de serviço adequado.
- **Economia e relatório:** caixa inicial de R$ 40, R$ 8 por liberação correta, R$ 12 por recusa correta e custo de R$ 20 por dia; relatório educativo ao fim de cada turno com a explicação de cada caso e a regra do dia seguinte; avaliação final com revisão dos 20 viajantes, nota de corte de 70% e recorde em `localStorage` (`nuvemFronteiraBest`).
- Som sintetizado, pausa (botão, `P`/`Esc`), botão 🏠 ao hub, atalhos de teclado (`1–3`/setas, `A`, `N`, `Enter`) e painel ♿ (alto contraste, texto maior, reduzir animações).

### Alterado

- Hub com 22 atividades: **Nuvem Fronteira** ganhou aba e card em Arcade & Simulação; a contagem passou para vinte e duas atividades (vinte e um jogos + central de simulados).

## [3.5.0] - 2026-12-18

### Adicionado

- **Nuvem Masmorra** (`jogos/nuvem-masmorra.html`): roguelike por turnos com exploração procedural em três andares — Cripta de Custos, Catacumbas de Segurança e Núcleo de Arquitetura —, com salas e corredores gerados a cada run, névoa de guerra e permadeath.
- **Combate por turnos:** andar contra um inimigo ataca; Bugs 🐛, Vazamentos 💧, Botnets 🤖 e o chefe Caos 😈 (16 de vida, bloqueia o portal até cair) se movem a cada turno seu, e a defesa reduz o dano recebido.
- **Relíquias e itens:** ☕ Café (cura 3), 🗡️ Patch (+1 ataque), 🛡️ Firewall (+1 defesa), 💾 Backup (revive com metade da vida), 🗺️ Scanner (revela o andar) e 💰 Crédito (+25 pontos), com +4 de vida ao descer de andar.
- **Terminais CLF-C02:** três terminais 🔮 por andar com 30 perguntas (10 de Fundamentos/custos, 10 de Segurança/identidade e 10 de Arquitetura/operações). Acertar rende +25 pontos, +1 de vida e o selo do portal; errar custa 2 de vida e, se os três terminais forem usados sem selo, o primeiro reinicia.
- Placar de recorde (`localStorage`), diário de bordo, legenda, revisão das perguntas com explicação, pausa, telas de andar concluído e de resultado, som sintetizado e botão 🏠 ao hub.
- Acessibilidade: painel ♿ (alto contraste, texto maior, reduzir animações), foco preso em diálogos, `aria-live`, resumo do tabuleiro em `aria-label`, atalhos de teclado (setas/WASD, Espaço, P/Esc, 1–4 e Enter) e respeito a `prefers-reduced-motion`.

### Alterado

- Hub com 21 atividades: **Nuvem Masmorra** ganhou aba e card em Arcade & Simulação; a contagem passou para vinte e uma atividades (vinte jogos + central de simulados).
- No celular, a barra de abas do hub passou a rolar na horizontal em vez de quebrar em várias linhas, liberando espaço para o jogo aberto e mantendo a aba ativa visível.

### Corrigido

- **Jogo inteiro pausado ao trocar de jogo ou voltar ao hub:** o hub envia `nuvem:pause` ao iframe que sai da tela e `nuvem:resume` ao que volta. Além de silenciar trilha e efeitos (`AudioContext` suspenso), cada jogo congela a própria lógica — timers, cronômetros, loops de animação, hordas, clientes, patos, corrida, mineração e turnos do Dealer — e cancela a voz (TTS) ao pausar. O jogo só retoma quando é reaberto, sem perder o progresso. Ao ocultar a aba do navegador, o jogo ativo também é pausado e retomado ao voltar.

## [3.4.0] - 2026-12-18

### Adicionado

- **Nuvem Buckshot** (`jogos/nuvem-buckshot.html`): duelo de tambor inspirado em roleta russa e Buckshot Roulette. Você e o Dealer alternam disparos com cargas vivas e vazias; carga vazia em si mesmo mantém a vez e carga viva tira integridade.
- Três andares (Saguão, Sala de servidores e O Cofre), cada um com integridade própria e auditorias CLF-C02 sobre Fundamentos/custos, Segurança/identidade e Arquitetura/operações.
- Cinco itens utilizáveis no seu turno: Lupa 🔍 (revela a carga), Café ☕ (+1 integridade), Inversor 🔄 (vira a carga), Sobrecarga ⚡ (dano 2 na próxima viva) e Pular ⏭️ (descarta a carga e mantém a vez), com contadores e atalhos Q W E R T.
- **Auditoria de recarga:** quando o tambor esvazia, uma pergunta de 26 libera a recarga; acertar rende +1 item e 40 pontos, e a tela final revisa cada questão com a explicação.
- Placar de melhor pontuação (`localStorage`), diário do duelo, guia de itens e regras, tela de andar concluído, pausa, som sintetizado e botão 🏠 ao hub.
- Acessibilidade: painel ♿ (alto contraste, texto maior, reduzir animações), foco preso em diálogos, `aria-live`, atalhos de teclado (M, D, Q W E R T, P/Esc e 1–4) e respeito a `prefers-reduced-motion`.

### Alterado

- Hub com 20 atividades: **Nuvem Buckshot** ganhou aba e card em Arcade & Simulação; a contagem passou para vinte atividades (dezenove jogos + central de simulados).

## [3.3.0] - 2026-12-18

### Adicionado

- **Nuvem Defesa** (`jogos/nuvem-defesa.html`): tower defense de cinco faixas inspirado em Plants vs. Zombies. Plante seis serviços AWS (Créditos, EC2, S3, Lambda, CloudFront e Shield), colete créditos que caem do céu e segure cinco ondas de ameaças (Latência, DDoS, Vazamento, Apagão e o chefão Caos).
- Créditos ☀️ caem do céu e são coletados com clique ou toque; o serviço Créditos também gera 25 a cada 8 s. S3 vira parede, CloudFront desacelera, Lambda atira rápido e Shield explode em área sem poder ser comido.
- **Guardrails 🛡️ por faixa**: cada um limpa a faixa uma vez; se outro zumbi passar sem guardrail, a nuvem cai.
- Recarga própria por serviço no banco, modo 🧹 Remover, pausa (⏸, botão ou tecla P), preparação entre ondas com botão **Começar onda**, guia de serviços e ameaças, diário de bordo e tela final com revisão dos seis serviços.
- Navegação por teclado no tabuleiro (setas, Enter, Delete, 1–6, Esc e P), som sintetizado, botão 🏠 ao hub e painel ♿ (alto contraste, texto maior e reduzir animações).

### Alterado

- Hub com 19 atividades: **Nuvem Defesa** ganhou aba e card em Arcade & Simulação; a contagem passou para dezenove atividades (dezoito jogos + central de simulados).

## [3.2.0] - 2026-12-14

### Adicionado

- **Base curada de 500 profissões** → origem de experiência, consultada antes das palavras-chave: “gari”, “barman”, “atendente de SAC” e afins deixam de cair na regra genérica.
- **Até 3 profissões por pessoa**, compartilhadas entre as abas **Profissões** e **Habilidades livres**, com contador 0/3, limite, deduplicação e chips removíveis nas duas abas.
- **Até 3 sugestões de cargo de entrada** (⭐ principal, ☆ outras) no cartão e nos chips, votadas pela ordem e pela força de cada profissão; empate prioriza a origem mais forte.
- Cartão de entrada com 1 cargo principal + até 2 alternativas, cada uma com botão **Usar/Incluir**.
- Nova origem **Serviços gerais / limpeza e conservação**: gari, limpeza e conservação apontam para Cloud Operations (com preparo), com Infra e Suporte N1 como alternativas.

### Alterado

- A lista **Comece por aqui · Júnior** abre limpa, só com as sugestões, e revela as 14 portas em **Ver todas as portas (14)** / **Mostrar menos**.
- A escolha manual em “De onde você vem?” continua visível junto das sugestões, sem esconder o cargo escolhido.
- **Habilidades livres** passou a usar a mesma votação de profissões, com queda para as habilidades digitadas quando nada é reconhecido.
- **RH dividido**: folha, cargos/salários, benefícios e people analytics vão para dados; pessoas, cultura e treinamento vão para instrutoria.
- **Marketing** passa de UX para Produto, com UX e Dados como portas alternativas.

## [3.1.0] - 2026-12-12

### Adicionado

- **Nuvem Simulados** (`jogos/nuvem-simulados.html`): central com dez simulados curtos de 10 questões e cinco longos de até 65, cronômetro por prova, nota em %, aprovação a partir de 70% e comprovante exportável.
- Novo setor **Simulados & Provas** no hub, sempre exibido primeiro, com card e aba próprios.
- Modo estudo (✅/❌ e motivo por alternativa) e modo prova (correção só no final).
- Tela final com acertos, erros, brancos, nota, tempo, desempenho por domínio e exportação em `.txt`, cópia ou impressão/PDF.
- Mensagem motivacional, faltas para a nota de corte e domínio de foco quando o resultado fica abaixo de 70%.
- Suíte de 546 testes unitários embutida, acessível pelo botão 🧪 ou pelo final `#testes`.

## [3.0.0] - 2026-12-11

### Adicionado

- Onze novos jogos: Nuvem PetShop, Nuvem Psicólogo, Nuvem Birds, Nuvem Lingua, Nuvem Quest, Nuvem Beats, Nuvem Ponte, Nuvem Explica, Nuvem Miner, Nuvem Gênio e Nuvem Sketch.
- Hub setorizado automaticamente por `data-sector`: Arcade & Simulação, Quiz & Lógica, Criação & IA, Ritmo & Música, Idiomas & Comunicação e Carreira & Transferência.
- Modo arquitetura no Nuvem Sketch.
- Idiomas inglês, espanhol e francês no Nuvem Lingua.

### Alterado

- Os seis jogos anteriores foram atualizados para as versões atuais.
- O botão 🏠 dos jogos volta ao hub via `postMessage` (dentro do iframe) ou `../index.html` (aberto direto).

## [2.0.0] - 2026-12-10

### Adicionado

- Hub `index.html` com seleção por cards e abas, mantendo o estado de cada jogo em iframe.
- Seis jogos em `jogos/`: Nuvem Diner, Nuvem Chef, Nuvem Hunt, Nuvem Racing, Nuvem Builder e Nuvem Fashion.
- Painel de acessibilidade ♿ em todas as páginas (alto contraste, texto maior, reduzir animações), com preferências salvas em `localStorage`.
- Suporte a toque e layout responsivo auditado em 390×844.
- `.nojekyll` para publicar os HTMLs sem processamento do Jekyll.

### Alterado

- O repositório passou de `nuvem-diner` para `nuvem-games-clf-c02`.
- O `index.html` agora é o hub; o Diner virou `jogos/nuvem-diner.html`.
- O botão 🏠 dos jogos volta ao hub via `postMessage` (dentro do iframe) ou `../index.html` (aberto direto).

## [1.0.0] - 2026-12-05

### Adicionado

- Nuvem Diner: jogo de atendimento estilo Penguin Diner para fixação de serviços AWS no nível CLF-C02.
