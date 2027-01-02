# Triagem Familiar: aviso para links antigos de confirmação

Página estática que recebia o link do e-mail de confirmação de cadastro do
app **Triagem Familiar**. O app não tem mais conta, login nem servidor
(funciona só no aparelho), então a página hoje mostra apenas um aviso para
quem abrir um link antigo.

Publicada pelo GitHub Pages em
<https://brancoviana.github.io/triagem-familiar-confirmacao/>.

## O que esta página NÃO faz

- Não tem chave, credencial, código do app nem dado de ninguém.
- Não lê nem guarda os parâmetros da URL. Links antigos podem trazer tokens
  do Supabase; o script só apaga a query e o fragmento da barra de endereço.
- Não carrega nada de fora: sem analytics, fontes, imagens ou scripts
  externos. O `Content-Security-Policy` (`default-src 'none'`) faz o
  navegador bloquear qualquer requisição que a página tente fazer.

## Se mudar o script

O CSP só permite o script cujo hash SHA-256 está no `<meta>`. Ao alterar o
script, recalcule o hash e troque o valor de `script-src`:

```sh
perl -0777 -ne 'print $1 if /<script>(.*?)<\/script>/s' index.html | openssl dgst -sha256 -binary | base64
```
