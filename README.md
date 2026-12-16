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
- **Várias salas**: a tela inicial lista as salas salvas no
  aparelho, como uma lista de conversas. Toque numa sala para abrir
  com o histórico dela, volte com a seta e entre em outra. O ×
  remove a sala só deste aparelho; o histórico continua guardado.
- **Anexos**: o clipe ao lado da caixa de mensagem abre as opções
  **Foto ou vídeo** e **Arquivo** (documento, PDF, áudio, qualquer
  tipo), até 15 MB por anexo. Vai criptografado e fatiado igual ao
  áudio longo, e só baixa quando alguém toca para abrir; foto e
  vídeo abrem na própria conversa.
- **Grupos**: em Nova conversa, escolha **Grupo**, dê um nome e uma
  senha. Quantas pessoas quiserem entram com o mesmo nome e senha,
  cada uma com seu nome e uma cor própria, sempre identificada nas
  mensagens. Toque no topo da conversa para ver os participantes
  que estão online e copiar o convite, que já abre o site com o
  nome do grupo preenchido; a senha você passa por outro canal.
  Salas funcionam do mesmo jeito, para conversas menores.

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
