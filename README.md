# Sistema TechOS - Gestão de Ordens de Serviço (v4.0 Final)
[![TechOS CI Pipeline](https://github.com/techos/actions/workflows/ci.yml/badge.svg)](#)
**Aluno:** Kauã Marinho de Oliveira | **Turma:** SENAI Belo Jardim | **Docente:** Ryan Oliveira

## Acesso e Deploy
**URL de Produção:** `https://techos-app-demo.onrender.com` (Exemplo Nuvem)

## Instruções de Instalação Local (XAMPP/Node)
1. Inicie o Apache e MySQL no XAMPP.
2. Crie o banco `techos_db` e importe `docs/schema.sql` e `docs/seed.sql`.
3. Renomeie `.env.example` para `.env` e ajuste credenciais.
4. Execute `npm install` na raiz do projeto.
5. Inicie o servidor: `npm start`.
6. Acesse a aplicação em `http://localhost:3000`.

## Documentação API (Swagger)
A documentação completa dos endpoints está em `docs/openapi.yaml`.
