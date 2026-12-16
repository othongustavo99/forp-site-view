<div align="center">

# FORP | Website institucional

**Front-end Engineering · Experiência digital · Projeto comercial**

Plataforma web institucional desenvolvida para uma empresa real de medicina ocupacional e segurança do trabalho, com atendimento em São Paulo e Minas Gerais.

[![Site oficial](https://img.shields.io/badge/Site%20oficial-www.forp.com.br-146347?style=for-the-badge)](https://www.forp.com.br/)
![Status](https://img.shields.io/badge/Status-Em%20produ%C3%A7%C3%A3o-16834F?style=for-the-badge)

![Astro](https://img.shields.io/badge/Astro-FF5D01?style=flat-square&logo=astro&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

[Case comercial](#case-comercial) · [Interface](#interface) · [Funcionalidades](#funcionalidades) · [Arquitetura](#arquitetura) · [Engenharia](#engenharia-e-qualidade) · [Autoria](#autoria-e-portfólio)

Desenvolvido por **[@othongustavo99](https://github.com/othongustavo99)**, por meio da **[Frequência40](https://frequencia40.com.br/)**.

<a href="https://www.forp.com.br/"><img src="assets/screenshots/image1.jpeg" alt="Página inicial do site institucional FORP, com navegação, apresentação da empresa e acesso a serviços e unidades" width="100%" /></a>

*Captura do projeto publicado — clique para visitar o site oficial.*

</div>

---

## Case comercial

A **FORP — Segurança e Saúde do Trabalho** atua em medicina ocupacional, engenharia de segurança e capacitação profissional. O projeto consiste na criação de uma nova presença digital institucional, com foco em organizar informações técnicas, facilitar a descoberta de serviços e aproximar o visitante da unidade responsável pelo atendimento.

O site foi aprovado pelo cliente e está publicado em seu domínio oficial. Trata-se de uma entrega comercial da Frequência40, não de um exercício acadêmico ou uma interface conceitual.

<div align="center">

| 30 serviços | 5 localidades | 3 especialidades | 2 estados |
| :---: | :---: | :---: | :---: |
| Catálogo pesquisável | Atendimento regional | Organização de conteúdo | SP e MG |

</div>

### Desafio de negócio

Apresentar um portfólio extenso de serviços especializados em uma experiência simples, acessível e coerente com a identidade da empresa. A estrutura precisava contemplar diferentes localidades, inclusive unidades que compartilham um canal de atendimento, e permitir que o público encontre informações sem percorrer páginas excessivamente complexas.

### Solução entregue

Uma arquitetura web estática e modular, com conteúdo estruturado em TypeScript, interface responsiva, catálogo com busca e filtros, galerias de fotografias e seleção de unidade para contato. O projeto combina comunicação institucional e engenharia front-end, com rotinas de validação e preparação de publicação.

## Interface

### 01 — Especialidades e navegação por serviços

Organização visual das três áreas de atuação: medicina ocupacional, engenharia de segurança e treinamentos em normas regulamentadoras. Os cartões conduzem o visitante ao conteúdo especializado e ao catálogo completo.

<div align="center">
  <img src="assets/screenshots/image2.jpeg" alt="Seção de especialidades da FORP com três cartões de navegação e imagens institucionais" width="100%" />
</div>

### 02 — Unidades e galeria institucional

Apresentação das instalações com fotografias reais, identificação das localidades e atalhos para informações de contato. A galeria permite ampliar imagens e navegar entre as fotografias disponíveis.

<div align="center">
  <img src="assets/screenshots/image3.jpeg" alt="Galeria de fotografias das unidades da FORP em Cambuí, Monte Verde e Bragança Paulista" width="100%" />
</div>

## Funcionalidades

| Recurso | Implementação |
| :--- | :--- |
| **Catálogo de serviços** | 30 serviços organizados em três especialidades, com descrições e links para conteúdo detalhado. |
| **Busca e filtros** | Pesquisa no navegador com normalização de acentos, tratamento de termos de NRs, filtros por categoria e atualização da contagem de resultados. |
| **Atendimento por unidade** | Cinco localidades associadas a três linhas de atendimento, com seleção regional, links de WhatsApp contextualizados e chamadas telefônicas. |
| **Galeria de fotografias** | Navegação entre imagens, ampliação em diálogo nativo, recursos responsivos e carregamento sob demanda. |
| **Conteúdo institucional** | Apresentação da empresa, especialidades, convênio, unidades, dúvidas frequentes, contato e privacidade. |
| **Experiência responsiva** | Layout adaptado a diferentes tamanhos de tela, navegação mobile e atalhos de contato. |
| **SEO técnico** | Metadados, URLs canônicas, sitemap, robots.txt e separação entre prévia não indexável e produção. |
| **Validação automatizada** | Análise do código, build, auditoria de rotas, links internos, experiência e conteúdo público. |

## Arquitetura

A aplicação utiliza **Static Site Generation (SSG)** com Astro. O conteúdo institucional é organizado em módulos de dados, reutilizado pelos componentes e transformado em páginas HTML durante o build. As interações que precisam de estado são executadas no navegador, sem exigir um backend próprio de atendimento ou banco de dados para o site.

```mermaid
flowchart TD
    D[Dados TypeScript e manifestos de mídia] --> A[Astro: páginas e componentes]
    M[Fotos originais] --> S[Sharp: variantes WebP]
    S --> A
    A --> B[Build estático]
    B --> P[Pós-build: SEO e arquivos de publicação]
    P --> H[Cloudflare Workers: arquivos estáticos]
    H --> V[Navegador: catálogo, galeria e navegação]
    V --> W[WhatsApp ou ligação telefônica]
    G[GitHub Actions] --> Q[Verificação de código, build e auditorias]
    Q -. valida .-> B
```

### Stack tecnológica

| Tecnologia | Responsabilidade |
| :--- | :--- |
| **Astro** | Geração estática, layouts e componentes reutilizáveis. |
| **TypeScript** | Modelagem do conteúdo, regras de navegação e interações no cliente. |
| **HTML, CSS e SVG** | Interface, identidade visual, responsividade e ícones. |
| **Node.js** | Scripts de auditoria, processamento de mídia e pós-build. |
| **Sharp** | Geração de variantes WebP responsivas, sem modificar as imagens originais. |
| **Cloudflare Workers / Wrangler** | Configuração de distribuição dos arquivos estáticos e página de erro. |
| **Git / GitHub Actions** | Versionamento e integração contínua para verificação de qualidade. |

## Engenharia e qualidade

### Organização e manutenção

Separação entre conteúdo, componentes, páginas, estilos e automações de desenvolvimento. A estrutura do projeto-fonte inclui:

```text
src/
├── components/       # Catálogo, galeria, navegação e seletor de unidades
├── data/             # Serviços, unidades, FAQs e manifestos de mídia
├── layouts/          # Estrutura compartilhada das páginas
├── pages/            # Rotas institucionais
└── styles/           # Identidade visual e layout responsivo
public/               # Fotografias, ícones e recursos estáticos
scripts/              # Auditorias, otimização de imagens e SEO
.github/workflows/    # Validação automatizada
```

### Decisões técnicas relevantes

- **Busca sem infraestrutura adicional:** indexação de termos no navegador, normalização de acentos e números de NRs, filtros e estados de interface para resultados vazios.
- **Melhoria progressiva:** o catálogo é renderizado como HTML antes da ativação das interações em JavaScript; links de contato e fotografias possuem destinos navegáveis.
- **Acessibilidade:** uso de HTML semântico, estados de foco, atributos ARIA, diálogos nativos e textos alternativos. Essas medidas não equivalem a uma certificação formal de acessibilidade.
- **Pipeline de mídia:** geração de variantes WebP de até 480, 960 e 1600 pixels de largura conforme a resolução original, com `srcset`, dimensões explícitas e carregamento adequado ao contexto.
- **Controle de publicação:** configuração específica de produção para o domínio oficial, evitando indexação de endereços de prévia.
- **Integração contínua:** workflow do GitHub Actions para executar análise Astro, build e auditorias em pushes e pull requests.

### Implantação e continuidade operacional

O projeto inclui planejamento de migração do site para o domínio existente, contemplando HTTPS, DNS, redirecionamentos, SEO e preservação dos registros associados ao e-mail corporativo. A publicação foi planejada separadamente da infraestrutura de webmail, reduzindo o risco de interferência entre serviços independentes.

O site encaminha o visitante aos canais de atendimento da FORP e não funciona como prontuário eletrônico nem como sistema de coleta de dados médicos.

## Valor entregue

- Presença digital institucional publicada em domínio próprio.
- Organização centralizada das especialidades e dos 30 serviços.
- Acesso facilitado aos canais de atendimento de cinco localidades.
- Estrutura de conteúdo reutilizável e preparada para manutenção evolutiva.
- Processo de validação técnica e publicação documentado.

Os itens representam funcionalidades e entregas verificáveis, não estimativas de crescimento de tráfego, conversão ou desempenho.

## Autoria e portfólio

Projeto desenvolvido por **[@othongustavo99](https://github.com/othongustavo99)** por meio da **Frequência40**, no contexto de serviços de desenvolvimento e gestão tecnológica prestados a um cliente comercial.

A experiência demonstrada abrange desenvolvimento front-end, arquitetura de informação, UI/UX, integração com canais de contato, otimização de mídia, SEO técnico, automação de validações e implantação web.

Este repositório é destinado à apresentação profissional do projeto. O código-fonte comercial e a documentação interna permanecem no repositório privado. A identidade visual e o material institucional pertencem aos respectivos titulares.

---

<div align="center">

**FORP · Projeto desenvolvido pela Frequência40**

[Site em produção](https://www.forp.com.br/) · [GitHub do desenvolvedor](https://github.com/othongustavo99) · [Frequência40](https://frequencia40.com.br/)

*Programando o futuro.*

</div>
