```markdown
# Arquitetura e Padrões - Backend

Bianca Alves edited this page 1 hour ago · 2 revisions

## Organização do repositório

O projeto Java Spring Boot do repositório de Backend está organizado seguindo uma arquitetura limpa (Clean Architecture) com separação clara de camadas. Essa abordagem envolve a divisão da aplicação em camadas bem definidas, cada uma com responsabilidades específicas, promovendo desacoplamento, testabilidade e manutenibilidade.

Diante disso, os pacotes do projeto estão divididos da forma abaixo:
```
📁 **pointtils/**: Aplicação principal Spring Boot

```
.
├── pointtils/                        # Aplicação principal
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/pointtils/pointtils/
│   │   │   │   ├── src/                  # Código fonte principal
│   │   │   │   │   ├── application/      # Lógica de aplicação
│   │   │   │   │   │   ├── controllers/  # Controladores REST
│   │   │   │   │   │   ├── dto/          # Objetos de transferência
│   │   │   │   │   │   ├── mapper/       # Mapeadores DTO-Entity
│   │   │   │   │   │   └── services/     # Serviços de negócio
│   │   │   │   │   ├── core/             # Núcleo do domínio
│   │   │   │   │   │   └── domain/       # Entidades e enums
│   │   │   │   │   └── infrastructure/   # Infraestrutura
│   │   │   │   │       ├── configs/      # Configurações
│   │   │   │   │       └── repositories/ # Repositórios
│   │   ├── resources/                # Arquivos de configuração
│   └── test/                         # Testes unitários
├── utils/                            # Utilitários e serviços auxiliares
│   ├── sonarqube/                    # Configuração SonarQube
│   │   └── Dockerfile
│   └── postgres/                     # Configuração PostgreSQL
│       └── Dockerfile
├── docker-compose.yaml               # Orquestração unificada de containers
└── sonarqube-docker-compose.yaml     # Docker-compose antigo (legado)
```
## Arquitetura em Camadas
```
┌─────────────────────────────────────────────────┐
│                    API REST                     │
└─────────────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────┐
│                 Controllers (REST)              │
│ - PointController                               │
└─────────────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────┐
│                    Services                     │
│ - PointService                                  │
└─────────────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────┐
│                  Repositories                   │
│ - PointRepository                               │
└─────────────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────┐
│                     Domain                      │
│ - Point (Entidade)                              │
│ - PointType (Enum)                              │
└──────────────────
O backend segue uma arquitetura em camadas bem definida:
```

````javascript

## Padrões de código

Com intuito de manter legibilidade e consistência no código a seguir estão algumas padronizações definidas.

### Estrutura de Pacotes (Clean Architecture)

- **Application Layer**: Contém controllers, DTOs, mappers e services
- **Core Layer**: Contém as entidades de domínio e enums
- **Infrastructure Layer**: Contém configurações e repositórios

### Tipagem Java

- Sempre defina interfaces para serviços quando necessário
- Use tipos específicos ao invés de Object ou tipos genéricos desnecessários
- Utilize anotações do Lombok para reduzir boilerplate code (@Data, @Builder, etc.)

### Nomenclatura de Classes

Classes do projeto devem ser nomeadas em inglês e seguir o padrão PascalCase, ou seja, devem iniciar com letra maiúscula e cada palavra ou abreviatura no meio da frase também deve iniciar com letra maiúscula. Por exemplo:

- PointController.java ✔️
- Point_Controller.java ❌
- Pointcontroller.java ❌
- pointController.java ❌

### Nomenclatura de Métodos

Métodos do projeto devem ser nomeadas em inglês e seguir o padrão camelCase, ou seja, devem iniciar com letra minúscula e cada palavra ou abreviatura no meio da frase deve iniciar com letra maiúscula. Por exemplo:

- findAll() ✔️
- Find_All() ❌
- findall() ❌
- FindAll() ❌

### Nomenclatura de Variáveis

Variáveis do projeto devem ser nomeadas em inglês e seguir o padrão camelCase. Por exemplo:

- pointService ✔️
- Point_Service ❌
- pointservice ❌
- PointService ❌

### Anotações Spring Boot

- Use @RestController para classes controller
- Use @Service para classes de serviço
- Use @Repository para interfaces de repositório
- Use @Entity para classes de entidade
- Use @Transactional para operações de banco de dados

### Documentação de APIs

Todas as APIs devem ser documentadas usando Swagger/OpenAPI com as anotações apropriadas:

```java
@Operation(summary = "List all points", description = "Retrieves a list of all registered points")
@Tag(name = "Point", description = "Point management API")
````

### Padrões de Testes

Os testes seguem o padrão Arrange-Act-Assert:

- __Arrange__: Configurar os objetos de teste e mocks
- __Act__: Executar a ação sendo testada
- __Assert__: Verificar os resultados esperados

Exemplo:

```java
@Test
void findAllShouldReturnListOfPoints() throws Exception {
    // Arrange (Given)
    when(pointService.findAll()).thenReturn(responseList);

    // Act & Assert (When & Then)
    mockMvc.perform(get("/api/points")
            .contentType(MediaType.APPLICATION_JSON))
            .andExpect(status().isOk())
            .andExpect(content().contentType(MediaType.APPLICATION_JSON))
            .andExpect(jsonPath("$[0].id").value(1L));
}
```

### Dependências e Configurações

O projeto utiliza:

- __Spring Boot 3.5.4__ com Java 17
- __Spring Data JPA__ para persistência
- __PostgreSQL__ como banco de dados principal
- __H2__ para testes
- __Lombok__ para redução de boilerplate
- __SpringDoc OpenAPI__ para documentação
- __Jacoco__ para cobertura de testes (mínimo 80%)
- __SonarQube__ para análise de qualidade de código

### Configuração de Cobertura de Testes

O projeto exige cobertura mínima de:

- 80% para linhas de código
- 70% para branches
- 80% para instruções
- 80% para métodos
- 90% para classes

### Convenções de Commits

Siga o padrão Conventional Commits:

- feat: para novas funcionalidades
- fix: para correções de bugs
- docs: para documentação
- style: para formatação
- refactor: para refatoração
- test: para testes
- chore: para tarefas de manutenção

### Variáveis de Ambiente

Utilize o arquivo `.env` para configurações sensíveis:

```javascript
SPRING_DATASOURCE_URL=
SPRING_DATASOURCE_USERNAME=
SPRING_DATASOURCE_PASSWORD=
JWT_SECRET=
```

## Exemplos de Implementação

### Controller Example

```java
@RestController
@RequestMapping("/api/points")
@RequiredArgsConstructor
@Tag(name = "Point", description = "Point management API")
public class PointController {
    private final PointService pointService;

    @GetMapping
    @Operation(summary = "List all points", description = "Retrieves a list of all registered points")
    public ResponseEntity<List<PointResponseDTO>> findAll() {
        List<PointResponseDTO> points = pointService.findAll();
        return ResponseEntity.ok(points);
    }
}
```

### Service Example

```java
@Service
@RequiredArgsConstructor
public class PointService {
    private final PointRepository pointRepository;
    private final PointMapper pointMapper;

    @Transactional(readOnly = true)
    public List<PointResponseDTO> findAll() {
        return pointRepository.findAll().stream()
                .map(pointMapper::toResponseDTO)
                .collect(Collectors.toList());
    }
}
```

### Entity Example

```java
@Entity
@Table(name = "points")
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Point {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String userId;
    private String description;
    private LocalDateTime timestamp;
    private String type;
}
```

### DTO Example

```java
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class PointRequestDTO {
    private String userId;
    private String description;
    private String type;
}
```

Esta documentação deve ser mantida atualizada conforme novas funcionalidades e padrões forem adicionados ao projeto.
