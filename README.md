# SIGATI · Sistema Integrado de Gestão de Ativos de TI

> Trabalho de Conclusão de Curso · Bacharelado em Sistemas de Informação (Unimontes) · **em desenvolvimento**
>
> Este repositório é a vitrine pública do projeto. O código-fonte fica em um repositório privado e posso apresentá-lo em uma avaliação técnica.

![Laravel](https://img.shields.io/badge/Laravel_13-FF2D20?style=flat&logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Inertia.js](https://img.shields.io/badge/Inertia.js-9553E9?style=flat&logo=inertia&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

## O problema

O projeto nasceu da minha rotina no suporte técnico e no desenvolvimento de sistemas de uma universidade pública. O controle dos equipamentos de TI ficava em planilhas soltas, a conferência patrimonial anual exigia percorrer setor por setor e as máquinas que o GLPI encontrava na rede não tinham vínculo claro com o registro patrimonial.

O SIGATI reúne em uma base única o trabalho do Setor de Patrimônio, da equipe de TI e dos departamentos, aproveitando os números de tombamento e os códigos de barras que já existem nas plaquetas dos bens.

## Funcionalidades

- **Cadastro unificado de bens:** computadores, periféricos, ativos de rede e sistemas, vinculados ao tombamento oficial (único e normalizado) e com fotos do estado físico.
- **Esteira de ciclo de vida:** cada bem passa por *pendente de validação → homologado → em manutenção → aguardando baixa → baixado*, com histórico de movimentações.
- **Baixa em duas etapas:** a equipe de TI emite o parecer técnico e o Setor de Patrimônio efetiva a baixa contábil.
- **Termos de responsabilidade:** geração do termo em PDF e registro de assinatura com hash SHA-256 nas entregas e transferências.
- **Importação e exportação de planilhas:** upload de `.xlsx` com pré-visualização antes de gravar, em uma única transação (um erro bloqueia o lote e aponta a linha); exportação em `.xlsx` e PDF.
- **Conferência setorial:** campanhas de inventário com leitura contínua do código de barras das plaquetas.
- **Painel integrado ao GLPI:** indicadores do patrimônio cruzados com os dados da API REST do GLPI, com cache e modo simulado para desenvolvimento.
- **PWA:** manifesto e service worker para uso no celular durante a conferência.

## Controle de acesso em três camadas

1. **Super administrador** com visão global (`Gate::before`).
2. **Permissões atômicas por funcionalidade** (`spatie/laravel-permission`): o cargo é só um pacote inicial, e cada permissão pode ser concedida ou revogada por usuário.
3. **Isolamento por setor:** Policies filtram todos os dados pelo setor de lotação do usuário.

Autenticação com Laravel Fortify (dois fatores e passkeys) e Laravel Sanctum.

## Arquitetura e stack

| Camada | Tecnologias |
| :--- | :--- |
| Back-end | PHP 8.3+, Laravel 13, Laravel Fortify, Laravel Sanctum, Spatie Permission, DomPDF |
| Front-end | React 19, TypeScript, Inertia.js 3, Tailwind CSS 4, Radix UI, SheetJS |
| Dados | PostgreSQL na versão do TCC e MySQL no padrão institucional (SQLite nos testes), Redis para cache da integração com o GLPI |
| Infraestrutura | Docker |
| Qualidade | Pest (mais de 150 testes automatizados), Larastan, Laravel Pint, GitHub Actions |

Monólito organizado em camadas: Controllers enxutos, Form Requests para validação, Services para regras de negócio (ciclo de vida, PDFs, planilhas, GLPI) e Policies para autorização.

## Documentação do projeto

O repositório privado traz a especificação de requisitos funcionais e não funcionais, as regras de negócio, o plano de desenvolvimento por etapas e o roteiro de demonstração para a banca.

## Próximos passos (TCC 2)

Módulos de manutenção e empréstimos, gestão documental e evolução do portal operacional.

## Telas

_Em breve._

---

**Luiz Fernando** · [LinkedIn](https://www.linkedin.com/in/luiz-fernando-ssj16/) · [Portfólio](https://portfolio-luizssj21.vercel.app/)
