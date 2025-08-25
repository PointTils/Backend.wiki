# GitFlow - Backend

Como modelo de fluxo de trabalho no Git iremos nos basear no Git Flow, para termos um maior controle sobre as alterações sendo realizadas no projeto, por meio de Merge Requests, e para conseguirmos lidar bem com muitas pessoas realizando alterações em um repositório ao mesmo tempo.

## Branches

Neste modelo, cada repositório possui duas branches principais:

**dev** - branch utilizada durante o desenvolvimento, onde todas as novas funcionalidades e correções que ainda não foram publicadas no ambiente de produção serão mescladas.

**main** - branch cujo código é utilizado no ambiente de produção, onde novas versões/releases serão mescladas quando estiverem prontas para serem publicadas.

Além disso, para realizar alterações no projeto, podem ser criados outros 2 tipos de branch:

**feature branch** - branch criada a partir da dev para desenvolvimento de uma nova funcionalidade backend.

**fix branch** - branch criada a partir da dev para desenvolvimento de correções de bugs.

Por padrão, o nome destas duas branches deve iniciar com o tipo de branch (feat/ ou fix/), seguido pelo identificador da User Story, e por fim o identificador da tarefa presente no board.

Exemplo: `fix/US02-5`

## Commits

Para fins de padronização e melhor organização, utilizaremos Conventional Commits para mensagens de commits.

### Como utilizar

A convenção segue o seguinte formato:

`!type(?scope): !subject`

Dessa maneira, ! indica os atributos obrigatórios e ? indica os atributos não obrigatórios.

- tipo de commit (type)
- o escopo/contexto do commit (scope)  
- assunto/mensagem do commit (subject)

**Subject: Imperativo ao invés de pretérito**

Ao escrever subjects utilizando o imperativo nós estamos dizendo à nossa equipe o que fará o commit se aplicado.

Exemplo:

`refactor: change entity mapping strategy`

Ou seja, "If applied, this commit will change entity mapping strategy"

### Type: Quais são os tipos de commit

O type é responsável por nos dizer qual o tipo de alteração ou iteração está sendo feita, das regras da convenção, temos os seguintes tipos:

**feat**: indica o desenvolvimento de uma nova feature ao projeto. Exemplo: Acréscimo de um novo endpoint, serviço, funcionalidade de backend, etc.

**fix**: utilizado quando há correção de erros que estão gerando bugs no sistema. Exemplo: Corrigir tratamento de exceções, resolver problemas de validação, etc.

**refactor**: usado quando houver uma refatoração de código que não tenha qualquer tipo de impacto na lógica/regras de negócio do sistema. Exemplo: Mudanças de código após um code review, melhorias de estruturação.

**style**: empregado quando há mudanças de formatação e estilo do código que não alteram o sistema de nenhuma forma. Exemplo: Mudar o style-guide, arrumar indentações, remover espaços em brancos, remover comentários, etc.

**chore**: indica mudanças no projeto que não afetem o sistema ou arquivos de testes. São mudanças de desenvolvimento. Exemplo: Mudar regras do checkstyle, adicionar plugins do Maven, atualizar dependências de desenvolvimento.

**docs**: usado quando há mudanças na documentação do projeto. Exemplo: adicionar informações na documentação da API, atualizar README, documentar endpoints.

**build**: utilizada para indicar mudanças que afetem o processo de build do projeto ou dependências externas. Exemplo: Alterar configurações do Maven, adicionar/remover dependências do pom.xml, configurar plugins de build.

**perf**: indica uma alteração que melhorou a performance do sistema. Exemplo: otimizar queries ao banco, melhorar cache de dados, otimizar algoritmos.

**ci**: utilizada para mudanças nos arquivos de configuração de CI. Exemplo: GitHub Actions, Jenkins, configurações de deploy.

**revert**: indica a reverão de um commit anterior.

**test**: indica qualquer tipo de criação ou alteração de códigos de teste. Exemplo: Criação de testes unitários, testes de integração, testes de controller.

### Observações

- Só pode ser utilizado um type por commit;
- A diferença entre build e chore pode ser um tanto quanto sutil e pode gerar confusão, por isso devemos ficar atentos quanto ao tipo correto. No caso do Java/Spring Boot, podemos pensar que quando há uma adição/alteração de dependências de desenvolvimento (como plugins do Maven, ferramentas de análise estática), utilizamos o chore. Já para alterações/adições de dependências runtime que impactam o sistema em produção, utilizamos o build.

### Scope: contextualizando o commit

Em projetos backend com múltiplos módulos e serviços, não fica bastante claro até onde a mudança que irá chegar pode alterar. Para isso, podemos utilizar o escopo(scope) do commit.

Exemplos:

```
feat(PointController): add createPoint endpoint
fix(UserService): handle null pointer exception
refactor(PointMapper): improve entity to DTO conversion
test(PointRepository): add integration tests
docs(API): update endpoint documentation
```

Desse modo é entendível que a mudança feita é no domínio específico mencionado.

## Exemplos Práticos para Backend

### Desenvolvendo uma nova feature

1. Criar branch a partir de dev:
```bash
git checkout dev
git pull origin dev
git checkout -b feat/US01-2/add-user-authentication
```

2. Desenvolver a feature com commits semânticos:
```bash
git commit -m "feat(AuthService): add JWT token generation"
git commit -m "feat(UserController): add login endpoint"
git commit -m "test(AuthService): add unit tests for token validation"
```

3. Fazer push e abrir Merge Request para dev

### Corrigindo um bug

1. Criar branch a partir de dev:
```bash
git checkout dev  
git pull origin dev
git checkout -b fix/US03-1/fix-null-pointer-exception
```

2. Desenvolver a correção:
```bash
git commit -m "fix(PointService): handle null values in point calculation"
git commit -m "test(PointService): add test for null input handling"
```

3. Fazer push e abrir Merge Request para dev

### Processo de Release

1. Quando dev estiver estável para produção, criar release branch:
```bash
git checkout dev
git pull origin dev
git checkout -b release/v1.2.0
```

2. Realizar testes finais e ajustes necessários
3. Merge para main:
```bash
git checkout main
git merge release/v1.2.0
git tag -a v1.2.0 -m "Release version 1.2.0"
git push origin main --tags
```

4. Merge da release de volta para dev:
```bash
git checkout dev
git merge release/v1.2.0
git branch -d release/v1.2.0
```

## Considerações Específicas para Backend

### Estrutura de Packages

Ao criar commits, considere o escopo baseado na estrutura de packages do projeto:

- `controllers/` - endpoints REST
- `services/` - lógica de negócio  
- `repositories/` - acesso a dados
- `entities/` - entidades de domínio
- `dtos/` - objetos de transferência
- `mappers/` - conversão entre entidades e DTOs
- `configs/` - configurações da aplicação

### Testes

Para commits relacionados a testes, utilize os seguintes patterns:

- `test(ServiceName): description` - testes unitários
- `test(ControllerName): description` - testes de controller  
- `test(RepositoryName): description` - testes de integração
- `test(Integration): description` - testes end-to-end

### Dependências Maven

Alterações no pom.xml devem seguir:

- `build: add new dependency` - para dependências runtime
- `chore: update development plugin` - para plugins de desenvolvimento
- `chore: upgrade Spring Boot version` - para atualizações de versão

## Referências

- [GitFlow](https://nvie.com/posts/a-successful-git-branching-model/)
- [Conventional Commits](https://www.conventionalcommits.org/)
