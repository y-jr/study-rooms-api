# ADR 0001: Projeto único para a API

- Status: Aceite
- Data: 2026-12-19

## Contexto

A StudyRooms API é uma aplicação pequena e está em fase inicial de desenvolvimento. Neste momento, existe apenas um projeto executável em `src/StudyRooms.Api` e a aplicação ainda não possui requisitos que justifiquem separar a solução em vários assemblies.

O projeto usa ASP.NET Core, PostgreSQL, Entity Framework Core e uma estrutura organizada em pastas como `Controllers`, `Contracts`, `Domain`, `Services` e `Data`.

## Decisão

Adotamos um único projeto ASP.NET Core em vez de dividir a aplicação entre projetos separados, como API, Domain, Application e Infrastructure.

As responsabilidades continuam separadas logicamente por pastas e namespaces dentro do mesmo projeto:

- `Controllers` expõe os endpoints HTTP.
- `Contracts` define os modelos de entrada e saída da API.
- `Domain` contém as entidades e as regras do domínio.
- `Services` implementa os casos de uso e a lógica da aplicação.
- `Data` contém o acesso à base de dados e a configuração da persistência.

## Justificação

- Mantém o código simples e fácil de navegar no estágio atual do projeto.
- Reduz a quantidade de configurações de projetos, referências e passos de compilação.
- Facilita o desenvolvimento rápido de endpoints, testes e da integração com PostgreSQL.
- Permite aplicar separação por responsabilidade sem criar limites físicos que ainda não são necessários.
- Uma futura divisão em múltiplos projetos pode ser feita quando existirem dependências claras ou necessidades reais de modularização.

## Consequências

### Positivas

- Menor custo de manutenção.
- Execução e depuração mais simples.
- Estrutura de solução clara para uma aplicação REST inicial.
- Limites internos podem ser reforçados durante a evolução da aplicação.

### Negativas

- Regras de domínio e infraestrutura continuam no mesmo assembly.
- Não existe isolamento físico entre componentes.
- O projeto pode tornar-se difícil de gerir se crescer sem uma organização disciplinada.

## Revisão futura

Esta decisão deve ser revista se a aplicação crescer significativamente, se surgir a necessidade de reutilizar componentes em outros processos ou serviços, ou se as dependências entre módulos começarem a exigir limites físicos.
