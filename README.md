# Chave Suíça

Gerenciador de torneios suíços para TCG: inscrições, pareamento por pontos sem revanche,
desempate por OMW% e OOMW%, top cut em eliminação simples e ranking mensal.

- **Qualquer pessoa** abre o site e acompanha pareamentos, classificação e ranking, ao vivo e sem login.
- **Só organizadores** (e-mails cadastrados no banco) entram com e-mail e senha para criar torneios e lançar resultados.

Os arquivos:

| Arquivo | Para que serve |
|---|---|
| `index.html` | O site |
| `config.js` | Endereço e chave pública do seu banco Supabase |
| `supabase-setup.sql` | Cria a tabela e as regras de acesso no Supabase |
| `supabase-jogadores.sql` | PINs e registro de resultado pelos jogadores |
| `supabase-fixos.sql` | Jogadores fixos com PIN próprio |
| `supabase-decks.sql` | Deck lists e Meta |
| `logo.png` | Logo do site |

---

## Passo a passo (uma vez só, uns 15 minutos)

### 1. Criar o banco no Supabase (grátis)
1. Crie uma conta em https://supabase.com e clique em **New project**.
2. Dê um nome (ex.: `liga-tcg`), crie uma senha do banco (guarde, mas o site não usa) e escolha a região **South America (São Paulo)**.
3. Espere o projeto ficar pronto (1–2 minutos).

### 2. Criar a tabela e as regras
1. No menu da esquerda, abra **SQL Editor** → **New query**.
2. Abra o arquivo `supabase-setup.sql`, copie tudo e cole lá.
3. **Na última parte, troque `SEU-EMAIL@exemplo.com` pelo seu e-mail** (e de outros organizadores, separados por vírgula: `('a@x.com'), ('b@y.com')`).
4. Clique em **Run**. Deve aparecer "Success".

### 2b. Liberar os jogadores para registrar o próprio resultado
1. No **SQL Editor**, abra uma **New query**.
2. Copie todo o arquivo `supabase-jogadores.sql`, cole e clique em **Run**. Não precisa trocar nada nele.

Isso cria os PINs dos jogadores e a única ação que eles podem fazer: registrar o resultado da própria partida na rodada atual.

### 2c. Jogadores fixos com PIN próprio
1. No **SQL Editor**, abra uma **New query**.
2. Copie todo o arquivo `supabase-fixos.sql`, cole e clique em **Run**.

### 2d. Deck lists e Meta
1. No **SQL Editor**, abra uma **New query**.
2. Copie todo o arquivo `supabase-decks.sql`, cole e clique em **Run**. Não precisa trocar nada nele.

### 3. Criar o login dos organizadores
1. Menu **Authentication** → **Users** → **Add user** → **Create new user**.
2. Use o mesmo e-mail que você colocou no SQL, crie uma senha e marque **Auto Confirm User**.
3. Repita para cada organizador.
4. Recomendado: em **Authentication** → **Sign In / Providers**, desligue **Allow new users to sign up**. Assim ninguém cria conta sozinho. (Mesmo ligado, só os e-mails da lista de organizadores conseguem editar.)

### 4. Ligar o site ao banco
1. Menu **Project Settings** → **API** (ou **Data API** / **API Keys**).
2. Copie a **Project URL** e a chave **anon public** (ou **publishable**).
3. Cole as duas no arquivo `config.js`, no lugar de `COLE_AQUI_...`.
4. ⚠️ Nunca use a chave **service_role** / **secret**: ela ignora as regras e daria acesso total.

### 5. Publicar no GitHub Pages
1. Crie um repositório no GitHub (ex.: `liga-tcg`), público.
2. Envie os arquivos `index.html`, `config.js` e este `README.md` (botão **Add file** → **Upload files**).
3. No repositório: **Settings** → **Pages** → em **Source** escolha **Deploy from a branch**, branch **main**, pasta **/ (root)** → **Save**.
4. Em 1–2 minutos o site fica em `https://SEU-USUARIO.github.io/liga-tcg/`. Esse é o link para mandar para a galera.

### 6. Trazer os torneios que você já tem no claude.ai
1. Abra a versão antiga (o link do claude.ai) e clique em **Exportar backup**.
2. Abra o site novo, clique em **Entrar como organizador**, entre com seu e-mail e senha.
3. Na tela Torneios, clique em **Importar backup** e escolha o arquivo `.json`.

---

## No dia a dia
- Organizador: abre o site, **Entrar como organizador**, cria o torneio e lança os resultados. Quem estiver com o site aberto vê tudo atualizar na hora.
- Jogadores: só abrem o link. Não precisam de conta.
- **PIN dos jogadores:** na aba **Jogadores** de cada torneio, o organizador vê um PIN de 6 números ao lado de cada nome (botão **Copiar PINs** copia a lista toda para mandar no grupo ou imprimir). Cada jogador recebe só o seu.
- **Jogadores fixos:** no menu **Jogadores fixos** (só aparece para organizadores) você cadastra os jogadores da casa com um PIN de 4 a 6 números que você escolhe (ou clica em **Gerar PIN**).
  - Todo torneio novo já começa com os jogadores fixos inscritos. Quem faltou, você remove antes de iniciar a rodada 1.
  - Se tirou alguém e ele chegou depois, ele aparece como botão **+ Nome** no quadro de inscrição.
  - O jogador fixo usa sempre o mesmo PIN, em todos os torneios. Se você mudar o PIN dele, o novo vale também nos torneios em andamento.
  - Quem não é fixo continua recebendo um PIN aleatório de 6 números em cada torneio.
- **Jogador registrando resultado:** no torneio, botão **Registrar meu resultado** → escolhe o nome, digita o PIN → **Eu venci / Empate / Eu perdi**. O site lembra o PIN no celular dele para as próximas rodadas.
  - Se os dois jogadores reportam o mesmo resultado, a mesa aparece como **Confirmado pelos dois jogadores**.
  - Se reportam resultados diferentes, aparece **Divergência** em vermelho e a próxima rodada fica bloqueada até o organizador clicar no resultado certo.
  - Quando o organizador marca o resultado, ele vale e o jogador não consegue mais mudar.
  - O jogador não consegue mexer em nenhuma outra mesa, rodada ou torneio.
- **Deck lists:** no torneio, botão **Enviar minha lista** (ou aba **Decks**) → nome, PIN (o mesmo do resultado), nome do deck e a lista colada do jogo.
  - A lista é opcional; o nome do deck é obrigatório. A caixa do nome sugere os decks que já existem, para todo mundo escrever igual.
  - No torneio seguinte, o site já preenche com a última lista do jogador. É só conferir e salvar.
  - Todo mundo vê as listas na aba **Decks** de cada torneio. O organizador pode adicionar, corrigir ou remover a lista de qualquer jogador.
- **Meta:** menu **Meta**, por mês ou todo o período.
  - Para cada deck mostra: quantos jogaram, vitórias/derrotas/empates e % de vitórias (sem byes e sem espelhos), quantas vezes chegou ao top cut, títulos e melhor colocação.
  - Clicando num deck aparecem os confrontos contra cada outro deck e quem jogou com ele, com botão para ver a lista.
- Backup: de vez em quando clique em **Exportar backup** e guarde o `.json` (pode até subir numa pasta `backups/` deste repositório).

## Bom saber
- **Plano grátis do Supabase pausa o projeto depois de 7 dias sem nenhum acesso.** Os dados não somem: basta entrar no painel do Supabase e clicar em **Restore project**. Se a liga tem torneio toda semana, isso não costuma acontecer.
- Para adicionar um organizador que cria a própria senha:
  1. No Supabase, **Authentication → URL Configuration → Site URL**: coloque o endereço do site (ex.: `https://gabrielmesquitaa.github.io/Liga-Topdeck/`). É para lá que o e-mail de confirmação leva.
  2. **Authentication → Sign In / Providers**: ligue **Allow new users to sign up**.
  3. A pessoa abre o site → **Entrar como organizador** → **Criar conta de organizador**, cria e-mail e senha e confirma pelo e-mail que recebe.
  4. No **SQL Editor**: `insert into public.organizers (email) values ('email.dela@exemplo.com');`
  5. Desligue de novo **Allow new users to sign up**.
- **Pontos do ranking:** 3 por vitória e 1 por empate em cada torneio (contam o bye e as vitórias no top cut).
  - Torneios criados antes de 09/12/2026 e os resultados anteriores ao site continuam por colocação: 1º lugar 6 · 2º lugar 3 · 3º lugar 1.
  - **Resultados anteriores** (botão no Ranking, só organizadores): quantos torneios cada jogador jogou fora do site e quantas vezes ficou em 1º, 2º e 3º neles. A coluna Torneios do ranking geral soma esses com os do site. Somam no ranking geral (Todo o período), não nos meses. Use o mesmo nome do jogador no site para somar junto.
- **Corrigir partidas (só organizadores):** na aba Rodadas, escolha a rodada (R1, R2…). Dá para mudar o resultado de qualquer rodada, inclusive com o torneio já finalizado; classificação, resultado final e ranking se atualizam sozinhos.
  - **Trocar jogadores / mesas:** toque num jogador e depois em outro para trocar os dois de lugar (também com o bye). As mesas mexidas perdem o resultado. O site avisa se a troca criar uma revanche.
  - **Refazer pareamento:** na rodada atual, sorteia um novo pareamento e apaga os resultados dela.
  - No top cut, dá para corrigir a última fase mesmo depois de finalizado (corrigir a final muda o campeão).
- Encerrar antes da hora: **Encerrar torneio agora** (aba Rodadas ou Top cut). Partidas sem resultado e rodadas que faltam não contam.
- Corrigir um torneio já encerrado: **Reabrir torneio**, corrija a última rodada e encerre de novo. Enquanto está reaberto, ele sai do ranking.
- Para remover: `delete from public.organizers where email = 'email@x.com';`
