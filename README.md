# Site da Panificadora Trigo de Ouro

Site estático (HTML, CSS e JavaScript), sem servidor e sem banco de dados.
Por isso não precisa de nenhuma máquina ligada: o Cloudflare guarda os arquivos e entrega o site.

## Estrutura
- `public/` : o site (index.html, pasta img/, _headers, robots.txt)
- `wrangler.jsonc` : configuração para publicar com a ferramenta do Cloudflare

## Opção A: a mais simples (sem GitHub, sem instalar nada)
1. No painel do Cloudflare, vá em Workers & Pages e crie um projeto Pages com "Drag and drop your files" (Upload direto).
2. Arraste o arquivo `site-para-cloudflare-pages.zip` (ou o conteúdo da pasta `public`).
3. Clique em Deploy. O site fica no ar em um endereço `.pages.dev`.
Para atualizar, repita o upload com os arquivos novos. Atenção: um projeto criado assim não pode ser trocado depois para deploy automático por Git.

## Opção B: deploy automático a cada alteração (recomendada)
1. Crie um repositório no GitHub e envie esta pasta inteira.
2. No Cloudflare, em Workers & Pages, crie um projeto conectando ao GitHub e escolha o repositório.
3. Não precisa de comando de build. Em "diretório de saída" (output directory) use `public`.
4. A partir daí, cada vez que você alterar um arquivo no GitHub, o Cloudflare publica o site sozinho.

## Opção C: pela linha de comando
Com o Node instalado, dentro desta pasta: `npx wrangler deploy`

## Domínio próprio
No projeto do Cloudflare, abra Custom domains e adicione o seu domínio (por exemplo, padariatrigodeouro.com.br). Se o domínio já estiver no Cloudflare, o DNS é configurado automaticamente.

## Como editar
Abra `public/index.html` em qualquer editor de texto. Endereço, telefone, horários, e-mail e links (WhatsApp, Instagram, Maps) estão no próprio arquivo. As fotos ficam em `public/img/`: para trocar uma, substitua o arquivo mantendo o mesmo nome.
