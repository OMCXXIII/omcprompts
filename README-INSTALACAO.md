
```markdown
# OMCprompts — pacote de recuperação

## Estado do repositório analisado

O `index.html` que estava publicado continha código Deno/TypeScript de Edge Function, não HTML. O repositório tinha somente esse arquivo na branch `main`. O pacote separa agora frontend, configuração pública e backend.

## 1. Configurar antes de publicar

Edite `config.js` com a URL do projeto Supabase e a chave `anon`/publishable pública.

Não coloque `service_role`, token do Mercado Pago nem webhook secret no navegador.

## 2. Supabase

- Execute `supabase/migrations/20261218_omcprompts.sql` no SQL Editor.
- Crie os buckets privados `pdfs-gratis` e `pdfs-premium` (o SQL já tenta criá-los).
- Faça upload dos PDFs e cadastre os caminhos em `prompt_packs.file_path`.
- Para grátis, use bucket `pdfs-gratis`; para premium, `pdfs-premium`.
- Configure os secrets:
  - `MP_ACCESS_TOKEN`
  - `SITE_URL=https://omcxxiii.github.io/omcprompts/`
  - `SITE_ORIGIN=https://omcxxiii.github.io`
  - `COMMISSION_PCT=30`
  - `SUPABASE_URL`
  - `SUPABASE_SERVICE_ROLE_KEY`
- Deploy:
  - `supabase functions deploy omc-api`
  - `supabase functions deploy omc-webhook`

## 3. GitHub Pages

Publique `index.html` e `config.js` na raiz da branch usada pelo GitHub Pages.

## 4. Importante sobre o estado atual

- Pix manual cria pedido pendente; aprovação precisa ser feita de forma segura no painel Supabase até existir um módulo administrativo autenticado.
- Recuperação exige e-mail + código de acesso do pedido. O código é devolvido no retorno do checkout; oriente o comprador a guardar a informação.
- O contador de compartilhamentos evita liberação local falsa, mas não prova que houve compartilhamento humano; visitas podem ser simuladas. É uma barreira promocional, não antifraude.
- Antes de vender, teste um pedido real de baixo valor em sandbox/conta de teste e valide o webhook.
- O pacote não migra automaticamente dados antigos nem altera o banco já existente. Faça backup e compare o schema antes de executar em produção se já houver tabelas com esses nomes.
```
