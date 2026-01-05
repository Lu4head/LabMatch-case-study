<div align="center">

# 🧩 LabMatch – Showcase

![Status](https://img.shields.io/badge/Status-Concluído-success)
![Contexto](https://img.shields.io/badge/Client-Supera%20Parque-blueviolet)
![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.5-brightgreen)
![React](https://img.shields.io/badge/React-19.1.1-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8.3-blue)

**Conectando problemas a soluções: Plataforma de Inovação Aberta desenvolvida para o Supera Parque.**

</div>

---

> ⚠️ **Nota sobre o Código Fonte:**
> Este projeto foi desenvolvido como uma solução real para o **Supera Parque de Inovação e Tecnologia**. Devido a acordos de confidencialidade e propriedade intelectual, o código-fonte da aplicação é privado. Este repositório serve como **documentação técnica, portfólio e demonstração** das funcionalidades desenvolvidas e arquitetura implementada.

---

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Funcionalidades](#-funcionalidades)
- [Galeria da Aplicação](#-galeria-da-aplicação)
- [Arquitetura do Sistema](#-arquitetura-do-sistema)
- [Tecnologias utilizadas](#-tecnologias-utilizadas)
- [Autores](#-autores)

---

## 📖 Sobre o Projeto

**LabMatch** é uma plataforma de inovação aberta desenvolvida para facilitar conexões estratégicas entre empresas, startups e instituições de pesquisa. 

O projeto foi concebido dentro da disciplina de **Fábrica de Software IV** do Centro Universitário Barão de Mauá para atender a uma demanda real do **Supera Parque**, um dos principais parques tecnológicos do Brasil.

### 🎯 O Problema e a Solução
O ecossistema de inovação precisava de uma maneira eficiente de centralizar "dores" (desafios de empresas) e "remédios" (soluções de startups/pesquisadores). O LabMatch resolve isso permitindo:

- **Empresas:** Cadastram desafios tecnológicos e buscam parceiros.
- **Solucionadores:** Apresentam suas competências e propõem soluções.
- **Matchmaking:** O sistema cruza dados para sugerir as conexões ideais.

---

## ✨ Funcionalidades

### Para Empresas com Desafios
- 📝 Cadastro de desafios tecnológicos
- 📎 Upload de documentos e anexos

### Para Empresas com Soluções
- 🎯 Cadastro de soluções
- 🔎 Busca de desafios compatíveis
- 🤝 Proposta de parcerias

### Recursos Gerais
- 🔐 Autenticação e autorização com JWT
- 👤 Gerenciamento de perfis
- 📸 Upload de fotos de perfil
- 🔔 Sistema de notificações
- 📈 Dashboard com métricas

---

## 📸 Galeria da Aplicação

*Abaixo estão demonstradas as principais interfaces e fluxos da aplicação desenvolvida.*
### 1. Painel - Dashboard
![Home Preview](.github/images/home-page.jpg)
![Create Challenge Preview](.github/images/new-challenge-page.jpg)
![Explore Challenges Preview](.github/images/explore-challenges-page.jpg)
> Criação de desafios e visualização do dashboard.

### 2. Autenticação e Perfil
![Register Preview](.github/images/sign-up-page.jpg)
![Login Preview](.github/images/login-page.jpg)
![Profile Preview](.github/images/profile-page.jpg)
> Telas de registro, login e gerenciamento de perfil.

### 3. Detalhes Desafios e gerenciamento de soluções
![Explore Solutions Preview](.github/images/challenge-view-page.jpg)
![Challenge Details Preview](.github/images/new-solution-page.jpg)
![Challenge Details Preview 2](.github/images/new-solution-page-2.jpg)
![Edit Solution Preview](.github/images/edit-solution-page.jpg)

> Exploração de desafios, detalhes e gerenciamento de soluções propostas.
---

## 🏗️ Arquitetura do Sistema

O projeto foi construído utilizando uma arquitetura de **Microserviços/Camadas** robusta para garantir escalabilidade e manutenção.

```mermaid
graph LR
    A[Client Web / React] -- HTTP/JSON --> B[API Gateway / Nginx]
    B --> C[Backend Spring Boot]
    C -- JPA/Hibernate --> D[(Database MySQL)]
    C -- Auth --> E[JWT Security]
```

---

## 🛠️ Tecnologias Utilizadas

### Backend
- **Java 21** - Linguagem de programação
- **Spring Boot 3.5.5** - Framework principal
    - Spring Web (REST APIs)
    - Spring Data JPA (Persistência)
    - Spring Security (Autenticação/Autorização)
    - Spring Validation (Validações)
- **JWT (JSON Web Tokens)** - Autenticação stateless
- **H2 Database** - Banco de dados em memória (desenvolvimento)
- **MySQL** - Banco de dados em produção
- **Lombok** - Redução de código boilerplate
- **SpringDoc OpenAPI** - Documentação automática da API
- **Maven** - Gerenciamento de dependências

### Frontend
- **TypeScript 5.8.3** - Linguagem tipada
- **React 19.1.1** - Biblioteca UI
- **Vite 7.1.2** - Build tool e dev server
- **React Router DOM** - Roteamento
- **Axios** - Cliente HTTP
- **React Hook Form** - Gerenciamento de formulários
- **React Toastify** - Notificações
- **Lucide React** - Ícones
- **date-fns** - Manipulação de datas
- **ESLint** - Linter de código

### DevOps
- **Docker & Docker Compose** - Containerização
- **Git** - Controle de versão

---

## 👥 Autores

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/Alelix-themage">
        <sub><b>Alessandro Junior</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/Davuei">
        <sub><b>Davi Teixeira Guerra Pereira</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/GDuzzi">
        <sub><b>Gustavo Teixeira Duzzi</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/Lu4head">
        <sub><b>Luan Emanuel R. Argentato</b></sub>
      </a>
    </td>
  </tr>
</table>

---

## 🏢 Sobre o Supera Parque

Projeto desenvolvido em parceria com o **[Supera Parque de Inovação e Tecnologia de Ribeirão Preto](https://superaparque.com.br/)**, um dos principais parques tecnológicos do Brasil, que promove a inovação e o empreendedorismo na região.

---

## 📄 Licença

Este projeto está sob desenvolvimento acadêmico. Todos os direitos reservados aos autores e ao Supera Parque.

---

<div align="center">

**Feito com ❤️ para o Supera Parque**

[⬆ Voltar ao topo](#-labmatch--supera-parque)

</div>




