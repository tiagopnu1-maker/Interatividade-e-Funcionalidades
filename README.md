# Plataforma_ONGs - Entrega III (JavaScript)

Este repositório contém a **Entrega III** do projeto — implementação JavaScript para transformar a interface em uma aplicação dinâmica (SPA básica), validação de formulários, templates e armazenamento local.

## Estrutura de pastas (gerada automaticamente)

```
Plataforma_ONGs_output/
  Plataforma_ONGs_style.css
  styled_index.html
  styled_projetos.html
  styled_voluntariado.html
  assets/  (imagens, js originais etc.)
  js/
    main.js
    router.js
    templates.js
    forms.js
    ui.js
    storage.js
```

## Funcionalidades implementadas (mínimas para a entrega)

- SPA básico com roteamento por History API (router.js)
- Templates JavaScript (templates.js) para as views: `home`, `projetos`, `voluntariado`
- Formulário com validação em tempo real e verificação de consistência (forms.js). Erros exibidos e atributos `aria-invalid` atualizados.
- Persistência simulada via `localStorage` (forms.js / storage.js)
- Componentes UI: toasts e modal (ui.js)
- Organização modular: cada arquivo JS contém responsabilidade única.
- Inclusão dos scripts nos arquivos HTML (`<script type="module" src="js/main.js"></script>`).

## Como publicar no GitHub (passos rápidos)

1. Crie um repositório público no GitHub (por exemplo `Plataforma_ONGs`).
2. No terminal, dentro da pasta `Plataforma_ONGs_output`, execute:
```bash
git init
git add .
git commit -m "Entrega III - SPA, templates, validação e armazenamento local"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/SEU_REPO.git
git push -u origin main
```
3. Substitua `SEU_USUARIO` e `SEU_REPO` pela sua conta e nome do repositório.
4. Depois de subir, o link público será `https://github.com/SEU_USUARIO/SEU_REPO`.

## Observações

- Eu não tenho acesso ao seu GitHub; por isso não posso criar o repositório/commit remoto por você. Se quiser, posso gerar um arquivo `.zip` pronto para upload (já disponível) ou explicar como automatizar o deploy com GitHub CLI.
- Posso também ajustar o roteador, adicionar lazy-loading de imagens, testes de integração ou converter para um pequeno build com Vite/Parcel se preferir.
