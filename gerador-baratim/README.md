# Baratim Cardápios

Gerador de cardápios em uma única página, com HTML, CSS e JavaScript puros.

## Arquitetura
- index.html, styles.css e app.js: interface estática no GitHub Pages.
- worker/: Cloudflare Worker para proteger a chave da OpenAI e gerar fotos dos pratos.
- O navegador monta o PNG com Canvas; textos e preços são desenhados pelo código, não pela IA.
- Sem banco de dados e sem contas individuais nesta primeira versão. A equipe usa uma senha compartilhada guardada na sessão do navegador.

## GitHub Pages
O site fica no subdiretório gerador-baratim/ do repositório kowalskyjunior/cardapio_digital. Depois de integrar a branch à main e habilitar Pages em main / root, o endereço esperado é:
https://kowalskyjunior.github.io/cardapio_digital/gerador-baratim/

Se Pages já estiver habilitado nesse repositório, o subdiretório será publicado sem substituir o index.html que já existe na raiz.

## Cloudflare Worker
Entre em worker/ e execute:
    npx wrangler login
    npx wrangler deploy

Cadastre os segredos:
    npx wrangler secret put OPENAI_API_KEY
    npx wrangler secret put APP_PASSWORD

No painel Cloudflare, configure a variável ALLOWED_ORIGIN com:
    https://kowalskyjunior.github.io

A origem é apenas protocolo + host, sem o caminho do repositório. Faça novo deploy após configurar.

## Conectar o frontend
Após publicar o Worker, substitua workerUrl no início do app.js pela URL pública terminada em workers.dev.

## Uso
1. Abra o site, digite os pratos e preços opcionais.
2. Clique em Gerar cardápio.
3. Informe a senha compartilhada da equipe na primeira geração da sessão.
4. Aguarde as fotos e a composição do PNG.
5. Baixe a arte ou use Compartilhar no celular.

## Segurança e custos
- Nunca coloque a chave da OpenAI no HTML, CSS, JavaScript ou no repositório.
- A chave deve existir somente como Secret no Cloudflare Worker.
- Use uma senha forte em APP_PASSWORD e compartilhe apenas com a equipe.
- A senha é compartilhada, não há contas individuais nem limitação de requisições por funcionário nesta versão. Monitore o consumo.
- Cada prato gera uma chamada à API de imagens e pode gerar custo.
- Modelo padrão: gpt-image-2.6-sunburst; pode ser alterado pela variável OPENAI_IMAGE_MODEL.

## Teste local
Use VS Code Live Server na porta 5500 ou execute:
    python -m http.server 5500
Configure temporariamente ALLOWED_ORIGIN como http://127.0.0.1:5500 no Worker para testar localmente.