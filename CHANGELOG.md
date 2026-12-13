# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e versionamento [SemVer](https://semver.org/lang/pt-BR/).

## [3.2.0] - 2026-12-13

### Adicionado

- **Nuvem Ponte · cargos de TI**: nova área **Tecnologia** com 17 cargos em quatro trilhas: suporte e infraestrutura, desenvolvimento, dados e produto/design.
- Seletor **“De onde você vem?”** com 12 origens (atendimento, administração, infraestrutura, dados/finanças, segurança, design, saúde, direito, educação, vendas, construção e TI).
- Destaque com ✨ dos cargos próximos da experiência anterior e sugestão automática do cargo principal, já com perfil AWS, pontes, trilha e projeto.
- Perfis e serviços AWS específicos por cargo (front-end, back-end, full-stack, mobile, QA, DevOps/SRE, segurança, dados, BI, engenharia de dados, DBA, UX/UI, produto, tech lead e arquitetura).

### Alterado

- Hub: card do Nuvem Ponte atualizado para **5 áreas** e **cargos de TI**.
- README: tabela e seção do Nuvem Ponte atualizadas.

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
