# Triagem Familiar: página de confirmação de e-mail

Página estática para onde o link do e-mail de confirmação de cadastro do app
**Triagem Familiar** leva. Ela diz, em português, se o e-mail foi
confirmado, se o link expirou ou se houve uma falha (aberta sem nada na
URL, mostra só uma orientação neutra) e, no Android, mostra o botão "Abrir o app"
(`triagemfamiliar://email-confirmado`).

Publicada pelo GitHub Pages em
<https://brancoviana.github.io/triagem-familiar-confirmacao/>.

## O que esta página NÃO faz

- Não tem chave, credencial, código do app nem dado de ninguém.
- Não lê, guarda nem envia os tokens ou códigos que o Supabase coloca na
  URL. O script só verifica se eles **existem** e consulta o código de
  **erro**, para escolher a mensagem. Depois troca a query e o fragmento da
  barra de endereço por um marcador fixo (`#confirmado`, `#expirado` ou
  `#falha`), para que recarregar a página mostre a mesma mensagem.
- Não carrega nada de fora: sem analytics, fontes, imagens ou scripts
  externos. O `Content-Security-Policy` (`default-src 'none'`) faz o
  navegador bloquear qualquer requisição que a página tente fazer.
- O botão "Abrir o app" não passa nenhum parâmetro para o app.

## Se mudar o script

O CSP só permite o script cujo hash SHA-256 está no `<meta>`. Ao alterar o
script, recalcule o hash e troque o valor de `script-src`:

```sh
perl -0777 -ne 'print $1 if /<script>(.*?)<\/script>/s' index.html | openssl dgst -sha256 -binary | base64
```
