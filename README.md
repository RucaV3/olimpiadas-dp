# Olimpíadas do Natal

Site das Olimpíadas do Natal: inscrições por QR code (nome e idade), sorteio de duplas que junta gerações, resultados, placar e modo de apresentação.

- `index.html`: o site todo.
- `config.js`: configuração do Firebase (Realtime Database + Authentication).
- `database.rules.json`: regras da base de dados. Troca `UID_DO_ANFITRIAO` pelo UID da conta do anfitrião e cola-as em Realtime Database → Regras.

Convidados entram sem conta (autenticação anónima) e só conseguem inscrever-se e ver o placar. Só a conta de email do anfitrião pode mudar equipas, provas e resultados. Para entrar como anfitrião, abre o site com `#anfitriao` no fim do endereço.

## Jogos de outros grupos

`?novo` cria um jogo separado, que abre em `?jogo=código` e fica guardado em `jogos/código`. O jogo original continua em `estado` e `inscritos`. É anfitrião quem abrir o link com `#dono=chave`; a chave está em `chaves/código`, que ninguém consegue ler. É preciso ter as regras de `database.rules.json` coladas no Firebase antes de publicar.
