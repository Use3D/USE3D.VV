# Use3D — site e GitHub Pages

Site estático de orçamento online, modelagem e impressão 3D. Os arquivos publicados ficam em `docs/`:

- `docs/index.html` — página principal com duas portas: cliente print-on-demand (Creation Lab + formulário interativo de orçamento pelo site em `.3MF`, `.STL`, modelagem 3D, tamanho, quantidade, material e envio formatado direto para o WhatsApp) e maker (estimador grátis + painel local de pedidos no navegador)
- `docs/studio.html` — página do Use3D Studio (SaaS para makers): plano Free local disponível e Premium em lista de espera, sem checkout enquanto backend/pagamento não existirem
- `docs/termos.html` — Termos de Uso
- `docs/privacidade.html` — Política de Privacidade
- `docs/lgpd.html` — LGPD e Direitos do Titular (Lei nº 13.709/2018)
- `docs/404.html` — página de erro 404 personalizada
- `docs/robots.txt`, `docs/sitemap.xml` e `docs/site.webmanifest` — arquivos de indexação/SEO e manifesto web
- `docs/assets/` — imagens, fontes, imagem Open Graph (`og-use3d.jpg`) e estilos/scripts compartilhados (`legal.css`, `legal.js`)

O ZIP na raiz é uma cópia do pacote original, não é usado na publicação.

## Use3D Studio — Free local e Premium futuro

A etapa atual roda 100% no navegador, sem servidor de aplicação:

- **Estimador:** calcula filamento (com perdas), máquina/tempo, extras, custo unitário, preço sugerido com margem e total por quantidade.
- **Painel local:** pedidos, status, prazo, pago/a receber ficam apenas em `localStorage` no navegador do maker (`use3d_studio_painel_v1`), com exportação CSV. Não publica nem envia dados de clientes.
- **Premium honesto:** sincronização em nuvem, página própria, estoque/relatórios e assinatura dependem de uma etapa futura com contas, banco de dados e pagamento. Até lá, a página `studio.html` usa lista de espera pelo WhatsApp e não vende assinatura.

Para transformar o Premium em produto pago, será necessária uma aplicação separada (contas/banco/pagamento) ligada a partir deste site estático; não tente coletar senhas ou pagamentos em formulários do GitHub Pages.

## Publicação

O GitHub Pages deste repositório está configurado para publicar a pasta `/docs` da branch `main`. Depois que as alterações desta branch forem incorporadas à `main`, o GitHub publicará o site automaticamente em:

https://use3d.github.io/USE3D.VV/

Para conferir a publicação, acesse **Settings → Pages** e verifique se a origem está em **Deploy from a branch**, branch `main`, pasta `/docs`. Acompanhe também **Actions** ou a seção de implantação do repositório. A publicação pode levar alguns minutos.

## Visualizar e editar

Para testar localmente, execute na raiz do repositório:

```bash
python3 -m http.server 8000 --directory docs
```

Acesse `http://localhost:8000/`. Mantenha imagens, fontes e recursos em `docs/assets/` e use caminhos relativos para que funcionem também no endereço do GitHub Pages. Os links de orçamento e contato apontam para o WhatsApp (`+55 28 99966-9974`) e Instagram (`@use3d.vv`) atuais cadastrados no site.
