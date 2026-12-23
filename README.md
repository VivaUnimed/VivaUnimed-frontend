# Agenda VivaUnimed — Frontend

Protótipo web de gerenciamento de listas de espera e aproveitamento de vagas remanescentes em consultas médicas, desenvolvido em equipe durante a fase de Imersão em Computação Avançada da Residência em TIC 55 (BRISA/FURG), para a Unimed Litoral Sul.

## Estrutura

- [`admin/`](admin/): painel administrativo, com módulos de dashboard, pacientes, profissionais, especialidades, vagas, agenda, fila inteligente e configurações.
- [`client/`](client/): interface web destinada aos usuários.

## Tecnologias

React, JavaScript, Vite, Context API e integração com APIs REST.

## Desenvolvimento local

Consulte os READMEs de cada aplicação: [admin](admin/README.md) e [client](client/README.md). Instale as dependências de cada pasta com `npm install` e inicie a aplicação correspondente com `npm run dev`. Para executar os serviços integrados, consulte a documentação do [monorepo VivaUnimed](https://github.com/VivaUnimed/viva-unimed).

O projeto é apresentado como protótipo colaborativo; dados reais de pacientes ou credenciais não devem ser incluídos no repositório.
