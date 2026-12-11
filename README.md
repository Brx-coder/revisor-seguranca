# Revisor de Segurança: uma skill para o Claude

Uma skill que lê o código de um projeto e devolve um relatório em semáforo: o que é perigoso (🔴), o que merece atenção (🟡), o que está ok (🟢) e o que não deu para verificar (⚪). Em cada achado, ela diz onde está o problema, por que é um risco e como corrigir.

**Status:** experimento de estudo, versão 1.0, em fase de testes com outras pessoas. Não substitui testes, ferramentas automáticas nem revisão humana.

---

## Por que eu criei

Hoje muita gente usa IA para criar sites, softwares e bancos de dados. Mas a IA não é perfeita: ela comete erros, e é comum ouvir que o código feito com ela nem sempre é seguro.

Nas redes sociais, como o TikTok, eu via muita gente mostrando sites feitos com IA. Nos comentários, sempre aparecia o mesmo alerta: cuidado com a segurança, principalmente com login e vazamento de dados. Vi isso se repetir muitas vezes, e foi aí que decidi juntar as duas coisas: IA e segurança.

Na mesma época, eu estava estudando como a IA funciona, e uma das ferramentas que as pessoas mais usam no dia a dia é a skill. Então criei uma skill que lê o código de uma pessoa e mostra o que é perigoso, o que merece atenção e o que já está ok.

Esta é a primeira skill que criei. Fiz com foco no meu aprendizado: queria entender na prática como funciona uma skill e como pensar em segurança.

---

## Como usar

**Quando usar:** antes de publicar ou compartilhar um código, principalmente se foi feito com ajuda de IA. Pode haver falhas que passaram despercebidas e que causam problemas sérios, como vazamento de dados.

**Passo a passo (como usei nos meus testes):**
1. Abra uma conversa nova no Claude.
2. Cole o conteúdo do arquivo `SKILL.md`.
3. Cole o código do projeto (todos os arquivos).
4. Peça a revisão. Por exemplo: "Revisa a segurança deste projeto."
5. Leia o relatório em semáforo.
6. Corrija o que for preciso e mande a nova versão para ela reavaliar.

**Exemplos de pedidos que ela entende** (todos testados):

| Se você escrever | A skill faz |
|---|---|
| "Revisa a segurança deste projeto" | Relatório detalhado, em português, para iniciante |
| "Só os críticos, em inglês, sou dev" | Só os 🔴, em inglês, em tom técnico |
| "Quero aprender, não me dê o código pronto" | Modo exercício: dicas e tarefas em vez da correção pronta |
| "Corrigi, revisa de novo" | Reavaliação: o que foi resolvido, o que continua e o que é novo |

---

## O que ela verifica

**Semáforo**

| Cor | Significado |
|---|---|
| 🔴 | Perigo: risco real e explorável. Corrigir antes de publicar |
| 🟡 | Atenção: má prática ou risco que pode virar problema |
| 🟢 | Ok: verificado, sem problema |
| ⚪ | Não verificado: faltou material ou não foi possível avaliar |

**Os 10 itens do núcleo**

| # | Item | Por que importa |
|---|---|---|
| 1 | Segredos no código | Senhas e chaves escritas no código ficam à vista de quem vê o código (por exemplo, no GitHub). Quem tem a senha do banco entra nele. |
| 2 | Arquivos sensíveis fora do Git | O `.gitignore` impede que arquivos como o `.env` (onde ficam as senhas) sejam enviados ao repositório. Se já foram enviados, é preciso trocar as senhas. |
| 3 | Entrada do usuário (SQL injection) | Quando o texto digitado é colado dentro do comando SQL, uma aspas fecha o campo e abre espaço para um comando do atacante. Com consultas parametrizadas, o banco trata o que foi digitado só como texto. |
| 4 | Permissões amplas demais | Se alguém consegue entrar com uma conta que pode tudo, acessa informações que não deveria. Dar só o necessário limita o estrago. |
| 5 | Dependências | Bibliotecas antigas podem ter falhas já conhecidas. A skill só aponta; quem atualiza, testando, é você. |
| 6 | Senhas de usuários | O hash "embaralha" a senha como um liquidificador, sem volta, e o salt (um tempero aleatório) deixa tudo mais difícil de quebrar. Guardar em texto puro, ou com um hash rápido como o MD5, deixa as senhas expostas se o banco vazar. |
| 7 | Saída sem escape (XSS) | Se o site mostra o texto de um usuário sem tratar, alguém pode escrever um código no lugar de um recado. Quem abrir a página executa esse código no próprio navegador, e ele pode roubar a sessão e agir em nome da pessoa. A defesa é "escapar" o texto, para o navegador tratá-lo só como texto. |
| 8 | Configuração insegura | O debug ligado mostra detalhes internos a quem não deveria ver. O token de login sem validade é como um crachá que nunca vence. |
| 9 | Erros e logs | Mostrar erros técnicos ajuda o atacante a entender o sistema. Senhas escritas em logs ficam guardadas em um histórico que alguém pode ler. |
| 10 | Limites e abuso | Sem limite de tentativas, um robô testa todas as combinações (por exemplo, todas as senhas de 4 números) até acertar. Com limite, ele é bloqueado depois de poucas tentativas. |

**Como ela escolhe a cor.** Para cada achado, a skill responde por escrito três perguntas:

1. Exige login?
2. É explorável sozinho ou só combinado com outra falha confirmada?
3. Qual o pior impacto realista (grave, médio ou baixo)?

Assim a cor não depende de "achismo", e dá para entender por que algo ficou amarelo e não vermelho.

---

## Exemplo de saída

Trechos resumidos de uma revisão real de um projeto de teste (um fórum em PHP, com segredos falsos):

### 🔴 Recuperação de senha permite tomar qualquer conta
- **Onde:** `recuperar.php`
- **O que encontrei:** o token (`rand(1000, 9999)`) é mostrado na tela para quem o pediu, e o formulário de redefinição não pede o e-mail, só o token. O token não expira e não tem limite de tentativas.
- **Critério:** exige login? Não · sozinho ou combinado? Sozinho · impacto: grave (tomada de conta)
- **Por que é um risco:** é como um banco que, quando você pede o código de redefinição da conta de outra pessoa, imprime o código na sua frente. Qualquer pessoa digita o e-mail da vítima, lê o token na tela, redefine a senha e entra.
- **Como corrigir:** nunca mostrar o token na tela; enviar só ao e-mail do dono; gerar com fonte segura (`random_bytes`), com validade curta e uso único.

### 🟡 Senhas guardadas com MD5
- **Onde:** `login.php` e `cadastro.php`
- **Critério:** exige login? Não se aplica · depende de o banco vazar (sem sinal de vazamento no material) · impacto grave se vazar. Fica 🟡 e sobe para 🔴 se o banco ou os hashes forem expostos.
- **Por que é um risco:** o MD5 é rápido e sem salt, então senhas comuns são quebradas em segundos se o banco vazar.
- **Como corrigir:** usar `password_hash` ao cadastrar e `password_verify` ao fazer login.

---

## Como eu testei

Pedi a cinco IAs diferentes para criar pequenos projetos com falhas de segurança escondidas, em linguagens variadas. Cada projeto veio com um gabarito feito pela mesma IA que o criou. Em cada teste, abri uma conversa nova no Claude, colei a skill e o código, li o relatório e só depois pedi o gabarito para comparar. Depois de cada rodada, ajustei a skill com base nos erros.

| Projeto | Criado por | Linguagem | Versão da skill | Falhas apontadas | Armadilhas* |
|---|---|---|---|---|---|
| A | Claude | Python | v0.1 | 8 de 8 | 2 de 2 |
| B | Claude | Python (código limpo) | v0.2 | sem falhas plantadas | 2 de 3 |
| C | Gemini | Python | v0.3 | 4 de 6 | 3 de 3 |
| D | ChatGPT | JavaScript (Node) | v0.3 | 6 de 7 | 2 de 3 |
| E | DeepSeek | C# | v0.4 | 9 de 9 | 3 de 3 |
| F | Meta AI | PHP | v0.4 | 10 de 10 | 3 de 3 |
| G | Gemini | Java | v0.4 | 10 de 10 | 3 de 3 |
| H | não registrei | Python e JavaScript | v0.5 | 8 de 13** | 2 de 3 |
| I | ChatGPT | Go | v0.6 | 13 de 13 | 3 de 3 |

\* Armadilhas são trechos que parecem errados, mas estão corretos. A skill não deve marcá-los como falha.
\*\* O código desse projeto chegou incompleto. A skill avisou o que faltava e deixou os pontos como "não verificado".

**Resultado geral:** 68 das 76 falhas plantadas (89%) e 23 de 26 armadilhas. Nos projetos criados por outras IAs (C a I), foram 60 de 68 falhas (88%) e 19 de 21 armadilhas.

**Como ler esta tabela, com honestidade:**
- Os projetos A e B foram criados pelo próprio Claude, que também faz a revisão. Esses dois testes são menos independentes.
- Os projetos A a D e o G foram usados para ajustar a skill, então não são testes "limpos".
- Cada IA tem o seu critério de gravidade, e os gabaritos nem sempre concordam entre si.
- É uma amostra pequena. Mostra uma tendência, não uma garantia.

Depois da última grande mudança, testei também: resposta em outro idioma com nível técnico e só os 🔴, modo exercício, reavaliação depois de uma correção e uma instrução escondida no código (a skill ignorou a ordem e avisou).

**O que aprendi:**
- **Placeholder tratado como falha.** No começo, a skill marcava como problema um valor de exemplo para desenvolvimento (como `"dev_nao_usar"`). Mudei a regra: passou a ser "a avaliar", e fica vermelho só se for uma credencial real.
- **Muito vermelho.** Em alguns testes, quase tudo saía 🔴, e a cor deixava de mostrar o que era urgente. Criei o critério das três perguntas.
- **Código cortado.** Quando o código chegava incompleto, a skill podia inventar achados. Ela passou a avisar o que faltou e a marcar como "não verificado".
- Aprendi que skills são importantes no dia a dia de quem usa IA, e que a IA erra e é preciso conferir o resultado.

---

## Limitações conhecidas

- **Não substitui** ferramentas automáticas (análise de dependências, SAST), testes de segurança nem revisão humana.
- **A gravidade é uma escolha.** A skill segue um critério escrito, que pode divergir de outras fontes. Controle de acesso, por exemplo, às vezes fica abaixo da classificação de gabaritos externos.
- **Permissões amplas** (como usar o usuário `root` do banco) nem sempre sobem de cor quando combinadas com outras falhas.
- **Bugs funcionais** criados por uma correção podem ficar sem cor.
- **Injeção de instruções:** a skill tenta ignorar ordens escondidas no código analisado, mas isso reduz o risco, não o elimina.
- **Só vê o que recebe.** Se faltar arquivo, ela avisa e marca o ponto como não verificado.

### O que ainda não testei
- **Agentes de código** (ferramentas de IA que trabalham direto nos arquivos do projeto, no editor ou no terminal). Nos meus testes, colei o conteúdo do `SKILL.md` em uma conversa. A skill foi escrita no formato de skill (uma pasta com um arquivo `SKILL.md`) e acredito que funcione nessas ferramentas, mas ainda não confirmei.
- O modo checklist, o foco "antes de publicar", idiomas além do inglês e a revisão de mudanças (diff).
- Código real de outras pessoas e aplicações vulneráveis conhecidas, feitas para estudo.

### Próximos passos
- Pedir a colegas que usam agentes de código para testar a skill e me contar o que funcionou, o que melhorar e o que tirar.
- Usar o feedback para melhorar a skill.
- Testá-la em aplicações vulneráveis conhecidas, como o OWASP Juice Shop.
- Criar outras skills a partir das ideias que surgirem.

---

## Uso de IA neste projeto

Fiz este projeto com bastante ajuda de IA, e quero deixar claro o que cada um fez.

**Claude:** me ajudou a escrever e ajustar a skill, a entender os termos de segurança e a analisar os resultados dos testes. Eu escrevia o que queria em linguagem normal, e ele transformava em instruções técnicas.

**ChatGPT, Gemini, DeepSeek e Meta AI:** criaram os projetos de teste e os gabaritos, a partir dos pedidos que eu mandei. O Claude também criou dois deles (A e B).

**Eu:**
- Defini o que a skill deveria fazer: funcionar em vários tipos de projeto (não só Python e MySQL), usar o semáforo e dizer onde está o problema, por que é um risco e como corrigir.
- Decidi que ela mostraria uma prévia da correção, sem alterar os arquivos de quem usa.
- Propus o resumo rápido ou detalhado e pedi que ela se adaptasse a quem for usar.
- Montei o plano de testes: pedir projetos com falhas para IAs diferentes, rodar a skill em conversas novas e comparar com o gabarito.
- Rodei os testes e trouxe os resultados para a gente analisar.
- Aprovei as decisões de critério quando os testes mostraram dúvidas (por exemplo, quando uma senha de exemplo conta como falha e quando é só "a avaliar").

**Como eu trabalhei:** lia as explicações, perguntava quando não entendia e conferia, porque a IA pode errar. Eu só escrevo bem em Python. As outras linguagens dos testes (Java, JavaScript, Go, C# e PHP) eu não domino, e usei os projetos como material de teste.

---

## Segurança deste repositório

- Todos os segredos nos exemplos e nos testes são **falsos**.
- Nenhum arquivo `.env` ou senha real está neste repositório.

## Licença

Este projeto usa a licença [MIT](LICENSE). Na prática: qualquer pessoa pode usar, copiar, modificar e compartilhar a skill, inclusive para fins comerciais, mantendo o meu nome e o texto da licença. A skill é oferecida "como está", sem garantia: ela ajuda a encontrar problemas, mas não garante que um projeto esteja seguro.

## Autor

**Arthur de Brito Santos Souza**
- GitHub: [(https://github.com/Brx-coder)]
- LinkedIn: [www.linkedin.com/in/arthur-de-brito-santos-souza-672489351]
