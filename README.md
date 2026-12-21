# solutionsnowit.com

Site institucional da Nowit Tech Solutions (GitHub Pages, site de usuário `junior1806.github.io`).

- `index.html`: página inicial com os serviços (ServiceNow, produtividade com IA, robô de WhatsApp) e contato.
- `en/`, `es/`, `fr/`: versões em inglês, espanhol e francês, geradas a partir do `index.html` em português
  pelo repositório privado de traduções (`junior1806/nowit-site-traducoes`). Não editar à mão: mude o texto
  em português, atualize `traducoes.json` lá e rode `python3 gerar.py gerar <pasta deste repo>`.
- `assets/`: CSS, logotipo e imagem de compartilhamento (Open Graph).
- `404.html`, `robots.txt`, `sitemap.xml`.
- `reforma/index.html`: redireciona /reforma/ para /reforma-tributaria/.

O guia da Reforma Tributária fica em solutionsnowit.com/reforma-tributaria/ e vem de outro repositório
(`junior1806/reforma-tributaria`). Não criar a pasta `reforma-tributaria/` aqui e não apagar o `CNAME`.
