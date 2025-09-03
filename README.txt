# Vitrine Brasil — Pacote com Gerador (Windows)
## Como usar (2 cliques, sem instalar nada)
1) Descompacte este ZIP.
2) Abra a pasta **tools** e dê 2 cliques em **Clique_para_GERAR.bat**.
   - Ele vai ler as URLs de **tools/seed_urls.json**, coletar TODOS os produtos e gerar **data/products.json**.
3) Publique na **Vercel** (projeto estático) arrastando a pasta.

### Se quiser editar as URLs
- Abra **tools/seed_urls.json** e ajuste/adicione links de categorias.

### Arquivos principais
- **index.html / styles.css** → site da vitrine (sem preço, com WhatsApp 5544997107251).
- **data/products.json** → arquivo com os produtos (gerado automaticamente).
- **tools/gerar-produtos.ps1** → gerador (PowerShell).
- **tools/Clique_para_GERAR.bat** → atalho em 2 cliques.
