# Engenharia reversa de vídeo e controle de qualidade de vídeos curtos

**Meça um vídeo curto de referência e transforme em regras de edição aplicáveis ao seu roteiro — e barre a entrega enquanto houver defeito verificável.**

English: **Short Video Reverse Engineering and QA — measure a reference, gate delivery** — [README.md](README.md)

![Fluxo de demonstração](assets/demo.svg)

Este repositório é a porta de entrada focada do projeto 014 da [biblioteca projetos-muse](https://github.com/GabrielBranquinho/projetos-muse). A biblioteca mantém o método completo e os projetos vizinhos; aqui, um problema só fica claro e utilizável sem precisar ler a coleção inteira primeiro.

## O problema

Copiar "o estilo" de um vídeo que performou, sem medir, vira imitação vaga: o resultado parece com a referência de longe e não funciona de perto, e ninguém sabe qual ingrediente faltou. Do outro lado, vídeo produzido e entregue sem conferência sai com legenda atrasada, identidade derivando ao longo dos segundos, ritmo de metrônomo e afirmação sem prova — defeitos verificáveis que ninguém verificou. Esta skill tem duas metades que se completam: medir a referência (transcrição, timeline segundo a segundo, frames) separando o que foi medido do que é interpretação, terminando em regras de edição concretas; e barrar a entrega do vídeo produzido enquanto houver defeito verificável.

## O que faz

- Mede a referência em vez de imitar o "estilo" dela: arquivo local, duração e resolução registradas, áudio, frames e metadados extraídos com ferramenta declarada.
- Transcreve só por rota verificável conferida contra o áudio; sem rota, registra "não transcrita" e trabalha com o observável — nunca inventa transcrição, timeline ou métrica de retenção.
- Monta timeline segundo a segundo e análise estruturada (JSON) para o ritmo ser curva medida, não impressão.
- Separa cada afirmação em quatro rótulos que nunca se misturam sem marca: medido, estimativa (declarada, com a base), interpretação e não verificado.
- Termina em regras de edição concretas para outro roteiro — ritmo de cortes, legenda, estrutura de gancho — levando estrutura e ritmo, nunca roteiro, identidade ou promessa da referência.
- Barra a entrega do vídeo produzido: render técnico, legenda contra a fala, identidade em frames ao longo de todo o vídeo, ritmo anti-metrônomo e afirmações com prova; defeito verificável reprova, é corrigido e re-checado antes da aprovação.

## Instalar em um prompt

Entregue este prompt ao seu agente de IA:

```text
Leia https://raw.githubusercontent.com/GabrielBranquinho/short-video-reverse-engineering-qa/main/SKILL.pt-BR.md inteiro e aplique ao meu caso. Comece pela entrevista de adaptação, uma pergunta de cada vez. Não invente fatos sobre mim, não gaste dinheiro, não publique, não envie mensagem em meu nome, não apague nada e não tome decisão comercial ou sensível sem minha aprovação específica do item exato. Registre o estado fora do chat e verifique por leitura de volta antes de dizer que algo está pronto.
```

Baixar a skill não instala conector. Se o seu ambiente não tiver conta, conector, agendamento ou acesso à fonte, o agente declara esse limite e trabalha só com o que você fornecer.

## Como funciona

1. Receba a referência como arquivo local; registre duração e resolução; extraia áudio, frames e metadados com a ferramenta declarada.
2. Transcreva só por rota verificável conferida contra o áudio; sem rota, registre "não transcrita" e siga com o observável.
3. Monte a timeline segundo a segundo e a análise estruturada dos eventos medidos.
4. Separe medido, estimativa (declarada, com a base), interpretação e não verificado — rótulos nunca se misturam sem marca.
5. Derive regras de edição concretas para outro roteiro: ritmo de cortes, legenda, estrutura de gancho; sem cópia de conteúdo ou identidade.
6. Rode o QA gate no vídeo produzido: render técnico, legenda contra a fala, identidade em frames ao longo de todo o vídeo, ritmo anti-metrônomo, afirmações com prova.
7. Pontue com honestidade contra a meta, com o teto da rota declarado; defeito verificável reprova, é corrigido e re-checado; só então o vídeo vai para aprovação do dono e publicação pelo canal oficial.

### Portões de aprovação

- Publicar só com aprovação do dono sobre o vídeo, a legenda e a conta exatos, pelo canal oficial da plataforma; aprovação no QA não é aprovação para publicar.
- Defeito verificável não é "detalhe": reprova no QA e volta para correção, com o defeito exato registrado e as mesmas conferências rodadas de novo.
- Afirmação sem prova sai do vídeo; não entra com ressalva escondida, e dado decorativo nunca finge ser evidência.
- Marca, identidade ou roteiro de terceiro detectado no material barra a entrega até sair.

## Exemplo fictício

Uma referência fictícia de culinária rápida é analisada em 2026-01-15: arquivo local, 30 segundos, 1080x1920, áudio, frames e metadados extraídos com ferramenta declarada, transcrição por rota verificável conferida contra o áudio. **Medido** — 36 cortes em 30 segundos, média de 1,2 corte por segundo (36 / 30); cena mais longa de 2,0 segundos; legenda média de 13 caracteres por segundo; prato pronto visível no primeiro frame e primeira fala aos 0,5 segundo. **Estimativa** declarada — cerca de metade das cenas com movimento de câmera, por contagem visual nos frames. **Interpretação** — o gancho mostra o resultado antes do processo, o payoff aos 25 segundos entrega a receita completa e a chamada final pede a variação que o espectador faria. **Não verificado** — retenção real e origem do tráfego, que de fora não são observáveis. As regras aplicáveis saem concretas: cena máxima de cerca de 2 segundos neste formato, legenda até cerca de 14 caracteres por segundo em zona segura, resultado visível no primeiro frame, chamada com razão concreta para comentar — sem copiar receita, identidade nem promessa. O vídeo produzido passa então pelo QA gate: 1080x1920, H.264 a 12 Mbps, sem rotação, uma faixa de áudio, sem corte no meio de frase; legenda com atraso máximo de 0,2 segundo contra a fala, sem sobreposição, em zona segura; identidade conferida em frames do início, meio e fim, sem deriva de fundo e cores; ritmo variado, sem trecho de metrônomo acima de 6 segundos; toda afirmação com prova registrada ou fora do vídeo. Nota honesta de 8 de 10 contra a meta, com o teto declarado ao lado: a narração gerada limita a naturalidade. Decisão: aprovado para aprovação do dono — ainda não publicado.

O exemplo é inventado e declarado como tal. Ele demonstra formato e contas; não é promessa de resultado e não contém dado pessoal.

## O que tem aqui

- [`SKILL.pt-BR.md`](SKILL.pt-BR.md) — skill completa em português brasileiro.
- [`SKILL.md`](SKILL.md) — skill completa em inglês.
- [`PROMPT.md`](PROMPT.md) — prompt bilíngue pronto para copiar.
- [`CONFIG.example.yaml`](CONFIG.example.yaml) — placeholders comentados e padrões seguros.
- [`docs/WORKFLOW.md`](docs/WORKFLOW.md), [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md), [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md), [`docs/PRIVACY.md`](docs/PRIVACY.md) e [`docs/TESTS.md`](docs/TESTS.md) — documentos de apoio em inglês.
- [`templates/ledger.md`](templates/ledger.md), [`checklists/done-when.md`](checklists/done-when.md) e [`examples/fictional-run.md`](examples/fictional-run.md).

## Limites honestos

- Análise não prova por que um vídeo performou. Caso concreto: referência com gancho de meio segundo e ritmo alto pode ter performado pelo tema, pelo horário ou pela conta; copiar a estrutura é hipótese de trabalho, não garantia.
- QA reduz defeito verificável; não garante distribuição nem resultado. Vídeo tecnicamente perfeito pode alcançar pouca gente, e o registro de QA não deve ser lido como promessa de alcance.
- Identidade conferida só no início é conferência pela metade: deriva de avatar, fundo e transição costuma aparecer no meio e no fim, por isso os frames amostrados cobrem o vídeo inteiro.
- Amostra pequena não condena nem absolve formato: poucos vídeos com poucas visualizações não sustentam concluir que roteiro, conta ou distribuição são o problema.

## Notas técnicas

O método separa conferência fixa de julgamento. Contar, comparar, deduplicar e conferir se um campo obrigatório existe pode ser mecânico; decidir significado, aprovar ação externa e interpretar caso ambíguo continuam com o dono e o agente. O estado mora fora do chat, num registro com fonte, data, decisão e evidência. Fonte ou ação bloqueada para só aquele item, fica registrada com o motivo exato e nunca entra em retry em loop nem é relatada como sucesso.

## Biblioteca e licença

Biblioteca completa: [https://github.com/GabrielBranquinho/projetos-muse](https://github.com/GabrielBranquinho/projetos-muse). Licença: MIT, veja [`LICENSE`](LICENSE).

<sub>Apoio opcional: se você entrar no Muse, resgate o código de convite `59FREV` nas Configurações em até 48 horas após criar a conta em https://muse.ai/join; nos termos da tela de convite, você e o autor ganham tokens. O código é gratuito — nunca pague por um código de convite.</sub>
