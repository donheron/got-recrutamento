PASSO A PASSO - SITE DE RECRUTAMENTO GOT

1) SUPABASE
- supabase.com > New project (plano Free).
- SQL Editor > cole o conteudo de supabase.sql > Run.
- Project Settings > API: copie "Project URL" e a chave "anon public".
- Abra o index.html e cole nos campos SUPABASE_URL e SUPABASE_ANON_KEY.
- NUNCA use a chave service_role no site.

2) FUNDO
- Salve a imagem de fundo gerada como fundo.png nesta mesma pasta.
  (Sem ela o site usa fundo preto.)

3) GITHUB (repo got-recrutamento, publico)
- Na pagina do repositorio: "uploading an existing file".
- Arraste index.html, logo.jpg, fundo.png > Commit changes.
- Settings > Pages > Source: Deploy from a branch > main / (root) > Save.
- Em ~1 min: https://donheron.github.io/got-recrutamento/

4) VER AS INSCRICOES
- Supabase > Table Editor > candidatos (so voce enxerga).
- Para exportar: botao Export > CSV.

OBS: projetos Free do Supabase pausam apos 1 semana sem atividade; reative no painel.
