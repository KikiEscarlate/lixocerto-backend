# Plano: Corrigir Deploy Railway + Conectar Frontend Vercel

## Contexto
- **Backend**: Spring Boot 4.1.2, Java 21, PostgreSQL (JPA/Hibernate)
- **Frontend**: Já no Vercel em `https://lixocerto-front-main.vercel.app/`
- **Railway**: Deploy ativo em `https://thriving-gratitude-production-626714f5.up.railway.app` mas crashando (sem banco)

## Problemas Identificados
1. **Sem banco de dados** - `application.properties` usa `localhost:5432` mas Railway não provisionou PostgreSQL
2. **CORS não configurado** - `app.cors.allowed-origins` só tem localhost
3. **Variáveis de ambiente** - Faltam `SPRING_DATASOURCE_URL`, `USERNAME`, `PASSWORD` vindas do Railway

## Passos de Correção

### 1. Adicionar PostgreSQL no Railway
- No painel Railway do projeto → **+ Create** → **Database** → **PostgreSQL**
- Aguardar provisionamento (1-2 min)
- Copiar as variáveis geradas: `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD`

### 2. Configurar Variáveis de Ambiente no Railway (aba Variables)
Adicionar/atualizar:
```
SPRING_DATASOURCE_URL=jdbc:postgresql://${PGHOST}:${PGPORT}/${PGDATABASE}
SPRING_DATASOURCE_USERNAME=${PGUSER}
SPRING_DATASOURCE_PASSWORD=${PGPASSWORD}
SPRING_JPA_HIBERNATE_DDL_AUTO=update
SPRING_JPA_SHOW_SQL=true
APP_CORS_ALLOWED_ORIGINS=https://lixocerto-front-main.vercel.app
GEMINI_API_KEY=<sua-chave-se-tiver>
```
> **Importante**: Use a sintaxe `${VAR}` do Railway para referenciar as variáveis do PostgreSQL automaticamente.

### 3. Ajustar `application.properties` (opcional, mas recomendado)
O Railway injeta as variáveis via `spring.config.import=optional:file:.env[.properties]`.
Manter o arquivo como está funciona, mas pode adicionar fallback para perfil `prod`:
```properties
# application.properties (linha 18)
app.cors.allowed-origins=${APP_CORS_ALLOWED_ORIGINS:http://localhost:3000,http://localhost:5173}
```

### 4. Verificar Porta no Railway (Networking → Public Networking)
- Confirmar que a porta exposta é **8080** (padrão do Spring Boot)
- Se estiver diferente, editar para 8080

### 5. Redeploy Automático
- Como está conectado ao GitHub (branch `main`), basta dar `git push` após ajustar o CORS no código (passo 3) ou o Railway fará redeploy ao salvar as Variables.

### 6. Testar Backend
```bash
# Health check
curl https://thriving-gratitude-production-626714f5.up.railway.app/actuator/health

# Ou qualquer endpoint da API
curl https://thriving-gratitude-production-626714f5.up.railway.app/api/categorias
```

### 7. Conectar Frontend (Vercel)
No painel Vercel do projeto frontend → **Settings → Environment Variables**:
```
NEXT_PUBLIC_API_URL=https://thriving-gratitude-production-626714f5.up.railway.app
```
- Redeploy no Vercel (ou `git push` no repo do frontend)

### 8. Validar Integração Ponta-a-Ponta
- Acessar `https://lixocerto-front-main.vercel.app/`
- Testar fluxo principal (cadastro, login, ação principal)
- Verificar no console do navegador se não há erros de CORS

## Riscos / Pontos de Atenção
- **Crash loop**: O Railway reinicia o container a cada falha. Após adicionar o PostgreSQL e variáveis, o primeiro deploy bem-sucedido estabiliza.
- **DDL_AUTO=update**: Em produção, considere `validate` ou Flyway/Liquibase. Para MVP, `update` é aceitável.
- **CORS**: Se o frontend usar subdomínios ou preview deployments, usar `https://*.vercel.app` ou lista explícita.

## Validação Final
- [ ] PostgreSQL provisionado no Railway
- [ ] Variáveis de ambiente configuradas (referenciando `${PGHOST}` etc.)
- [ ] CORS liberado para `https://lixocerto-front-main.vercel.app`
- [ ] Backend responde 200 em `/actuator/health` ou endpoint real
- [ ] Frontend consegue chamar API sem erro de CORS
- [ ] Fluxo principal funciona no navegador