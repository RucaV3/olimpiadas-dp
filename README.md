# Olimpíadas do Natal

Site das Olimpíadas do Natal: inscrições por QR code (nome e idade), sorteio de duplas que junta gerações, resultados, placar e modo de apresentação.

- `index.html`: o site todo.
- `config.js`: configuração do Firebase (Realtime Database + Authentication).
- `database.rules.json`: regras da base de dados. Troca `UID_DO_ANFITRIAO` pelo UID da conta do anfitrião e cola-as em Realtime Database → Regras.

Convidados entram sem conta (autenticação anónima) e só conseguem inscrever-se e ver o placar. Só a conta de email do anfitrião pode mudar equipas, provas e resultados. Para entrar como anfitrião, abre o site com `#anfitriao` no fim do endereço.
