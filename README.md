# Prisões Invisíveis: a escravidão do século XXI

Site interativo desenvolvido como atividade curricular da faculdade. O projeto propõe uma reflexão sobre como a pressão profissional e acadêmica afeta a saúde mental de jovens, abordando ansiedade, burnout, depressão, vícios e rotinas de sobrecarga.

🔗 **[Acessar o site](https://kaike000708.github.io/Prisoes-Invisiveis-Site/)**

![HTML5](https://img.shields.io/badge/HTML5-000000?style=for-the-badge&logo=html5&logoColor=ffffff)
![CSS3](https://img.shields.io/badge/CSS3-000000?style=for-the-badge&logo=css3&logoColor=ffffff)
![JavaScript](https://img.shields.io/badge/JavaScript-000000?style=for-the-badge&logo=javascript&logoColor=ffffff)

![Página inicial](docs/screenshots/01_inicio.jpg)

## Sobre o projeto

Além de cumprir o objetivo acadêmico, o site foi uma oportunidade de praticar HTML, CSS e JavaScript puros, sem frameworks. A proposta foi usar animações, transições e interatividade para criar uma experiência imersiva, sem perder o cuidado que um tema sério exige.

## Experiência visual

A página inicial e a página 404 têm uma animação de chuva feita em `<canvas>`, com profundidade, vento e respingos. A abertura combina um efeito de texto digitado com frases que se alternam e uma faixa em rolagem contínua com os temas do site.

Ao longo da rolagem, os elementos entram com fade, os cards aparecem em sequência e os títulos são revelados com um efeito de cortina. Os cards ganham uma leve inclinação 3D ao passar o mouse, e os números de estatísticas e custos contam a partir do zero quando entram na tela. A navegação entre páginas tem transições animadas de entrada e saída.

## Algumas telas

| Depressão: gráfico de afastamentos | Ansiedade: respiração guiada |
|---|---|
| ![Gráfico da página de depressão](docs/screenshots/02_depressao.jpg) | ![Exercício de respiração](docs/screenshots/03_ansiedade.jpg) |

| Tabela interativa | Vícios: estatísticas |
|---|---|
| ![Tabela com busca e filtros](docs/screenshots/04_tabela.jpg) | ![Cards de estatísticas](docs/screenshots/05_vicios.jpg) |

## Recursos por página

| Página | Recurso |
|---|---|
| Depressão | Vídeo de abertura que desacelera até congelar em um quadro, partículas de poeira em `<canvas>` e um gráfico animado comparando "então" e "agora" |
| Ansiedade | Exercício guiado de respiração quadrada, com 4 segundos por fase, iniciado ao clicar no círculo |
| Vícios | Cards de estatísticas e cálculo do custo de fumar por mês e por ano |
| Tabela | Dados carregados de um arquivo JSON via `fetch`, com busca por texto, filtro por nível de atenção e ordenação por coluna, também pelo teclado |
| Fotos | Galeria com ampliação ao clicar; a tecla `Esc` fecha a imagem |
| Contato | Formulário funcional enviado pelo [Formspree](https://formspree.io/), com proteção contra spam do [Cloudflare Turnstile](https://www.cloudflare.com/products/turnstile/) |

## Acessibilidade e responsividade

O layout se adapta a telas pequenas, com menu hambúrguer no celular. O submenu "Causas" pode ser navegado pelo teclado (Tab e Enter) e mantém o atributo `aria-expanded` sincronizado para leitores de tela. Para quem ativa a preferência `prefers-reduced-motion` no sistema, as animações são reduzidas. O site também conta com uma página 404 personalizada.

<p align="center">
  <img src="docs/screenshots/06_celular.jpg" width="280" alt="Versão para celular">
</p>

## SEO e métricas

As páginas têm meta tags de descrição, Open Graph e Twitter Card, para que o link apareça com título, descrição e imagem ao ser compartilhado. Os arquivos `robots.txt` e `sitemap.xml` orientam a indexação, e o Google Tag Manager registra as métricas de acesso.

## Páginas do site

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Página inicial e abertura do site |
| `paginas/causas.html` | Causas da escravidão moderna: pobreza, desigualdade, corrupção, falta de educação e leis fracas |
| `paginas/ansiedade.html` | Ansiedade: causas, sintomas, impactos nos jovens e exercício de respiração |
| `paginas/burnout.html` | Burnout: como o estresse se agrava e como preveni-lo |
| `paginas/depressao.html` | Depressão e trabalho |
| `paginas/vicios.html` | Vícios como fuga: álcool e cigarro |
| `paginas/rotina.html` | Rotina de sobrecarga |
| `paginas/impacto.html` | Impactos da saúde mental na vida |
| `paginas/solucoes.html` | Caminhos para sair das "prisões invisíveis" |
| `paginas/reflexao.html` | Reflexão final |
| `paginas/tabela.html` | Tabela interativa com causas, sinais e prevalência de cada condição |
| `paginas/fotos.html` | Galeria das imagens usadas no site |
| `paginas/links.html` | Links úteis sobre saúde mental |
| `paginas/contato.html` | Formulário de contato |
| `404.html` | Página de erro personalizada |

## Estrutura do repositório

```
Prisoes-Invisiveis-Site/
├── css/          estilos globais, transições e um arquivo por página
├── js/           chuva, transições, tabela, formulário, galeria e demais scripts
├── json/         dados.json, usado pela tabela
├── imagens/      imagens por tema (WebP) e favicons
├── videos/       vídeo da página de depressão
├── paginas/      páginas internas
├── docs/         capturas de tela usadas neste README
├── index.html
├── 404.html
├── robots.txt
└── sitemap.xml
```

## Tecnologias e serviços

O site é feito apenas com HTML, CSS e JavaScript, sem frameworks nem etapa de build. Três serviços externos complementam o projeto: o Formspree, para o envio do formulário; o Cloudflare Turnstile, para a proteção contra spam; e o Google Tag Manager, para as métricas.

## Como rodar localmente

Abrir o `index.html` diretamente no navegador não basta, porque a página da tabela carrega o `json/dados.json` via `fetch`, e o navegador bloqueia essa requisição em arquivos locais. É preciso servir a pasta com um servidor local, como o do Python:

```bash
python -m http.server 8000
```

Depois, acesse `http://localhost:8000` no navegador.

## Publicação

O site é publicado pelo GitHub Pages, diretamente a partir deste repositório.

## Observações

Projeto desenvolvido para fins educacionais, como atividade curricular. O repositório também serve como espaço de prática e experimentação com efeitos visuais e interações em JavaScript puro.

O conteúdo tem caráter informativo e não substitui o acompanhamento de um profissional de saúde mental. Em caso de sofrimento emocional, o CVV atende gratuitamente pelo telefone 188, 24 horas por dia.
