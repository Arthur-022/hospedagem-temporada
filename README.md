# Site da hospedagem

Site do Edifício Luma Boechat (Piúma, ES): HTML estático com animações GSAP, fotos, unidades, comodidades, avaliações, formulário de reserva e botões que abrem o WhatsApp da Patrícia com mensagem pronta.

## Como editar
Abra `index.html` e procure o bloco **CONFIGURAÇÕES** no script, perto do fim do arquivo (`WHATSAPP`, `SAUDACAO`, `MSG_RAPIDA`). Textos, endereço e avaliações estão direto no HTML.

As fotos ficam em `fotos/`. A galeria fica na seção `id="fotos"` do HTML.

## Publicar grátis no GitHub Pages
1. Crie um repositório público no GitHub (ex.: `hospedagem`).
2. Envie estes arquivos (veja os comandos abaixo, ou arraste os arquivos em "Add file > Upload files").
3. No repositório: **Settings > Pages > Branch: `main` / `(root)` > Save**.
4. Em 1 ou 2 minutos o site fica em `https://SEU-USUARIO.github.io/hospedagem/`.

```
git remote add origin https://github.com/SEU-USUARIO/hospedagem.git
git push -u origin main
```
