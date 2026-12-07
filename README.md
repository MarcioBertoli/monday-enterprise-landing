# monday-enterprise-landing

Recriação (em português) da landing page **monday.com para Enterprise**, em um único arquivo HTML estático, sem dependências de build.

> ⚠️ Projeto de referência/estudo. **Não é afiliado à monday.com.** Marcas, textos e conteúdos originais pertencem aos respectivos titulares. As imagens originais foram substituídas por mockups em CSS.

## Como rodar

É um site estático. Basta abrir o arquivo no navegador:

```
index.html
```

Ou servir localmente (recomendado para desenvolvimento):

```bash
# Python
python -m http.server 8000
# depois abra http://localhost:8000
```

## Estrutura

```
index.html   # página completa (HTML + CSS inline)
README.md
```

## Como colaborar (3 sócios)

1. Clonar o repositório:
   ```bash
   git clone https://github.com/MarcioBertoli/monday-enterprise-landing.git
   cd monday-enterprise-landing
   ```
2. Criar uma branch para a sua tarefa:
   ```bash
   git checkout -b minha-feature
   ```
3. Commitar e enviar:
   ```bash
   git add .
   git commit -m "descreve a mudança"
   git push -u origin minha-feature
   ```
4. Abrir um Pull Request no GitHub para revisão dos outros sócios antes de juntar na `main`.

## Próximos passos (ideias)

- [ ] Separar o CSS em arquivo próprio (`styles.css`)
- [ ] Substituir mockups por imagens/screenshots reais do produto
- [ ] Tornar o formulário de contato funcional (back-end ou serviço de formulário)
- [ ] Adicionar responsividade fina para telas muito pequenas
- [ ] Deploy (GitHub Pages / Netlify / Vercel)
