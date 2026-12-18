# Site do Grêmio Politécnico — regras para o Claude

Site estático (HTML/CSS/JS, sem build). Veja o `README.md` para a estrutura.

## Regras de UI e texto

Estas regras evitam que o site pareça "gerado por IA". Um pedido explícito de quem está trabalhando com você prevalece sobre elas: nesse caso, siga o pedido e avise em uma linha qual regra ficou de fora.

1. **Texto concreto, sem slogans.** Diga o que a página oferece (bandejão, salas livres, provas resolvidas). Evite frases de efeito como "Viver de presente, consolidando o futuro". *Por quê:* as eleições acabaram; slogan não informa nada.
2. **Não repita o mesmo número de destaque em mais de uma seção da mesma página, e dê contexto a cada um** (o que conta, para quem). Dados como datas, horários e valores não contam. *Por quê:* números repetidos parecem enchimento.
3. **No máximo 2 grades de cards por página, sem numerar cards (1, 2, 3, 4).** Prefira listas, texto corrido ou tabelas quando o conteúdo pedir. *Por quê:* cards em toda seção é a marca mais visível de template de IA.
4. **Não acrescente animações que escondam conteúdo.** Para tirar um trecho do movimento, use `data-sem-movimento`. Só altere `assets/js/movimento.js` se pedirem. *Por quê:* conteúdo que espera fade-in ou rolagem para aparecer parece vazio.
5. **Cores, fontes, sombras e arredondamento só pelos tokens de `assets/css/tokens.css`.** Arquivos CSS de uma seção (como `bandejoes.css`) podem existir, mas usam esses tokens: não crie cores nem fontes novas. *Por quê:* mantém a identidade visual única.
6. **Sem indicadores decorativos que sugerem um estado falso.** O estado real do registro (`no-ar`, `em-construcao`) pode aparecer; bolinhas ou cores sem significado, não. *Por quê:* o usuário entende como "ativo/inativo".
7. **Não repita à mão o mesmo bloco de links em várias seções.** Índice, trilha e mapa do rodapé já vêm do registro. *Por quê:* links duplicados confundem.
8. **Links de card que só levam à página: "Mais informações".** Botões de ação mantêm o verbo da ação ("Baixar CSV", "Enviar e-mail"). *Por quê:* facilita publicar novos cards sem tirar clareza das ações.
9. **Sem rolagem horizontal em 375, 1024 e 1440 px.** *Por quê:* um cabeçalho que transborda corta botões importantes.
10. **Nunca invente dados** (horários, preços, números, depoimentos). Sem fonte, escreva `[confirmar]` e liste esses pontos ao usuário; não publique com eles. *Por quê:* o site é de serviço; dado errado prejudica alunos.
11. **Menu, índice e páginas vêm de `assets/js/ramificacoes.js` (e o menu também de `assets/js/config.js`).** Não crie listas paralelas. Não edite arquivos gerados (ex.: `fuja-provas-gerado.css`, páginas das matérias P2/P3). *Por quê:* a próxima geração apaga a mudança.

## Antes de dar uma página como pronta

12. Rode a skill **`/anti-slop`** na página e corrija os itens `[bug]` e `[IA]` que ela apontar no que esta tarefa criou ou alterou.
