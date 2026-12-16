# Chat Secreto (Canal) com Firebase

O `index.html` deste pacote é a versão do repositório
`pedrojosgoddardrodrigues-web/Chat-Secreto` com o Firebase no lugar do
ntfy.sh: mesma cara de WhatsApp, mesmo login por nome + sala + senha
(sem conta Google, sem ID), mas as mensagens ficam no Firestore do seu
projeto `chat--uwu` e não somem depois de 12 horas.

Como a privacidade funciona:

- A senha da sala deriva uma chave AES-GCM no aparelho (PBKDF2).
  O Firebase só guarda o texto **criptografado**; nem você, no console,
  consegue ler as conversas.
- O nome da sala também não vai para o banco: a sala vira um hash de
  `sala|senha`. Só quem digita a mesma sala e a mesma senha cai na
  mesma conversa e consegue descriptografar.
- O login no Firebase é **anônimo** (invisível para quem usa): ele só
  existe para as regras do Firestore poderem recusar quem não passou
  pelo site e para o "apagar para todos" só funcionar nas próprias
  mensagens.
- **Histórico grande**: a sala abre nas últimas 100 mensagens e
  carrega páginas anteriores conforme você rola para cima, sem
  limite de idade. As mensagens não expiram.
- **Áudios longos**: a gravação usa 32 kbps (voz nítida ocupando
  pouco) e o áudio criptografado é fatiado em vários documentos,
  então dá para mandar dezenas de minutos, até 15 MB por áudio.
  Os pedaços só são baixados quando alguém aperta o play, para o
  histórico abrir rápido mesmo cheio de áudios.
- **Sala em grupo**: quantas pessoas quiserem entram com a mesma
  sala e senha, cada uma com seu nome. O topo mostra quem está na
  sala e quem está digitando, cada pessoa tem uma cor no nome e
  aparece um aviso quando alguém entra. Convidar é só passar o
  nome da sala e a senha.

## 1. Firebase (uma vez só)

No [console do Firebase](https://console.firebase.google.com/), projeto
`chat--uwu`:

Não precisa criar projeto novo: o pacote já aponta para o seu projeto
`chat--uwu`. Se um dia quiser um projeto separado só para este chat,
crie o projeto, registre um app da Web e troque o `firebaseConfig`
no `index.html` pelo que o console mostrar.

1. **Authentication > Sign-in method**: ative o provedor **Anônimo**
   e salve.
2. **Firestore Database > Regras**: apague o conteúdo, cole todo o
   conteúdo de `firestore.rules` deste pacote e clique em **Publicar**.
   As regras cobrem só o Chat-Secreto (`rooms`): mensagens, presença
   do grupo e pedaços de áudio. Todo o resto do banco fica fechado.
3. Não precisa criar coleção nem índice: a coleção `rooms` nasce
   sozinha na primeira mensagem.

## 2. GitHub

1. No repositório `Chat-Secreto`, substitua o `index.html` pelo
   `index.html` deste pacote (botão **Add file > Upload files**,
   arrastando o arquivo, ou editando o arquivo e colando o conteúdo).
   Opcional: suba também o `firestore.rules` e este `README.md` para
   deixar o repositório documentado — eles não afetam o site.
2. Faça o commit na branch `main`. Se o GitHub Pages já está ativo
   publicando a raiz da `main`, o site atualiza sozinho em um ou dois
   minutos, no mesmo endereço de antes.

## 3. Teste

1. Abra o site, entre com um nome, uma sala e uma senha.
2. Em outros aparelhos ou abas anônimas, entrem com outros nomes e a
   **mesma sala e senha**. Confiram a lista de quem está na sala no
   topo, o "digitando…" e o aviso de entrada.
3. Gravem um áudio de alguns minutos e ouçam do outro lado. Rolem a
   conversa para cima para ver o histórico carregando.
4. Teste "apagar para todos" numa mensagem sua: ela some para todos.
5. Se aparecer "Falta ativar o login anônimo", volte ao passo 1.1.
   Se aparecer "O Firebase recusou o acesso", volte ao passo 1.2.

## Avisos honestos

- **O repositório não é secreto de verdade**: ele é público (dá para
  abrir sem login), então qualquer pessoa pode ver o código e a
  configuração do Firebase — isso é normal e a `apiKey` é pública por
  natureza. O que protege a conversa é a **senha da sala**: use uma
  senha longa, que não seja o nome de ninguém nem uma data, e passe
  ela para a outra pessoa por outro canal.
- Quem souber a sala e a senha entra no grupo e lê o histórico
  inteiro. Trocar a senha cria uma sala nova e vazia;
  as mensagens antigas ficam no banco, criptografadas e ilegíveis
  sem a senha antiga.
- As mensagens não expiram mais. Para limpar uma sala de verdade,
  apague os documentos dela em **Firestore Database > Dados > rooms**
  no console (você vai ver só códigos criptografados).
- "Apagar para todos" só funciona no aparelho que enviou a mensagem,
  porque é ele que tem a identidade anônima dona dela.
