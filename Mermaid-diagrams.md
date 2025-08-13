# Spring Boot Multiple Security Chains - Authentication Flow Diagram

This comprehensive guide illustrates the complete authentication flow for a Spring Boot application with two concurrent security filter chains: Basic Authentication for internal endpoints and OAuth2/JWT for API endpoints.

## Complete System Architecture and User Journey

```mermaid
flowchart TD
    subgraph "Client Layer"
        Client[Client Application]
        BasicClient[Basic Auth Client<br/>technical_user:bn123]
        JWTClient[JWT Bearer Client<br/>Valid JWT Token]
    end
    
    subgraph "Spring Security Filter Chain Processing"
        Request[Incoming HTTP Request] --> PathRouter{Path-based Router<br/>Spring Security}
        
        PathRouter -->|/internal/**| BasicChain[Basic Auth Chain<br/>Order 1]
        PathRouter -->|/api/**| OAuth2Chain[OAuth2/JWT Chain<br/>Order 2]
        PathRouter -->|Other paths| DefaultSec[Default Security]
        
        BasicChain --> BasicAuth[HTTP Basic Authentication<br/>InMemoryUserDetailsService]
        OAuth2Chain --> JWTAuth[JWT Token Validation<br/>RSA Public Key Verification]
        
        BasicAuth --> BasicUser[Username: technical_user<br/>Password: bn123<br/>Roles: &#91;admin, internal&#93;]
        JWTAuth --> JWTClaims[JWT Claims Processing<br/>realm_access.roles extraction]
        
        BasicUser --> BasicSuccess[Authentication Success<br/>Authorities: &#91;ROLE_admin, ROLE_internal&#93;]
        JWTClaims --> JWTSuccess[Authentication Success<br/>Authorities: From JWT claims]
    end
    
    subgraph "Endpoint Layer"
        BasicSuccess --> InternalEndpoints[Internal Endpoints<br/>/internal/**]
        JWTSuccess --> APIEndpoints[API Endpoints<br/>/api/**]
        
        InternalEndpoints --> IUser[GET /internal/user<br/>Returns UserDto]
        InternalEndpoints --> IToken[GET /internal/user/token<br/>Returns &quot;TOKEN123&quot;]
        
        APIEndpoints --> AUser[GET /api/user<br/>Returns JWT Subject]
        APIEndpoints --> AToken[GET /api/user/token<br/>&#64;PreAuthorize Check]
        
        AToken --> PreAuthCheck[&#64;PreAuthorize<br/>isFullyAuthenticated]
        PreAuthCheck -->|Pass| TokenResponse[Returns &quot;USER_TOKEN123&quot;]
        PreAuthCheck -->|Fail| AuthError[403 Forbidden]
    end
    
    subgraph "Response Layer"
        IUser --> UserDtoResponse[UserDto JSON Response<br/>&#123;username, type, roles&#125;]
        IToken --> PlainToken1[Plain Text: &quot;TOKEN123&quot;]
        AUser --> UserSubject[Plain Text: &quot;User: &lt;jwt_subject&gt;&quot;]
        TokenResponse --> PlainToken2[Plain Text: &quot;USER_TOKEN123&quot;]
    end
    
    Client --> Request
    BasicClient -.-> BasicChain
    JWTClient -.-> OAuth2Chain
    
    %% Styling
    classDef clientClass fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef securityClass fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef endpointClass fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    classDef responseClass fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef errorClass fill:#ffebee,stroke:#b71c1c,stroke-width:2px
    
    class Client,BasicClient,JWTClient clientClass
    class PathRouter,BasicChain,OAuth2Chain,BasicAuth,JWTAuth securityClass
    class InternalEndpoints,APIEndpoints,IUser,IToken,AUser,AToken endpointClass
    class UserDtoResponse,PlainToken1,UserSubject,TokenResponse,PlainToken2 responseClass
    class AuthError errorClass

```

## Detailed Authentication Flow - Basic Auth Chain

```mermaid
sequenceDiagram
    participant C as Client
    participant SF as Spring Security Filter
    participant BAC as Basic Auth Chain (Order 1)
    participant UDS as InMemory UserDetailsService
    participant IE as Internal Controller
    participant SC as Security Context
    participant DB as Future Database Integration

    Note over C,DB: Basic Authentication Flow for /internal/** endpoints

    C->>SF: GET /internal/user
    Note right of C: Headers:<br/>Authorization: Basic dGVjaG5pY2FsX3VzZXI6Ym4xMjM=<br/>(technical_user:bn123 encoded)

    SF->>BAC: Route based on path matcher
    Note right of BAC: securityMatcher("/internal/**")<br/>@Order(1) - Highest Priority<br/>Denies access to /api/**

    BAC->>BAC: Decode Basic Auth Header
    Note right of BAC: Base64 decode:<br/>Username: technical_user<br/>Password: bn123

    BAC->>UDS: loadUserByUsername("technical_user")
    Note right of UDS: InMemoryUserDetailsManager<br/>Single configured user

    UDS->>UDS: Validate credentials & load user
    Note right of UDS: User Configuration:<br/>Username: technical_user<br/>Password: {noop}bn123<br/>Roles: [admin, internal]<br/>→ Authorities: [ROLE_admin, ROLE_internal]

    alt Valid Credentials
        UDS-->>BAC: UserDetails object with authorities
        
        BAC->>SC: Set Authentication in SecurityContext
        Note right of SC: Authentication Object:<br/>Principal: technical_user<br/>Credentials: [PROTECTED]<br/>Authorities: [ROLE_admin, ROLE_internal]<br/>Authenticated: true
        
        BAC-->>SF: Authentication Success - Continue filter chain
        SF->>IE: Forward request to /internal/user
        
        IE->>SC: SecurityContextHolder.getContext().getAuthentication()
        SC-->>IE: Current Authentication object
        
        IE->>IE: Build UserDto from Authentication
        Note right of IE: UserDto construction:<br/>- username: auth.getName()<br/>- type: "internal"<br/>- roles: auth.getAuthorities().stream()<br/>    .map(GrantedAuthority::getAuthority)<br/>    .toList()
        
        IE-->>C: HTTP 200 + UserDto JSON
        Note right of C: Response Body:<br/>{<br/>  "username": "technical_user",<br/>  "type": "internal",<br/>  "roles": ["ROLE_admin", "ROLE_internal"]<br/>}
    
    else Invalid Credentials
        UDS-->>BAC: BadCredentialsException
        BAC->>BAC: Clear SecurityContext
        BAC-->>C: HTTP 401 Unauthorized
        Note right of C: Headers:<br/>WWW-Authenticate: Basic realm="Realm"<br/><br/>Body: Unauthorized
    end
    
    Note over DB: Future Enhancement:<br/>Replace InMemoryUserDetailsManager<br/>with JPA UserDetailsService<br/>for dynamic user management

    rect rgb(255, 240, 245)
        Note over C,DB: Integration Points for Real Applications:<br/>1. Replace InMemory with Database UserDetailsService<br/>2. Add password encoding (BCrypt)<br/>3. Implement role-based data filtering<br/>4. Add audit logging for authentication events
    end
```

## Detailed Authentication Flow - OAuth2/JWT Chain

```mermaid
sequenceDiagram
    participant C as Client
    participant SF as Spring Security Filter
    participant OC as OAuth2 Chain (Order 2)
    participant JD as JWT Decoder (NimbusJwtDecoder)
    participant JC as JWT Auth Converter
    participant AE as API Controller
    participant SC as Security Context
    participant KS as External Keycloak/OIDC Provider

    Note over C,KS: OAuth2/JWT Authentication Flow for /api/** endpoints

    Note over C: Client obtains JWT from OIDC Provider
    C->>KS: Authenticate & get JWT
    KS-->>C: JWT Token with realm_access claims
    
    C->>SF: GET /api/user
    Note right of C: Headers:<br/>Authorization: Bearer eyJhbGciOiJSUzI1NiIs...<br/>Content-Type: application/json

    SF->>OC: Route based on path matcher
    Note right of OC: securityMatcher("/api/**")<br/>@Order(2) - Lower Priority<br/>Denies access to /internal/**<br/>CSRF disabled for stateless operation

    OC->>JD: Extract and decode JWT token
    Note right of JD: NimbusJwtDecoder with RSA Public Key:<br/>1. Parse JWT header/payload/signature<br/>2. Verify RSA signature using public key<br/>3. Validate expiration (exp claim)<br/>4. Validate not-before (nbf claim)<br/>5. Validate issuer (iss claim)

    alt Valid JWT Token
        JD-->>OC: Decoded JWT with all claims
        Note right of JD: JWT Claims Example:<br/>{<br/>  "sub": "user123",<br/>  "iss": "https://keycloak.example.com",<br/>  "exp": 1642789200,<br/>  "iat": 1642702800,<br/>  "realm_access": {<br/>    "roles": ["user", "admin"]<br/>  }<br/>}
        
        OC->>JC: Convert JWT to Spring Authentication
        
        JC->>JC: Process realm_access claim for authorities
        Note right of JC: Authority Extraction Logic:<br/>1. Extract jwt.getClaimAsMap("realm_access")<br/>2. Get "roles" list from nested map<br/>3. Prefix each role with "ROLE_"<br/>4. Create SimpleGrantedAuthority objects<br/>→ ["user", "admin"] becomes<br/>→ [ROLE_user, ROLE_admin]
        
        JC-->>OC: JwtAuthenticationToken with authorities
        
        OC->>SC: Set Authentication in SecurityContext
        Note right of SC: JwtAuthenticationToken:<br/>Principal: JWT object (with all claims)<br/>Authorities: [ROLE_user, ROLE_admin]<br/>Authenticated: true<br/>Details: JWT token details
        
        OC-->>SF: Authentication Success - Continue filter chain
        SF->>AE: Forward request to /api/user
        
        AE->>AE: Access JWT via @AuthenticationPrincipal Jwt jwt
        Note right of AE: Direct JWT access in controller:<br/>- jwt.getSubject() for user ID<br/>- jwt.getClaim("realm_access") for roles<br/>- jwt.getClaimsAsMap() for all claims<br/>- No need to access SecurityContext
        
        AE-->>C: HTTP 200 + User Subject String
        Note right of C: Response Body (text/plain):<br/>"User: user123"
    
    else Invalid JWT Token
        JD-->>OC: JwtException (signature/expiry/format error)
        Note right of JD: Possible JWT Errors:<br/>- Invalid signature<br/>- Token expired<br/>- Malformed token<br/>- Invalid issuer<br/>- Missing required claims
        
        OC->>OC: Clear SecurityContext
        OC-->>C: HTTP 401 Unauthorized
        Note right of C: Response Headers:<br/>WWW-Authenticate: Bearer<br/><br/>Response Body:<br/>Unauthorized - Invalid JWT token
    end

    rect rgb(240, 248, 255)
        Note over C,KS: Production Integration Considerations:<br/>1. JWT token refresh mechanism<br/>2. Token blacklisting for logout<br/>3. Role mapping from external identity provider<br/>4. Multi-tenant JWT validation<br/>5. Custom claims processing for business logic
    end
```

## Security Filter Chain Decision Logic

```mermaid
flowchart TD
    Start[Incoming HTTP Request] --> PathCheck{Request Path Analysis}
    
    PathCheck -->|"/internal/**"| BasicChainCheck[Basic Auth Chain - Order 1]
    PathCheck -->|"/api/**"| OAuth2ChainCheck[OAuth2 Chain - Order 2]
    PathCheck -->|"/actuator/**"| ActuatorCheck[Actuator Endpoints]
    PathCheck -->|"Other paths"| DefaultSecurity[Default Security Chain]
    
    %% Basic Auth Chain Flow
    BasicChainCheck --> BasicAuthPresent{Authorization: Basic Header?}
    BasicAuthPresent -->|Yes| BasicDecode[Base64 Decode Credentials]
    BasicAuthPresent -->|No| BasicAuth401[401 - WWW-Authenticate: Basic]
    
    BasicDecode --> BasicValidate{Validate technical_user:bn123?}
    BasicValidate -->|Valid| BasicAPICheck{Request Path Check}
    BasicValidate -->|Invalid| BasicAuth401
    
    BasicAPICheck -->|"/internal/user"| InternalUserEndpoint[GET /internal/user]
    BasicAPICheck -->|"/internal/user/token"| InternalTokenEndpoint[GET /internal/user/token]
    BasicAPICheck -->|"/api/**"| BasicDeny403[403 - Path Denied by Basic Chain]
    
    InternalUserEndpoint --> InternalUserResponse[UserDto JSON Response]
    InternalTokenEndpoint --> InternalTokenResponse[Plain Text: TOKEN123]
    
    %% OAuth2 Chain Flow
    OAuth2ChainCheck --> JWTPresent{Authorization: Bearer Header?}
    JWTPresent -->|Yes| JWTDecode[JWT Signature Validation]
    JWTPresent -->|No| JWT401[401 - WWW-Authenticate: Bearer]
    
    JWTDecode --> JWTValidate{Valid RSA Signature & Claims?}
    JWTValidate -->|Valid| OAuth2PathCheck{Request Path Check}
    JWTValidate -->|Invalid| JWT401
    
    OAuth2PathCheck -->|"/api/user"| APIUserEndpoint[GET /api/user]
    OAuth2PathCheck -->|"/api/user/token"| APITokenEndpoint[GET /api/user/token]
    OAuth2PathCheck -->|"/internal/**"| OAuth2Deny403[403 - Path Denied by OAuth2 Chain]
    OAuth2PathCheck -->|"/actuator/**"| ActuatorAllow[Actuator Access Permitted]
    
    APIUserEndpoint --> APIUserResponse[Plain Text: User Subject]
    APITokenEndpoint --> PreAuthorizeCheck{@PreAuthorize Check}
    
    PreAuthorizeCheck -->|isFullyAuthenticated() = true| APITokenResponse[Plain Text: USER_TOKEN123]
    PreAuthorizeCheck -->|isFullyAuthenticated() = false| PreAuth403[403 - Insufficient Privileges]
    
    %% Actuator Flow
    ActuatorCheck --> ActuatorAllow
    ActuatorAllow --> ActuatorResponse[Actuator Metrics/Health Response]
    
    %% Default Security Flow
    DefaultSecurity --> DefaultAuth{Authentication Required}
    DefaultAuth -->|Required| DefaultAuth401[401 - Authentication Required]
    DefaultAuth -->|Not Required| DefaultAllow[Access Granted]
    
    %% Styling
    classDef pathDecision fill:#fff2cc,stroke:#d6b656,stroke-width:2px
    classDef authProcess fill:#e1d5e7,stroke:#9673a6,stroke-width:2px
    classDef successResponse fill:#d5e8d4,stroke:#82b366,stroke-width:2px
    classDef errorResponse fill:#f8cecc,stroke:#b85450,stroke-width:2px
    classDef securityCheck fill:#dae8fc,stroke:#6c8ebf,stroke-width:2px
    
    class PathCheck,BasicAPICheck,OAuth2PathCheck pathDecision
    class BasicChainCheck,OAuth2ChainCheck,BasicAuthPresent,JWTPresent,BasicDecode,JWTDecode authProcess
    class InternalUserResponse,InternalTokenResponse,APIUserResponse,APITokenResponse,ActuatorResponse,DefaultAllow successResponse
    class BasicAuth401,JWT401,BasicDeny403,OAuth2Deny403,PreAuth403,DefaultAuth401 errorResponse
    class BasicValidate,JWTValidate,PreAuthorizeCheck securityCheck
```

## Request/Response Examples with Complete HTTP Details

### Basic Authentication Examples

```mermaid
sequenceDiagram
    participant C as cURL Client
    participant App as Spring Boot App

    Note over C,App: Successful Basic Auth Request to /internal/user

    C->>App: GET /internal/user HTTP/1.1<br/>Host: localhost:8080<br/>Authorization: Basic dGVjaG5pY2FsX3VzZXI6Ym4xMjM=<br/>Accept: application/json
    Note right of C: Base64("technical_user:bn123")<br/>= "dGVjaG5pY2FsX3VzZXI6Ym4xMjM="

    App-->>C: HTTP/1.1 200 OK<br/>Content-Type: application/json<br/>Content-Length: 89<br/><br/>{<br/>  "username": "technical_user",<br/>  "type": "internal",<br/>  "roles": ["ROLE_admin", "ROLE_internal"]<br/>}

    Note over C,App: Successful Basic Auth Request to /internal/user/token

    C->>App: GET /internal/user/token HTTP/1.1<br/>Host: localhost:8080<br/>Authorization: Basic dGVjaG5pY2FsX3VzZXI6Ym4xMjM=<br/>Accept: text/plain

    App-->>C: HTTP/1.1 200 OK<br/>Content-Type: text/plain<br/>Content-Length: 8<br/><br/>TOKEN123

    Note over C,App: Failed Basic Auth - Wrong Credentials

    C->>App: GET /internal/user HTTP/1.1<br/>Host: localhost:8080<br/>Authorization: Basic d3JvbmdfdXNlcjp3cm9uZ19wYXNz<br/>Accept: application/json
    Note right of C: Base64("wrong_user:wrong_pass")<br/>= "d3JvbmdfdXNlcjp3cm9uZ19wYXNz"

    App-->>C: HTTP/1.1 401 Unauthorized<br/>WWW-Authenticate: Basic realm="Realm"<br/>Content-Type: application/json<br/><br/>{<br/>  "timestamp": "2024-01-15T10:30:00Z",<br/>  "status": 401,<br/>  "error": "Unauthorized",<br/>  "path": "/internal/user"<br/>}

    Note over C,App: Basic Auth trying to access JWT endpoint

    C->>App: GET /api/user HTTP/1.1<br/>Host: localhost:8080<br/>Authorization: Basic dGVjaG5pY2FsX3VzZXI6Ym4xMjM=<br/>Accept: application/json

    App-->>C: HTTP/1.1 403 Forbidden<br/>Content-Type: application/json<br/><br/>{<br/>  "timestamp": "2024-01-15T10:30:00Z",<br/>  "status": 403,<br/>  "error": "Forbidden",<br/>  "message": "Access Denied",<br/>  "path": "/api/user"<br/>}
```

### JWT Authentication Examples

```mermaid
sequenceDiagram
    participant C as cURL Client
    participant App as Spring Boot App

    Note over C,App: Successful JWT Request to /api/user

    C->>App: GET /api/user HTTP/1.1<br/>Host: localhost:8080<br/>Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...<br/>Accept: text/plain
    Note right of C: JWT contains:<br/>- sub: "user123"<br/>- realm_access.roles: ["user", "admin"]<br/>- Valid RSA signature

    App-->>C: HTTP/1.1 200 OK<br/>Content-Type: text/plain<br/>Content-Length: 10<br/><br/>User: user123

    Note over C,App: Successful JWT Request to /api/user/token (with @PreAuthorize)

    C->>App: GET /api/user/token HTTP/1.1<br/>Host: localhost:8080<br/>Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...<br/>Accept: text/plain
    Note right of C: JWT is fully authenticated<br/>@PreAuthorize("isFullyAuthenticated()") passes

    App-->>C: HTTP/1.1 200 OK<br/>Content-Type: text/plain<br/>Content-Length: 14<br/><br/>USER_TOKEN123

    Note over C,App: Failed JWT - Invalid Token

    C->>App: GET /api/user HTTP/1.1<br/>Host: localhost:8080<br/>Authorization: Bearer invalid.jwt.token<br/>Accept: text/plain

    App-->>C: HTTP/1.1 401 Unauthorized<br/>WWW-Authenticate: Bearer<br/>Content-Type: application/json<br/><br/>{<br/>  "timestamp": "2024-01-15T10:30:00Z",<br/>  "status": 401,<br/>  "error": "Unauthorized",<br/>  "message": "Invalid JWT token",<br/>  "path": "/api/user"<br/>}

    Note over C,App: JWT trying to access Basic Auth endpoint

    C->>App: GET /internal/user HTTP/1.1<br/>Host: localhost:8080<br/>Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...<br/>Accept: application/json

    App-->>C: HTTP/1.1 403 Forbidden<br/>Content-Type: application/json<br/><br/>{<br/>  "timestamp": "2024-01-15T10:30:00Z",<br/>  "status": 403,<br/>  "error": "Forbidden",<br/>  "message": "Access Denied",<br/>  "path": "/internal/user"<br/>}
```

## Real-World Integration Patterns and Next Steps

### Complete Post-Authentication Data Access Flow

```mermaid
sequenceDiagram
    participant C as Authenticated Client
    participant AC as API Controller
    participant AS as Application Service
    participant DS as Data Service
    participant DB as Database
    participant Cache as Redis Cache
    participant Audit as Audit Service

    Note over C,Audit: Complete Business Flow After Authentication

    C->>AC: GET /api/users/profile
    Note right of C: JWT: sub="user123", roles=["user", "manager"]

    AC->>AC: Extract user context from JWT
    Note right of AC: @AuthenticationPrincipal Jwt jwt<br/>String userId = jwt.getSubject()<br/>List<String> roles = extractRoles(jwt)

    AC->>AS: getUserProfile(userId, roles)
    
    AS->>Cache: Check user profile cache
    Cache-->>AS: Cache miss
    
    AS->>DS: findUserWithRoleFiltering(userId, roles)
    Note right of DS: Apply role-based data filtering:<br/>- Managers see all fields<br/>- Users see limited fields<br/>- Admin role gets additional metadata

    DS->>DB: SELECT users.* FROM users<br/>WHERE id = ? AND<br/>(role_level <= user_max_level)
    DB-->>DS: User data with role-filtered fields
    
    DS->>AS: UserProfile domain object
    
    AS->>Cache: Cache user profile (TTL: 300s)
    AS->>Audit: Log data access event
    
    AS-->>AC: UserProfileDto
    AC-->>C: HTTP 200 + JSON Response

    Note over C,Audit: Benefits of this pattern:<br/>1. Role-based data filtering<br/>2. Caching for performance<br/>3. Audit trail for compliance<br/>4. Clear separation of concerns
```

### Production-Ready Security Configuration Extensions

```mermaid
flowchart TD
    subgraph "Current Demo Implementation"
        CurrentBasic[InMemoryUserDetailsManager<br/>Static technical_user]
        CurrentJWT[Hardcoded RSA Public Key<br/>Simple realm_access extraction]
        CurrentEndpoints[Demo endpoints returning<br/>static responses]
    end
    
    subgraph "Production Database Integration"
        DBUserService[JpaUserDetailsService]
        UserEntity[User Entity with audit fields]
        RoleHierarchy[Hierarchical role system]
        PasswordEncoder[BCrypt password encoding]
        
        DBUserService --> UserEntity
        UserEntity --> RoleHierarchy
        RoleHierarchy --> PasswordEncoder
    end
    
    subgraph "Advanced JWT Processing"
        JWTValidator[Multi-issuer JWT validation]
        ClaimsProcessor[Custom claims processing]
        TokenBlacklist[JWT blacklist for logout]
        RefreshToken[Refresh token handling]
        
        JWTValidator --> ClaimsProcessor
        ClaimsProcessor --> TokenBlacklist
        TokenBlacklist --> RefreshToken
    end
    
    subgraph "Enhanced Authorization"
        MethodSecurity[@PreAuthorize with SpEL]
        CustomExpressions[Custom security expressions]
        DataFiltering[Row-level security]
        APIRateLimit[Rate limiting by user role]
        
        MethodSecurity --> CustomExpressions
        CustomExpressions --> DataFiltering
        DataFiltering --> APIRateLimit
    end
    
    subgraph "Observability & Security"
        SecurityEvents[Spring Security Events]
        AuditLog[Comprehensive audit logging]
        Metrics[Prometheus security metrics]
        AlertSystem[Failed auth alerts]
        
        SecurityEvents --> AuditLog
        AuditLog --> Metrics
        Metrics --> AlertSystem
    end
    
    CurrentBasic -.->|Upgrade Path| DBUserService
    CurrentJWT -.->|Enhance| JWTValidator
    CurrentEndpoints -.->|Secure| MethodSecurity
    
    DBUserService --> SecurityEvents
    JWTValidator --> SecurityEvents
    MethodSecurity --> SecurityEvents
    
    classDef current fill:#ffeb3b,stroke:#f57f17,stroke-width:2px
    classDef production fill:#4caf50,stroke:#2e7d32,stroke-width:2px
    classDef advanced fill:#2196f3,stroke:#1565c0,stroke-width:2px
    classDef security fill:#9c27b0,stroke:#6a1b9a,stroke-width:2px
    classDef observability fill:#ff5722,stroke:#d84315,stroke-width:2px
    
    class CurrentBasic,CurrentJWT,CurrentEndpoints current
    class DBUserService,UserEntity,RoleHierarchy,PasswordEncoder production
    class JWTValidator,ClaimsProcessor,TokenBlacklist,RefreshToken advanced
    class MethodSecurity,CustomExpressions,DataFiltering,APIRateLimit security
    class SecurityEvents,AuditLog,Metrics,AlertSystem observability
```

### Multi-Tenant Architecture Extension

```mermaid
flowchart TD
    subgraph "Request Processing"
        Request[Incoming Request]
        TenantResolver[Tenant Resolution]
        SecurityChain[Security Filter Chain]
    end
    
    subgraph "Basic Auth - Multi-tenant"
        BasicAuth[Basic Authentication]
        TenantUserService[Tenant-aware UserDetailsService]
        TenantDB[(Tenant Database)]
    end
    
    subgraph "JWT - Multi-tenant"
        JWTAuth[JWT Authentication]
        TenantClaims[Tenant ID from JWT claims]
        JWTValidation[Tenant-specific key validation]
    end
    
    subgraph "Data Access Layer"
        TenantContext[Tenant Context Holder]
        DataSource[Tenant-specific DataSource]
        RowSecurity[Row-level security filters]
    end
    
    Request --> TenantResolver
    TenantResolver --> SecurityChain
    
    SecurityChain --> BasicAuth
    SecurityChain --> JWTAuth
    
    BasicAuth --> TenantUserService
    TenantUserService --> TenantDB
    
    JWTAuth --> TenantClaims
    TenantClaims --> JWTValidation
    
    TenantUserService --> TenantContext
    JWTValidation --> TenantContext
    TenantContext --> DataSource
    DataSource --> RowSecurity
    
    classDef tenant fill:#e8f5e8,stroke:#2e7d32,stroke-width:3px
    classDef security fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    
    class TenantResolver,TenantUserService,TenantClaims,TenantContext tenant
    class BasicAuth,JWTAuth,SecurityChain,JWTValidation security
```

## Testing and Validation Guide

### cURL Testing Commands

```bash
# Basic Authentication Tests
# Test 1: Valid basic auth to /internal/user
curl -X GET "http://localhost:8080/internal/user" \
     -H "Authorization: Basic dGVjaG5pY2FsX3VzZXI6Ym4xMjM=" \
     -H "Accept: application/json" \
     -v

# Test 2: Valid basic auth to /internal/user/token
curl -X GET "http://localhost:8080/internal/user/token" \
     -H "Authorization: Basic dGVjaG5pY2FsX3VzZXI6Ym4xMjM=" \
     -H "Accept: text/plain" \
     -v

# Test 3: Invalid basic auth credentials
curl -X GET "http://localhost:8080/internal/user" \
     -H "Authorization: Basic aW52YWxpZDppbnZhbGlk" \
     -H "Accept: application/json" \
     -v

# Test 4: Basic auth trying to access JWT endpoint (should fail)
curl -X GET "http://localhost:8080/api/user" \
     -H "Authorization: Basic dGVjaG5pY2FsX3VzZXI6Ym4xMjM=" \
     -H "Accept: application/json" \
     -v

# JWT Authentication Tests
# Test 5: Valid JWT to /api/user (requires valid JWT token)
curl -X GET "http://localhost:8080/api/user" \
     -H "Authorization: Bearer YOUR_VALID_JWT_TOKEN" \
     -H "Accept: text/plain" \
     -v

# Test 6: Valid JWT to /api/user/token (requires @PreAuthorize)
curl -X GET "http://localhost:8080/api/user/token" \
     -H "Authorization: Bearer YOUR_VALID_JWT_TOKEN" \
     -H "Accept: text/plain" \
     -v

# Test 7: Invalid JWT token
curl -X GET "http://localhost:8080/api/user" \
     -H "Authorization: Bearer invalid.jwt.token" \
     -H "Accept: text/plain" \
     -v

# Test 8: JWT trying to access basic auth endpoint (should fail)
curl -X GET "http://localhost:8080/internal/user" \
     -H "Authorization: Bearer YOUR_VALID_JWT_TOKEN" \
     -H "Accept: application/json" \
     -v

# Test 9: No authentication
curl -X GET "http://localhost:8080/internal/user" \
     -H "Accept: application/json" \
     -v
```

## Key Configuration Summary

### Security Filter Chains
```mermaid
graph LR
    subgraph "Chain Priority & Path Matching"
        Order1[Basic Auth Chain<br/>@Order(1)<br/>securityMatcher("/internal/**")]
        Order2[OAuth2 Chain<br/>@Order(2)<br/>securityMatcher("/api/**")]
        Default[Default Security<br/>Other paths]
    end
    
    subgraph "Path Isolation Rules"
        BasicDeny[Basic Chain denies<br/>"/api/**" requests]
        OAuth2Deny[OAuth2 Chain denies<br/>"/internal/**" requests]
        ActuatorPermit[OAuth2 Chain permits<br/>"/actuator/**" requests]
    end
    
    Order1 --> BasicDeny
    Order2 --> OAuth2Deny
    Order2 --> ActuatorPermit
    
    classDef chain fill:#e1f5fe,stroke:#0277bd,stroke-width:2px
    classDef rule fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    
    class Order1,Order2,Default chain
    class BasicDeny,OAuth2Deny,ActuatorPermit rule
```

### Authentication Mechanisms Detail

| Feature | Basic Auth Chain | OAuth2/JWT Chain |
|---------|------------------|------------------|
| **Order** | 1 (Higher Priority) | 2 (Lower Priority) |
| **Paths** | `/internal/**` | `/api/**`, `/actuator/**` |
| **Credentials** | `technical_user:bn123` | Valid JWT with RSA signature |
| **User Store** | InMemoryUserDetailsManager | JWT Claims (no local storage) |
| **Roles** | `[admin, internal]` → `[ROLE_admin, ROLE_internal]` | `realm_access.roles` → `[ROLE_*]` |
| **Security** | HTTP Basic (Base64) | Bearer Token (RSA-signed JWT) |
| **Validation** | Username/password match | RSA public key signature verification |
| **Session** | Stateful (can be) | Stateless |
| **CSRF** | Enabled (default) | Disabled |

### Endpoint Behavior Matrix

| Endpoint | Basic Auth | JWT Auth | No Auth | Response Type | Special Authorization |
|----------|------------|----------|---------|---------------|---------------------|
| `GET /internal/user` | ✅ UserDto JSON | ❌ 403 Forbidden | ❌ 401 Unauthorized | `application/json` | None |
| `GET /internal/user/token` | ✅ "TOKEN123" | ❌ 403 Forbidden | ❌ 401 Unauthorized | `text/plain` | None |
| `GET /api/user` | ❌ 403 Forbidden | ✅ "User: {subject}" | ❌ 401 Unauthorized | `text/plain` | None |
| `GET /api/user/token` | ❌ 403 Forbidden | ✅ "USER_TOKEN123" | ❌ 401 Unauthorized | `text/plain` | `@PreAuthorize("isFullyAuthenticated()")` |
| `GET /actuator/health` | ❌ 403 Forbidden | ✅ Health data | ❌ 401 Unauthorized | `application/json` | None |

### Production Deployment Checklist

```mermaid
graph TD
    subgraph "Security Hardening"
        A1[Replace InMemory with Database UserDetailsService]
        A2[Implement proper password encoding BCrypt]
        A3[Add JWT token blacklist for logout]
        A4[Configure proper CORS policies]
        A5[Enable HTTPS only]
        A6[Add rate limiting]
    end
    
    subgraph "Monitoring & Observability"
        B1[Spring Security Events logging]
        B2[Failed authentication alerting]
        B3[Prometheus security metrics]
        B4[Distributed tracing correlation]
        B5[Audit trail for compliance]
    end
    
    subgraph "Operational Requirements"
        C1[External JWT issuer configuration]
        C2[Key rotation strategy]
        C3[Multi-environment property management]
        C4[Health check endpoints]
        C5[Graceful shutdown handling]
    end
    
    subgraph "Testing & Validation"
        D1[Security integration tests]
        D2[Penetration testing]
        D3[Load testing with auth]
        D4[JWT expiry edge cases]
        D5[Cross-chain boundary tests]
    end
    
    A1 --> B1
    A2 --> B2
    A3 --> B3
    A4 --> C1
    A5 --> C2
    A6 --> D1
    
    classDef security fill:#ffcdd2,stroke:#d32f2f,stroke-width:2px
    classDef monitoring fill:#e8f5e8,stroke:#4caf50,stroke-width:2px
    classDef operational fill:#fff3e0,stroke:#ff9800,stroke-width:2px
    classDef testing fill:#e3f2fd,stroke:#2196f3,stroke-width:2px
    
    class A1,A2,A3,A4,A5,A6 security
    class B1,B2,B3,B4,B5 monitoring
    class C1,C2,C3,C4,C5 operational
    class D1,D2,D3,D4,D5 testing
```

## Architecture Benefits and Trade-offs

### ✅ Benefits
- **Clear Separation**: Each authentication mechanism has its own dedicated filter chain
- **Security Isolation**: Explicit denial prevents cross-contamination between auth types
- **Scalable Design**: Easy to add additional authentication mechanisms as new chains
- **Standard Compliance**: Uses Spring Security best practices and standard HTTP authentication
- **Flexible Authorization**: Support for both role-based and method-level security
- **Stateless Option**: JWT chain provides stateless authentication for API endpoints

### ⚠️ Trade-offs
- **Complexity**: Multiple filter chains add configuration complexity
- **Memory Usage**: InMemory user store not suitable for production scale
- **Key Management**: RSA public key requires secure distribution and rotation strategy
- **Testing Complexity**: Need to test all authentication paths and cross-chain boundaries
- **Monitoring Overhead**: Multiple authentication paths require comprehensive observability

This architecture provides a robust foundation for applications requiring multiple authentication mechanisms while maintaining clear security boundaries and following Spring Security best practices.