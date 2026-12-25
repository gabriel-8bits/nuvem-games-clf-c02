# ☁️ Nuvem Games · CLF-C02

Hub de minijogos em pt-BR para fixar os serviços da AWS cobrados no exame **CLF-C02 (AWS Certified Cloud Practitioner)**. Feito para mentorias da **Escola da Nuvem**.

Cada jogo é um HTML autocontido (sem build, sem backend e sem dependências externas), com trilha sonora sintetizada, painel de acessibilidade ♿ e botão 🏠 que volta ao hub.

---

## 🚀 Jogar

- **Online:** `https://gabriel-8bits.github.io/nuvem-games-clf-c02/`
- **Offline:** abra o `index.html` na raiz do projeto.

---

## 🕹️ Jogos

| Jogo | Arquivo | O que treina |
|---|---|---|
| 🍔 Nuvem Diner | `jogos/nuvem-diner.html` | Atender pedidos escolhendo o serviço AWS certo, com tempo, paciência e combo. |
| 🧪 Nuvem Chef | `jogos/nuvem-chef.html` | Montar a receita de serviços que resolve o pedido, com satisfação em % e análise por ferramenta. |
| 🦆 Nuvem Hunt | `jogos/nuvem-hunt.html` | Mirar e acertar o serviço AWS que resolve o pedido, em ritmo de tiro ao alvo. |
| 🏎️ Nuvem Racing | `jogos/nuvem-racing.html` | Manter a corrida na pista e responder perguntas da AWS para ganhar nitro. |
| 🏗️ Nuvem Builder | `jogos/nuvem-builder.html` | Descrever uma ideia de projeto e montar a base em camadas com serviços AWS. |
| 👗 Nuvem Fashion | `jogos/nuvem-fashion.html` | Montar o look com serviços AWS para o tema da rodada e receber notas de três jurados. |
| 🐾 Nuvem PetShop | `jogos/nuvem-petshop.html` | Atender as zonas do petshop com o serviço AWS certo, sem deixar a paciência acabar. |
| 🛋️ Nuvem Psicólogo | `jogos/nuvem-psicologo.html` | Traduzir demandas de pacientes em serviços AWS, sem cronômetro. |
| 🐦 Nuvem Birds | `jogos/nuvem-birds.html` | Estilingue com física: derrubar os porcos com a ave-serviço certa. |
| 🗣️ Nuvem Lingua | `jogos/nuvem-lingua.html` | Vocabulário técnico de AWS em inglês, espanhol e francês, com pronúncia. |
| 🎮 Nuvem Quest | `jogos/nuvem-quest.html` | Plataforma: coletar serviços, pular nos bugs e responder no portal de cada fase. |
| 🎛️ Nuvem Beats | `jogos/nuvem-beats.html` | Ritmo de um botão em uma DAW fictícia, com checkpoints CLF-C02. |
| 🌉 Nuvem Ponte | `jogos/nuvem-ponte.html` | Traduzir sua profissão e habilidades para um perfil em nuvem. |
| 💡 Nuvem Explica | `jogos/nuvem-explica.html` | Descrever serviços AWS e receber nota de clareza da IA local. |
| ⛏️ Nuvem Miner | `jogos/nuvem-miner.html` | Gancho estilo Gold Miner: puxar os serviços da categoria pedida. |
| 🧞 Nuvem Gênio | `jogos/nuvem-genio.html` | Adivinhador estilo Akinator para 26 conceitos AWS. |
| 🎨 Nuvem Sketch | `jogos/nuvem-sketch.html` | Desenhar ícones de serviços ou montar arquiteturas, avaliados por IA local. |
| 🌻 Nuvem Defesa | `jogos/nuvem-defesa.html` | Tower defense inspirado em Plants vs. Zombies: plantar serviços AWS na grama, coletar créditos e defender cinco faixas por cinco ondas. |
| 🔫 Nuvem Buckshot | `jogos/nuvem-buckshot.html` | Duelo de tambor inspirado em roleta russa e Buckshot Roulette: contar cargas vivas e vazias, usar cinco itens e responder auditorias CLF-C02 para vencer o Dealer em três andares. |
| 🏰 Nuvem Masmorra | `jogos/nuvem-masmorra.html` | Roguelike por turnos com exploração procedural em três andares: enfrentar bugs, vazamentos e o Caos, coletar relíquias e responder terminais CLF-C02 para abrir o portal. |
| 🛂 Nuvem Fronteira | `jogos/nuvem-fronteira.html` | Inspeção de fronteira inspirada em Papers, Please: conferir passaporte, formulário e anexo técnico contra as regras do dia e o guia de serviços, liberando ou negando cada viajante com o motivo certo. |
| 📝 Nuvem Simulados | `jogos/nuvem-simulados.html` | Central com dez simulados curtos de 10 questões e cinco longos de até 65, com cronômetro, nota em % e comprovante para exportar. |
| ☁️ Nuvem do Dia | `jogos/nuvem-do-dia.html` | Desafio diário de adivinhar o serviço AWS do dia em 6 tentativas, com pistas progressivas, feedback por categoria, escopo, domínio e ano e menu de sugestões que filtra 80 serviços conforme você digita. |

O hub agrupa os jogos por setor (Simulados & Provas, Arcade & Simulação, Quiz & Lógica, Criação & IA, Ritmo & Música, Idiomas & Comunicação e Carreira & Transferência) a partir do atributo `data-sector` de cada card. Ao trocar de jogo, voltar ao hub ou ocultar a aba do navegador, o jogo anterior é pausado por completo — áudio, timers, cronômetros, animações e voz — e só retoma quando é reaberto, mantendo o progresso.

O hub foi redesenhado na versão 4.0: cada card é um link real (`jogos/<slug>.html`) que abre no palco sem sair da página, com busca sem acento, filtros por setor, deep link `#jogo=<slug>`, marcação de jogos já explorados (`nuvemGamesVisited`) e título da aba atualizado. Traz ainda metatags Open Graph/Twitter, JSON-LD (`WebSite` + `ItemList` com as 23 atividades), `robots.txt` e `sitemap.xml`.

### 🏰 Nuvem Masmorra

- **Exploração procedural:** três andares — Cripta de Custos, Catacumbas de Segurança e Núcleo de Arquitetura — com salas e corredores gerados a cada run, névoa de guerra e permadeath. Cada passo é um turno: os inimigos se movem depois de você.
- **Combate por turnos:** ande contra um inimigo para atacar. Bugs 🐛, Vazamentos 💧, Botnets 🤖 e, no terceiro andar, o chefe Caos 😈 (16 de vida) bloqueiam o portal até serem derrotados.
- **Itens e relíquias:** ☕ Café cura 3, 🗡️ Patch dá +1 de ataque, 🛡️ Firewall dá +1 de defesa, 💾 Backup revive com metade da vida, 🗺️ Scanner revela o andar e 💰 Crédito soma 25 pontos; as relíquias passam para o próximo andar.
- **Terminais CLF-C02:** três terminais 🔮 por andar com perguntas de Fundamentos/custos, Segurança/identidade e Arquitetura/operações (30 questões). Acertar rende +25 pontos, +1 de vida e o selo que abre o portal 🚪; errar custa 2 de vida, e se os três terminais forem usados sem selo o primeiro reinicia.
- **Pontuação e revisão:** pontos por inimigos, acertos, itens e andares concluídos, recorde salvo no `localStorage` (`nuvemMasmorraBest`) e revisão de cada pergunta com explicação na tela final.
- **Teclado e toque:** setas ou WASD movem, Espaço aguarda, P/Esc pausa, 1–4 respondem e Enter continua; no celular, toque numa casa vizinha ou use o D-pad.

### 🛂 Nuvem Fronteira

- **Inspetor de fronteira:** cinco dias e vinte viajantes no Posto 07. Cada viajante traz três documentos em abas — 🛂 passaporte, 📋 formulário de entrada e 📎 anexo técnico — e você carimba **LIBERAR** ou **NEGAR**.
- **Regras que evoluem:** o Dia 1 começa com três regras base (validade do passaporte, identidade e serviço adequado); a cada dia entra uma regra nova com selo **NOVA** — criptografia para dados sensíveis (Dia 2), backup para missão crítica (Dia 3), residência em `sa-east-1` (Dia 4) e suporte Business/Enterprise (Dia 5).
- **Motivo obrigatório:** toda recusa pede a escolha de um dos sete motivos (passaporte vencido, dados divergentes, serviço incompatível, falta de criptografia, sem backup/DR, região inadequada ou suporte insuficiente). Decisão certa com motivo errado não paga.
- **Guia de serviços:** 22 finalidades declaradas no formulário ligadas ao serviço AWS correspondente (S3, RDS, DynamoDB, EC2, Lambda, EKS, CloudFront, SQS, SNS, KMS, GuardDuty, Shield, WAF, Macie, CloudWatch, CloudTrail, IAM, Rekognition, Athena, Budgets e Cost Explorer).
- **Caixa e economia:** começa com R$ 40, ganha R$ 8 por liberação correta e R$ 12 por recusa correta, e paga R$ 20 de custo do posto por dia. Erros não rendem nada.
- **Relatório educativo:** ao fim de cada turno, um relatório explica cada caso, o motivo correto e a regra que entra em vigor no dia seguinte; no fim da jornada, a revisão cobre os 20 viajantes. A partir de 70% de acertos você é aprovado, e o recorde fica salvo em `localStorage` (`nuvemFronteiraBest`).
- **Teclado e toque:** `1–3` ou setas trocam o documento, `A` libera, `N` abre os motivos, `Enter` confirma/avança e `P`/`Esc` pausa (com `Esc` cancelando a recusa).

### 🔫 Nuvem Buckshot

- **Duelo do tambor:** você e o Dealer alternam disparos com cargas vivas e vazias, inspirado em roleta russa e Buckshot Roulette. Vazia em você mantém a vez; viva tira integridade de quem leva o disparo.
- **Três andares:** Saguão, Sala de servidores e O Cofre, com integridade e repertório de perguntas crescentes (Fundamentos, Segurança e Arquitetura).
- **Itens:** Lupa 🔍, Café ☕, Inversor 🔄, Sobrecarga ⚡ e Pular ⏭️, ganhos ao acertar auditorias e ao concluir andares.
- **Auditoria CLF-C02:** quando o tambor esvazia, uma pergunta de 26 libera a recarga; acertar rende +1 item e 40 pontos, e o resultado revisa cada questão com a explicação.
- **Teclado:** M (em você), D (no Dealer), Q W E R T (itens), P/Esc (pausa), 1–4 (alternativas na auditoria).

### 📝 Nuvem Simulados

- **Curtos:** dez provas de 10 questões, cada uma focada em um domínio do CLF-C02, com até 10 minutos.
- **Longos:** cinco provas de até 65 questões sorteadas de um banco de 80, respeitando as cotas oficiais (16/19/22/8).
- **Correção:** modo estudo mostra ✅/❌ e o motivo de cada alternativa; modo prova só revela no final.
- **Resultado:** nota em %, aprovado a partir de 70%, tempo usado, desempenho por domínio e exportação em `.txt`, cópia ou impressão/PDF.
- **Abaixo da nota de corte:** a tela final mostra quantos acertos faltaram, uma mensagem motivacional e o domínio que mais rende pontos.
- **Testes:** o botão 🧪 roda 546 testes unitários do motor e do conteúdo, sem internet.

### ☁️ Nuvem do Dia

- **Desafio diário:** um serviço ou conceito AWS por dia, igual para todos, escolhido por um ciclo determinístico de 80 dias a partir da data local (epoch 23/12/2026 = desafio #001, Amazon S3). São 80 serviços e conceitos do CLF-C02, cada um com categoria, escopo, domínio do exame e ano aproximado.
- **Catálogo para estudo continuado:** 80 serviços em 11 categorias — Computação, Armazenamento, Banco de dados, Análise de dados, Rede, Gerenciamento, Integração, Segurança, Conceitos, Migração e IA e ML —, cada um com nome curto, nome completo, apelidos de busca, descrição, dica “cai na prova” e três pistas.
- **Menu de sugestões em cascata:** o campo de palpite é um combobox que filtra o catálogo conforme você digita, por nome, sigla, nome completo ou apelido, sem diferenciar acentos nem maiúsculas. Cada sugestão mostra ícone, nome destacado, categoria e escopo; o rodapé informa quantos serviços correspondem ao texto e há uma mensagem clara quando nada é encontrado.
- **Tentativas e feedback:** 6 palpites por dia; cada linha mostra tiles de Categoria, Escopo e Domínio (iguais em verde, diferentes em cinza) e o Ano com setas ▲/▼ indicando se a resposta é mais recente ou mais antiga.
- **Pistas progressivas:** a pista 1 aparece de graça, a pista 2 após 2 tentativas e a pista 3 após 4. Ao final, o cartão da resposta traz descrição, dica “cai na prova” e o ano do serviço.
- **Modo treino aleatório:** sorteia um serviço para praticar sem mexer na sequência nem nas estatísticas.
- **Estatísticas e compartilhamento:** jogos, vitórias, aproveitamento, sequência atual e recorde, distribuição por tentativas e uma grade de emojis para copiar e compartilhar; tudo fica em `localStorage` (`nuvemDoDia.v1`). As preferências de acessibilidade usam a chave compartilhada `nuvemA11y`.
- **Teclado e toque:** digite o nome ou sigla (ex.: `S3`, `Lambda`, `EC2`) para filtrar o menu; use `↑`/`↓` (ou `Home`/`End`) para navegar, `Enter` para escolher e `Enter` novamente para enviar o palpite — ou clique na sugestão e em **Chutar**. Digitar um nome ou apelido exato e pressionar `Enter` envia direto, e `Esc` fecha o menu e os diálogos.

---

## 🧩 Acessibilidade

Cada página tem um painel ♿ com:

- alto contraste;
- texto maior;
- redução de animações;
- navegação por teclado, foco visível, `aria-live`, diálogos com `aria-modal`/`inert` e respeito a `prefers-reduced-motion`.

As preferências ficam salvas em `localStorage` (`nuvemA11y`).

---

## 📱 Responsividade

Todos os jogos e o hub são jogáveis por mouse, teclado e toque. O layout foi auditado em desktop (1280×720) e em celular (viewport 390×844), sem overflow horizontal.

---

## 📁 Estrutura

```
nuvem-games-clf-c02/
├── index.html              ← hub (Nuvem Games)
├── jogos/
│   ├── nuvem-diner.html
│   ├── nuvem-chef.html
│   ├── nuvem-hunt.html
│   ├── nuvem-racing.html
│   ├── nuvem-builder.html
│   ├── nuvem-fashion.html
│   ├── nuvem-petshop.html
│   ├── nuvem-psicologo.html
│   ├── nuvem-birds.html
│   ├── nuvem-lingua.html
│   ├── nuvem-quest.html
│   ├── nuvem-beats.html
│   ├── nuvem-ponte.html
│   ├── nuvem-explica.html
│   ├── nuvem-miner.html
│   ├── nuvem-genio.html
│   ├── nuvem-sketch.html
│   ├── nuvem-defesa.html
│   ├── nuvem-buckshot.html
│   ├── nuvem-masmorra.html
│   ├── nuvem-fronteira.html
│   ├── nuvem-simulados.html
│   └── nuvem-do-dia.html
├── robots.txt              ← libera indexação e aponta o sitemap
├── sitemap.xml             ← 24 URLs (hub + jogos)
├── .nojekyll               ← desativa o processamento Jekyll no GitHub Pages
├── CHANGELOG.md
└── README.md
```

---

## 💻 Rodar localmente

1. Baixe a pasta.
2. Dê duplo clique em `index.html`.

Não precisa de servidor nem instalação.

---

## 🌐 Publicação (GitHub Pages)

O site é publicado direto da branch `main`:

1. **Settings → Pages**.
2. Em **Source**, escolha **Deploy from a branch**.
3. Branch `main`, pasta `/ (root)`.
4. O endereço fica `https://gabriel-8bits.github.io/nuvem-games-clf-c02/`.

O arquivo de entrada precisa se chamar `index.html`, e os jogos ficam em `jogos/` para manter a raiz limpa.

---

## 🔄 Atualizar a versão publicada

```bash
git add .
git commit -m "tipo(escopo): descrição objetiva"
git push
```

O GitHub Pages republica sozinho em cerca de 1 minuto. As versões ficam registradas no `CHANGELOG.md`.

---

## 📌 Observações

- Nenhum jogo envia dados: tudo roda no navegador. Recordes e preferências ficam no `localStorage` do dispositivo.
- A voz em pt-BR depende das vozes instaladas no sistema operacional.
- Vibração não funciona no iPhone (limitação do Safari).

---

## 🙌 Créditos

- Conteúdo: mentoria **CLF-C02** · Escola da Nuvem
- Autor: Gabriel Felipe
