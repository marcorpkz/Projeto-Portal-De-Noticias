<div align="center">

<img src="assets/Tech News.svg" alt="Tech News" width="280">

### Portal de notícias sobre tecnologia feito com HTML e CSS puros

[![Ver o site](https://img.shields.io/badge/🌐_Ver_o_site-60A5FA?style=for-the-badge&logoColor=white)](https://marcorpkz.github.io/Projeto-Portal-De-Noticias/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-0F172A?style=flat-square&logo=github&logoColor=white)
![Status](https://img.shields.io/badge/status-concluído-1D4ED8?style=flat-square)

</div>

<br>

<p align="center">
  <img src="assets/preview.png" alt="Página inicial do portal Tech News" width="100%">
</p>

## 📰 Sobre o projeto

O **Tech News** é a página inicial de um portal de notícias sobre tecnologia: robótica, inteligência artificial, hologramas, realidade virtual, internet e outros temas.

Fiz este projeto durante o meu curso de programação para praticar a construção de layouts com **CSS Grid**, a organização do CSS em arquivos separados e o uso de **variáveis CSS** para manter cores e fontes consistentes. Tudo foi feito sem frameworks nem bibliotecas, só com HTML e CSS.

## ✨ Seções da página

| Seção | O que mostra |
| --- | --- |
| **Cabeçalho** | Menu, logo e busca, mais uma barra com as categorias de notícias |
| **Destaques** | Uma notícia principal grande e quatro cards menores, com o título sobre um degradê na imagem |
| **Mais lidas da semana** | Quatro cards lado a lado com imagem, categoria e resumo |
| **Destaques da Inteligência Artificial** | Matérias com título, resumo e imagem |
| **Viu isso aqui?** | Barra lateral com anúncio e uma lista de notícias rápidas |

## 🛠️ O que pratiquei

- **CSS Grid** com `grid-template-areas` para montar o layout da página inteira
- **Classes utilitárias** (`.grid`, `.gap-16`, `.text-xl`…) no estilo *utility-first*
- **Variáveis CSS** (`:root`) para a paleta de cores e a tipografia
- **CSS aninhado** (*nesting* nativo) e o seletor `:has()`
- **Pseudoelemento `::before`** para o degradê que deixa o texto legível sobre as imagens
- **HTML semântico**: `header`, `nav`, `main`, `section`, `article`, `aside`, `figure` e `figcaption`
- Fonte **Archivo** pelo Google Fonts
- Publicação do site com **GitHub Pages**

## 🎨 Paleta de cores

| Cor | Hex | Uso |
| --- | --- | --- |
| ![#0F172A](https://img.shields.io/badge/-%20%20%20%20%20-0F172A?style=flat-square) | `#0F172A` | Fundo |
| ![#1E293B](https://img.shields.io/badge/-%20%20%20%20%20-1E293B?style=flat-square) | `#1E293B` | Bordas e divisórias |
| ![#1D4ED8](https://img.shields.io/badge/-%20%20%20%20%20-1D4ED8?style=flat-square) | `#1D4ED8` | Etiquetas de categoria |
| ![#60A5FA](https://img.shields.io/badge/-%20%20%20%20%20-60A5FA?style=flat-square) | `#60A5FA` | Logo e links ao passar o mouse |
| ![#F1F5F9](https://img.shields.io/badge/-%20%20%20%20%20-F1F5F9?style=flat-square) | `#F1F5F9` | Texto principal |

## 📁 Estrutura de pastas

```
Projeto-Portal-De-Noticias/
├── index.html
├── assets/
│   ├── ads/          # imagem do anúncio
│   ├── icons/        # ícones de menu, busca e seta
│   └── images/       # imagens das notícias
└── styles/
    ├── index.css     # importa todos os outros arquivos
    ├── global.css    # reset, variáveis e layout geral
    ├── header.css    # cabeçalho e navegação
    ├── sections.css  # estilos de cada seção
    └── utility.css   # classes utilitárias
```

## 🚀 Como rodar localmente

Não precisa instalar nada. Basta clonar o repositório e abrir o `index.html` no navegador:

```bash
git clone https://github.com/marcorpkz/Projeto-Portal-De-Noticias.git
cd Projeto-Portal-De-Noticias
```

Depois é só dar dois cliques no `index.html` ou usar a extensão **Live Server** do VS Code.

---

<div align="center">

Feito por [**marcorpkz**](https://github.com/marcorpkz) 💙

</div>
