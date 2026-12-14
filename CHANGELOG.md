# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e versionamento [SemVer](https://semver.org/lang/pt-BR/).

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
