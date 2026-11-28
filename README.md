# MULHER+ 🌸

Plataforma responsiva de autocuidado feminino, construída com HTML, CSS e JavaScript puro.

## Como executar
1. Baixe e extraia o ZIP.
2. Abra a pasta `MULHER_PLUS`.
3. Abra `index.html` no navegador. Para testar como um site, também pode usar a extensão Live Server do VS Code.

## Publicar no GitHub
1. Crie um repositório no GitHub.
2. Envie todos os arquivos e pastas desta pasta para o repositório.
3. Em **Settings → Pages**, escolha **Deploy from a branch**, selecione `main` e a pasta `/ (root)`.
4. Salve. O GitHub Pages publicará o site.

## Estrutura
- `index.html`: estrutura e conteúdo das telas.
- `css/style.css`: identidade visual e responsividade.
- `js/app.js`: navegação, receitas, hábitos, diário, perfil e interações.

## Importante sobre dados e segurança
Esta é uma primeira versão frontend funcional. Os registros são guardados no `localStorage` do navegador e permanecem apenas naquele dispositivo/navegador. **Ainda não há cadastro/login real, sincronização em nuvem nem banco de dados multiusuário.** Não use esta versão para guardar informações médicas sensíveis. Para habilitar contas individuais e sincronização, será necessário configurar Firebase Authentication, Firestore e regras de segurança antes de disponibilizar a plataforma ao público.

## Conteúdo externo
As fotografias são carregadas do Unsplash e os links de atividade abrem pesquisas no YouTube. É necessária conexão com a internet para esses recursos. Os links levam a resultados de busca, não a vídeos próprios incorporados.

## Personalização
Edite os arrays `recipes`, `workouts` e `quotes` em `js/app.js` para adicionar conteúdos. Revise informações de saúde com profissionais qualificados antes de publicar.
