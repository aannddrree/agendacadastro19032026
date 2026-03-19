# agendacadastro19032026

App simples de cadastro que envia os dados para a API de mock:
`https://69bc4f580915748735bbd1ca.mockapi.io/myagenda`

## Como executar (passo a passo)

1. Abra este projeto no VS Code ou na sua IDE Flutter preferida.
2. No terminal, instale as dependências:

```bash
flutter pub get
```

3. Execute o app em um emulador ou dispositivo conectado:

```bash
flutter run
```

4. Na tela do app, preencha os campos:
   - **Nome**
   - **Telefone**

5. Toque em **Enviar**.

6. Se o cadastro for enviado com sucesso, você verá a mensagem:
   > "Cadastro enviado com sucesso!"

7. Se houver erro, a mensagem mostrará o código HTTP ou o motivo da falha.

## Como funciona (resumo)

- A UI é uma tela única com dois campos de texto e um botão.
- Ao clicar em "Enviar", o app faz um POST para a URL:
  `https://69bc4f580915748735bbd1ca.mockapi.io/myagenda`
- O payload enviado é:

```json
{
  "nome": "<nome>",
  "telefone": "<telefone>"
}
```

---

### Nota
Este projeto foi adaptado para a aula com foco em código mínimo e funcionamento rápido.
