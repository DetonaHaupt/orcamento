# Orçamento — PWA offline

App de controle de contas, faturas de cartão e divisão de gastos. Funciona 100% offline: os dados ficam no próprio iPhone (localStorage).

## Publicar no GitHub Pages

1. Crie um repositório (ex.: `orcamento`). Pode ser privado se o seu plano permitir Pages em repositório privado; se não, use público. Os dados **não** ficam no repositório, só o app.
2. Envie os arquivos desta pasta para a raiz do repositório:
   ```bash
   git init && git add . && git commit -m "Orçamento PWA"
   git branch -M main
   git remote add origin git@github.com:SEU_USUARIO/orcamento.git
   git push -u origin main
   ```
3. No GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)`**.
4. Em cerca de 1 minuto o app fica em https://detonahaupt.github.io/orcamento/.

## Instalar no iPhone

1. Abra o link no **Safari**.
2. Toque em **Compartilhar → Adicionar à Tela de Início**.
3. Abra pelo ícone. Depois do primeiro acesso, funciona sem internet.

## Atualizar o app

Altere os arquivos e faça `git push`. O app busca a versão nova na próxima vez que abrir com internet.

## Backup

Os dados ficam só no aparelho. Em **Ajustes → Exportar backup**, salve o `.json` no Arquivos/iCloud de vez em quando. Para trocar de aparelho, use **Restaurar backup**.

> Atenção: no iPhone, o app instalado na Tela de Início e o site aberto no Safari têm armazenamentos separados. Use sempre pelo ícone.

## Estrutura

- `index.html`: app completo (HTML, CSS e JS num arquivo só, com os dados iniciais da planilha)
- `sw.js`: service worker (cache offline)
- `manifest.webmanifest` e `icons/`: instalação como app
