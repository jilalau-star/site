# Publicação do Studio Integra

## Projeto

Este é um site estático feito com HTML, CSS e JavaScript puros. Não usa framework, dependências de pacote, servidor de aplicação ou etapa de build. O arquivo de entrada é `index.html`; imagens e demais arquivos ficam em `assets/`.

## Configuração Vercel

O arquivo `vercel.json` define o preset como **Other**, desativa comandos de instalação e build, publica a pasta raiz (`.`) e mantém as URLs sem extensão. A rota `/` é servida pelo `index.html`; os links internos são âncoras da própria página, então não precisam de fallback de SPA nem de rewrites.

Ao importar o repositório, configure a raiz do projeto para a pasta que contém `index.html` e `vercel.json`. Se os arquivos do site estiverem na raiz do repositório, use `./`.

## Passos no painel da Vercel

1. Coloque os arquivos desta pasta em um repositório GitHub. Mantenha `index.html`, `styles.css`, `script.js`, `vercel.json` e `assets/` juntos na raiz do projeto.
2. Entre em Vercel e escolha **Add New → Project**.
3. Importe o repositório GitHub que contém o site.
4. Em **Root Directory**, selecione a pasta onde estão `index.html` e `vercel.json`.
5. Confirme o preset **Other**. Não informe comandos de build ou instalação; a saída é a própria pasta raiz (`.`).
6. Clique em **Deploy**. A Vercel fornecerá uma URL `*.vercel.app`.
7. Depois do deploy, abra a URL em celular e computador e confira as imagens, o menu, o endereço e os links externos.

## Plano e uso comercial

O plano Hobby gratuito da Vercel é limitado a uso pessoal e não comercial. Como esta landing page divulga os serviços do Studio Integra, use um plano que permita uso comercial antes de publicá-la para o negócio. Consulte os [termos da Vercel](https://vercel.com/legal/terms) e as [regras de uso do plano Hobby](https://vercel.com/docs/limits/fair-use-guidelines), pois preços e condições podem mudar.
