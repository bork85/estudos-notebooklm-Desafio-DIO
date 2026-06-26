# estudos-notebooklm-Desafio-DIO

## Instruções iniciais: 

>>Contexto e Objetivos: Inicie seu README explicando qual foi o assunto de interesse escolhido para o seu caderno temático e defina claramente quais são os seus objetivos de estudo com esse material.

>>Curadoria de Fontes: Liste e disponibilize (ou insira os links) de 3 a 5 fontes abertas em texto ou PDF que você selecionou e fez o upload no NotebookLM.

>>Engenharia de Prompts e "Cicatrizes": Documente as perguntas estratégicas que você elaborou e as variações de prompts que testou. Dica de ouro: registre as respostas obtidas, suas referências e também as dificuldades que encontrou para extrair a melhor resposta da IA (troubleshooting). O mercado valoriza profissionais que mostram o raciocínio por trás dos resultados!

>>Miniguia de Estudo (Entrega Final): Apresente o resultado final consolidado, que deve conter:

  >>>Resumos estruturados do assunto;
 
  >>>Um glossário com os principais conceitos aprendidos;

  >>>Um conjunto de prompts reutilizáveis que possam apoiar futuras revisões sobre o tema.

## Contexto e Objetivos

Este é um repositório para documentação do desafio DIO Corpay e tem como principais objetivos o estudo com o NotebookLM sobre NestJS. E para isto, será necessário entendermos a logica, a sua metodologia de uso, listar as boas praticas e ter exemplos de aplicação claros do NestJS em programação web.

## Fontes de consulta

Neste contexto foram utilizadas as seguintes fontes em video:

<https://www.youtube.com/watch?v=TRa55WbWnvQ>

<https://www.youtube.com/watch?v=ju983eSUw-8&list=PLR8JXremim5AdjhggWtqzgSXPYZ_V9x2b>

<https://www.youtube.com/watch?v=dFFpjjD9cj4>

E as seguintes em texto:

<https://docs.nestjs.com>

<https://javascript.plainenglish.io/why-nest-js-is-my-go-to-framework-466b0a402aa5><https://nodejs.org/en/>

<https://nestjs.com/>

<https://api-references-nestjs.netlify.app/api>

## Engenharia de Prompts

### Perguntas criadas:

Minnha primeira pergunta feita foi esta aqui: 

"Me mostre de forma simples e estruturada como iniciar um projeto back end em nestJS"

E o retorno que recebi foi este: 

"Para iniciar um projeto de back-end em NestJS de forma simples e estruturada, você deve seguir este guia baseado nas fontes:

1. Pré-requisitos e Instalação

Antes de tudo, é necessário ter o Node.js instalado em sua máquina (recomenda-se as versões LTS mais recentes).

Com o Node pronto, instale a Interface de Linha de Comando (CLI) do NestJS globalmente para facilitar a criação e gestão de projetos:

Comando: `npm i -g @nestjs/cli`.

3. Criando o Projeto
   
Para criar um novo projeto, utilize o comando nest new. A CLI criará uma pasta com toda a estrutura base necessária, incluindo arquivos de configuração como TypeScript, ESLint e Jest.

Comando: nest new nome-do-projeto.

Durante o processo, você deverá escolher seu gerenciador de pacotes preferido (npm, yarn ou pnpm).

4. Executando a Aplicação
   
Após a criação, entre na pasta do projeto e inicie o servidor em modo de desenvolvimento. Esse modo possui um "watch dog" (observador) que reinicia a aplicação automaticamente a cada alteração no código.

Comando: `npm run start:dev`.

A aplicação estará disponível, por padrão, em `http://localhost:3000`.

5. Estrutura Básica de Pastas (Pasta src)
   
O NestJS organiza o projeto de forma modular e inspirada no Angular. Os arquivos principais gerados são:

main.ts: O ponto de entrada da aplicação. Ele utiliza a NestFactory para instanciar o servidor.

app.module.ts: O módulo raiz que organiza e agrupa os controllers e providers (serviços) da aplicação.

app.controller.ts: Responsável por lidar com as rotas e as requisições HTTP.

app.service.ts: Onde deve ficar a lógica de negócio principal (regra de negócio).

6. Gerando Recursos Automaticamente

Uma das grandes vantagens do NestJS é o gerador de código (scaffolding). Para criar um CRUD completo (Create, Read, Update, Delete) de uma só vez, use:

Comando: `nest g resource nome-do-recurso`.

Isso criará automaticamente a pasta, o módulo, o controller, o service e os DTOs (Data Transfer Objects) para validação.

7. Configurações Iniciais Recomendadas

Para garantir que sua API valide os dados recebidos automaticamente, é comum configurar um "Global Pipe" no arquivo main.ts logo após a criação do projeto:

Instale as bibliotecas de validação: npm install class-validator class-transformer.

No main.ts, adicione: `app.useGlobalPipes(new ValidationPipe());`

Essa estrutura inicial permite que você tenha uma API funcional em poucos minutos, permitindo focar na implementação das regras de negócio e na conexão com bancos de dados (como Prisma ou TypeORM) conforme necessário."

Gostei do resultado, ficou didatico como pedi e de simples entendimento.

Agora selecionei uma das perguntas sugeridas pelo proprio NotebookLM:

"Como criar um CRUD completo usando o Nest CLI?"

E a resposta: 

"Para criar um CRUD completo utilizando o Nest CLI, você deve utilizar o recurso de geração de código (scaffolding) que automatiza a criação de toda a estrutura necessária para um novo recurso da sua API.

O processo deve ser seguido conforme os passos abaixo:

1. Executar o comando de geração

No terminal, dentro da pasta do seu projeto, utilize o seguinte comando: nest g resource nome-do-recurso (onde "g" é o atalho para generate).

3. Configurar as opções da CLI
   
Após o comando, a CLI fará perguntas para definir o formato do CRUD:

Camada de transporte: Selecione a opção REST API, que é o formato padrão para APIs web.

Pontos de entrada (Entry points): A CLI perguntará se você deseja gerar os pontos de entrada do CRUD (Create, Read, Update, Delete); responda que sim (Y).

4. Estrutura gerada automaticamente
   
O Nest CLI criará uma pasta dedicada ao recurso contendo cinco arquivos fundamentais que já vêm conectados entre si:

Controller: Contém os métodos decorados com @Post(), @Get(), @Patch() e @Delete() para lidar com as rotas HTTP.

Service: O arquivo onde deve residir a lógica de negócio principal e a comunicação com o repositório de dados.

Module: Organiza as dependências do recurso e o exporta para que o restante da aplicação tenha acesso a ele.

DTOs (Data Transfer Objects): Inclui o Create...dto e o Update...dto (este último usando PartialType para tornar os campos opcionais), servindo para a validação dos dados enviados pelo usuário.

Entity: Uma classe que representa o modelo de dados ou a entidade do banco de dados para aquele recurso.

Benefícios dessa abordagem:

Utilizar o gerador do Nest CLI é altamente recomendado para aumentar a produtividade, pois ele elimina a dúvida sobre a estrutura de pastas ideal e já entrega um código configurado com injeção de dependência pronta para uso.

 Além disso, os arquivos gerados já incluem esqueletos para testes unitários, garantindo que sua aplicação comece seguindo as melhores práticas de desenvolvimento.
"

Neste caso já não gostei do resultado, poderia trazer um exemplo mais claro de como fazer... me obriga a fazer nova pergunta mais especifica...

Refiz a pergunta, agora mais especifica:

>"Como criar um CRUD completo usando o Nest CLI? me mostre um exemplo completo de aplicação..."

E trouxe agora ua resposta bem melhor...

"Para criar um CRUD (Create, Read, Update, Delete) completo utilizando o Nest CLI, você deve utilizar o comando de geração de recursos, que automatiza a criação de toda a estrutura de pastas e arquivos necessária

Aqui está o passo a passo e um exemplo estruturado com base nas fontes:

1. Gerando o Recurso com a CLI
   
No terminal, dentro da pasta do seu projeto, execute o comando: `nest g resource developers`

Ao executar esse comando, a CLI fará duas perguntas importantes:

Qual camada de transporte você usa? Selecione REST API

Deseja gerar pontos de entrada CRUD? Selecione Sim (Y)

Isso criará automaticamente uma pasta src/developers com arquivos para o Controller, Service, Module, DTOs e a Entity

3. Exemplo de Implementação Completa
   
A. O DTO (Data Transfer Object) para Validação

Os DTOs definem a forma dos dados que entram na aplicação

No arquivo create-developer.dto.ts, você pode adicionar regras de validação usando a biblioteca class-validator:

```node
import { IsString, IsEmail, IsDateString, IsNotEmpty } from 'class-validator';

export class CreateDeveloperDto {
  @IsString()
  @IsNotEmpty()
  name: string; // [5, 7]

  @IsEmail()
  email: string; // [8]

  @IsDateString()
  dateOfBirth: string; // [8]
}
B. A Entidade (Entity)
A entidade representa o modelo de dados no banco de dados
. No arquivo developer.entity.ts:
export class Developer {
  id: string; // [9, 10]
  name: string;
  email: string;
  dateOfBirth: string;
}
```

C. O Controller (Camada HTTP)

O controller lida com as requisições recebidas.

O Nest CLI já gera os métodos com os decoradores corretos:

```node
@Controller('developers') // [12]
export class DevelopersController {
  constructor(private readonly developersService: DevelopersService) {} // [13]

  @Post()
  create(@Body() createDeveloperDto: CreateDeveloperDto) {
    return this.developersService.create(createDeveloperDto); // [12, 14]
  }

  @Get()
  findAll() {
    return this.developersService.findAll(); // [12]
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.developersService.findOne(id); // [5, 15]
  }
}
```

D. O Service (Regra de Negócio)

O service é onde a lógica principal acontece, como a interação com o banco de dados

```node
@Injectable() // [17, 18]
export class DevelopersService {
  private developers: Developer[] = []; // Exemplo simples em memória [19]

  create(dto: CreateDeveloperDto) {
    const newDev = { id: Math.random().toString(), ...dto }; // [14, 20]
    this.developers.push(newDev);
    return newDev;
  }

  findAll() {
    return this.developers; // [15]
  }

  findOne(id: string) {
    return this.developers.find(dev => dev.id === id); // [15]
  }
}
```

3. Configuração Global de Validação
   
Para que as validações nos DTOs funcionem, você deve configurar o ValidationPipe no arquivo *main.ts*:

```node
async function bootstrap() {
  const app = await NestFactory.create(AppModule); // [22, 23]
  app.useGlobalPipes(new ValidationPipe({ 
    whitelist: true, 
    transform: true 
  })); // [21, 24]
  await app.listen(3000); // [22, 23]
}
bootstrap();
```

5. Resumo da Estrutura Criada
   
- **Controller**: Gerencia as rotas e valida os dados de entrada.

- **Service**: Executa a lógica de negócio e manipula os dados.

- **Module**: Agrupa os componentes e gerencia as dependências.

- **DTOs**: Garantem que os dados recebidos via POST/PATCH sejam válidos.

- **Entity**: Define a estrutura do objeto de negócio ou da tabela do banco."

### Resumo Estruturado: Fundamentos do NestJS
   
O NestJS é um framework progressivo para Node.js, projetado para a criação de aplicações de servidor eficientes, confiáveis e escaláveis.

- **Filosofia e Arquitetura**: O framework utiliza TypeScript como linguagem oficial (embora suporte JavaScript puro) e combina elementos de Programação Orientada a Objetos (OOP), Programação Funcional (FP) e Programação Reativa Funcional (FRP). Sua arquitetura é fortemente inspirada no Angular, fornecendo uma estrutura organizada ("opinada") que resolve o problema da falta de arquitetura comum em projetos Node.js

- **Tecnologias de Base**: Por baixo do capô, o Nest utiliza frameworks HTTP robustos como o Express (padrão) ou, opcionalmente, o Fastify para melhor performance

- Componentes Principais:

  - **Módulos**: Unidades básicas para organizar o código em pedaços independentes e reutilizáveis.
    
  - **Controllers**: Camada responsável por lidar com as requisições HTTP e definir as rotas da API.
    
  - **Providers (Services)**: Onde reside a lógica de negócio principal; eles podem ser injetados em outras classes através do sistema de Injeção de Dependência.

- Produtividade com CLI: A ferramenta de linha de comando (@nestjs/cli) permite o scaffolding (geração automática) de projetos e recursos completos (CRUD) com um único comando, garantindo que a estrutura de pastas siga as melhores práticas.

### Glossário de Conceitos Principais

- **Decorators**: Anotações (como **@Controller(**) ou **@Injectable()**) utilizadas para acoplar metadados e funcionalidades a classes, métodos ou propriedades.

- **Injeção de Dependência (DI)**: Mecanismo onde o framework fornece automaticamente as instâncias das dependências necessárias para uma classe (como um serviço para um controller), aumentando a testabilidade.
  
- **Inversão de Dependência**: Princípio que dita que as classes devem receber suas dependências externamente (geralmente via construtor) em vez de instanciá-las internamente.
  
- **DTO (Data Transfer Object)**: Classes ou interfaces que definem a forma dos dados enviados em uma requisição, frequentemente usadas junto com validadores para garantir a integridade dos dados.
  
- **Pipes**: Ferramentas usadas para transformar ou validar dados de entrada antes que eles cheguem aos handlers das rotas (ex: ValidationPipe).
  
- **Entityv: Classe que representa o modelo de dados, muitas vezes mapeada diretamente para uma tabela em um banco de dados.
  
- **Middleware**: Funções chamadas antes dos route handlers, úteis para tarefas como logs ou autenticação.

### Conjunto de Prompts Reutilizáveis

Você pode utilizar os prompts abaixo para revisar ou aprofundar seus conhecimentos em NestJS:

- **Prompt para Revisão de Arquitetura**: "Explique a diferença de responsabilidades entre um Controller, um Service e um Module no NestJS, e como a Injeção de Dependência conecta esses três elementos."

- **Prompt para Implementação Prática**: "Quais são os comandos da CLI do Nest para criar um novo projeto e gerar um recurso CRUD completo para uma entidade chamada 'User'?"

- **Prompt sobre Validação**: "Como posso utilizar DTOs e ValidationPipes no NestJS para garantir que o corpo de uma requisição POST contenha um e-mail válido e uma string não vazia?"

- **Prompt sobre Banco de Dados**: "Descreva o processo de integração do Prisma ou TypeORM em um projeto NestJS, incluindo a criação de um Service e a configuração no Module."

- **Prompt Avançado (Design Patterns)**: "Como o NestJS facilita a aplicação dos princípios SOLID, especificamente o princípio de Inversão de Dependência, através de classes abstratas e providers?"
