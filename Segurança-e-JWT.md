# Explicação do Sistema de Segurança e JWT

## 📋 Visão Geral

O sistema de segurança implementado utiliza **Spring Security** com autenticação baseada em **JWT (JSON Web Token)**. A arquitetura segue o padrão de filtros do Spring Security com configurações personalizadas.

## 🔧 Componentes Principais

### 1. SecurityConfiguration.java
**Função**: Configuração principal da segurança da aplicação

```java
@Configuration
@EnableWebSecurity
public class SecurityConfiguration {
    private final JwtAuthenticationFilter jwtAuthenticationFilter;

    // Configurações principais:
    // - Desabilita CSRF (não necessário para APIs stateless)
    // - Configura CORS
    // - Define políticas de sessão STATELESS
    // - Configura autorizações de endpoints
}
```

### 2. JwtAuthenticationFilter.java
**Função**: Filtro que processa tokens JWT em cada requisição

```java
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    private final HandlerExceptionResolver handlerExceptionResolver;
    private final JwtService jwtService;

    // Processa o header Authorization: Bearer <token>
    // Valida token e configura autenticação no SecurityContext
}
```

### 3. JwtService.java
**Função**: Serviço para geração e validação de tokens JWT

```java
@Service
public class JwtService {
    @Value("${security.jwt.secret-key}")
    private String secretKey;

    @Value("${security.jwt.expiration-time}")
    private long jwtExpiration;

    // Métodos para:
    // - Gerar tokens
    // - Extrair claims
    // - Verificar expiração
    // - Validar assinatura
}
```

## 🔐 Variáveis de Ambiente

### Arquivo `.env`
```bash
# Chave secreta para assinatura JWT (deve ter pelo menos 256 bits)
JWT_SECRET=mySecretKey123456789012345678901234567890

# Configurações do Spring (opcional - JWT_EXPIRATION_TIME)
```

### Arquivo `application.properties`
```properties
# Mapeamento das variáveis de ambiente
security.jwt.secret-key=${JWT_SECRET}
security.jwt.expiration-time=${JWT_EXPIRATION_TIME}
```

## 📊 Diagrama de Fluxo

### Fluxo de Autenticação JWT

```mermaid
flowchart TD
    A[Cliente faz requisição] --> B{Header Authorization?}
    B -->|Não| C[Processa requisição normalmente]
    B -->|Sim| D[Extrai token JWT]
    D --> E{JwtService.validaToken}
    E -->|Válido| F[Cria Authentication Token]
    E -->|Inválido/Expirado| G[Retorna 401 Unauthorized]
    F --> H[Configura SecurityContext]
    H --> I[Processa requisição autenticada]
```

### Fluxo de Configuração de Segurança

```mermaid
flowchart TD
    A[SecurityConfiguration] --> B[Configura CORS]
    A --> C[Configura CSRF]
    A --> D[Adiciona JwtFilter]
    A --> E[Define políticas de autorização]
    
    D --> F[JwtAuthenticationFilter]
    F --> G[JwtService]
    G --> H[Validação Token]
    
    E --> I[Endpoints públicos]
    E --> J[Endpoints protegidos]
    I --> K["/api/jwt-test/publico"]
    I --> L["/api/points/**"]
    I --> M["/"]
    J --> N["Todos os outros endpoints"]
```

## 🛡️ Configurações de Segurança

### Políticas Implementadas:
1. **CORS Configurado**: Permite apenas `http://localhost:3333`
2. **CSRF Desabilitado**: Não necessário para APIs REST stateless
3. **Sessão STATELESS**: Não mantém estado no servidor
4. **Autorização por Endpoint**: 
   - `/api/jwt-test/publico` → Público
   - `/api/points/**` → Público  
   - `/` → Público
   - Todos os outros → Requer autenticação

## 🔑 Processo de Geração e Validação JWT

### Geração do Token:
```java
public String generateToken() {
    return Jwts.builder()
        .setSubject(UUID.randomUUID().toString()) // Subject único
        .setIssuedAt(new Date()) // Data de emissão
        .setExpiration(new Date(System.currentTimeMillis() + expiration)) // Expiração
        .signWith(getSignInKey(), SignatureAlgorithm.HS256) // Assinatura HMAC-SHA256
        .compact();
}
```

### Validação do Token:
1. Extrai token do header `Authorization: Bearer <token>`
2. Verifica se começa com "Bearer "
3. Extrai claims usando chave secreta
4. Verifica expiração (`isTokenExpired`)
5. Configura autenticação no SecurityContext

## ⚠️ Considerações de Segurança

### Pontos Fortes:
- ✅ Tokens assinados com HMAC-SHA256
- ✅ Validação de expiração
- ✅ Configuração CORS restritiva
- ✅ Sessões stateless

### Pontos de Melhoria:
- ⚠️ Chave JWT hardcoded no `.env` (Será utilizado secrets management)
- ⚠️ Falta refresh tokens
- ⚠️ Validação limitada (apenas expiração)
- ⚠️ Sem revogação de tokens

## 🚀 Como Usar

### Endpoint Público:
```bash
GET /api/jwt-test/publico
# Não requer autenticação
```

### Endpoint Protegido:
```bash
GET /api/jwt-test/protegido
# Requer header: Authorization: Bearer <token>
```

### Gerar Token (implementação futura):
```java
// Seria necessário um endpoint de login que retorne o token
@PostMapping("/login")
public ResponseEntity<AuthResponse> login(@RequestBody LoginRequest request) {
    // Autenticar usuário
    // Gerar token JWT
    return ResponseEntity.ok(new AuthResponse(token));
}
```

## 📈 Estrutura do Token JWT

Um token JWT típico tem 3 partes:
```
header.payload.signature
```

**Header**: 
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**Payload** (exemplo):
```json
{
  "sub": "550e8400-e29b-41d4-a716-446655440000",
  "iat": 1735474200,
  "exp": 1735477800
}
```

**Signature**: HMAC-SHA256(header + "." + payload, secret)

Esta implementação fornece uma base sólida para autenticação JWT, podendo ser expandida com funcionalidades adicionais como refresh tokens, diferentes níveis de autorização, e integração com provedores de identidade.
