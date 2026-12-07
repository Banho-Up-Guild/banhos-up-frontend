# BanhoUP - Front-end

Aplicação web do **BanhoUP**, sistema de gestão para petshop, desenvolvido como Projeto Integrador.
Back-end (API REST): https://github.com/Banho-Up-Guild/banhos-up-backend

## Tecnologias

Angular 21 · TypeScript · RxJS · Lucide (ícones) · CSS

## Funcionalidades

O sistema tem áreas separadas por perfil, protegidas por *guards* de rota:

| Área | Rota | Acesso |
|---|---|---|
| Home | `/` | Todos |
| Cadastro e login | `/cadastro`, `/login` | Todos |
| Termos e condições | `/termos` | Todos |
| Agendamento | `/agendamento` | Cliente |
| Meu perfil | `/perfil` | Cliente |
| Área do funcionário | `/funcionario/:modulo` | Funcionário e administrador |

No perfil do cliente, há quatro seções: **meus dados**, **meus agendamentos**, **meus pets** e **alterar senha**.

## Arquitetura

Aplicação em componentes, com páginas carregadas sob demanda (*lazy loading*):

```
src/app
├── pages           Telas (home, login, cadastro, agendamento, perfil, funcionário, termos)
├── services        Comunicação com a API e controle da sessão
├── models          Tipos e interfaces
├── guards          Proteção de rotas por perfil
├── interceptors    Envio automático do token em cada requisição
├── header          Cabeçalho
└── footer          Rodapé
```

## Autenticação e integração com o back-end

- O front consome a API REST em JSON. O endereço fica em `src/environments/environment.ts` (`apiUrl`)
- No login, a API devolve um **token JWT** e os dados do usuário, incluindo o perfil (`CUSTOMER`, `EMPLOYEE` ou `ADMIN`)
- A sessão fica em um serviço com *signals* e é guardada no `sessionStorage`, junto com a data de expiração do token
- Quando o token expira, a sessão é encerrada automaticamente
- Um **interceptor** envia `Authorization: Bearer <token>` nas chamadas à API, exceto nas rotas públicas (login e cadastro)
- Os **guards** impedem que um perfil abra a área de outro

## Como rodar

**Pré-requisitos:** Node.js compatível com o Angular 21, o Angular CLI e o back-end rodando em `http://localhost:8080`.

```bash
cd projeto-banhos-up
npm install
npm start
```

Acesse http://localhost:4200

## Design

As telas seguem o protótipo feito no Figma: figma.com/design/jPFgZwtEC8T2AFMNkNJq2s/Banhos-Up-?node-id=0-1

## Limitações

- A sessão é guardada no `sessionStorage`, então é encerrada ao fechar a aba
- Recuperação de senha ainda não implementada

## Equipe

- Front-end: Camila Santos e Eduardo Leite
- Back-end: Eryka Marçal, Enzo de Oliveira e Gabriel Ramon 
