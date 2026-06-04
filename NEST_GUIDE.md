# Guia NestJS — Fase 1: CRUD de Usuário + Autenticação

> Trilha passo a passo pra você **codar lendo**. Cada passo explica **o quê**, **o porquê** e **a boa prática de mercado**.
> O código mostrado é **referência** — digite e entenda, não copie no automático. Onde tiver 📝 **Sua vez**, é desafio pra você fechar sozinho.

## Índice

- [Como o NestJS pensa (mapa mental)](#como-o-nestjs-pensa-mapa-mental)
- [Passo 0 — Dependências](#passo-0--dependências)
- [Passo 1 — Prisma como módulo injetável](#passo-1--prisma-como-módulo-injetável)
- [Passo 2 — Config e variáveis de ambiente](#passo-2--config-e-variáveis-de-ambiente)
- [Passo 3 — main.ts: ValidationPipe global](#passo-3--maints-validationpipe-global)
- [Passo 4 — Módulo User (CRUD)](#passo-4--módulo-user-crud)
- [Passo 5 — Nunca vaze a senha](#passo-5--nunca-vaze-a-senha)
- [Passo 6 — Autenticação (JWT)](#passo-6--autenticação-jwt)
- [Passo 7 — Proteger rotas com Guard](#passo-7--proteger-rotas-com-guard)
- [Passo 8 — Swagger (testar a API no navegador)](#passo-8--swagger-testar-a-api-no-navegador)
- [Onde este guia vai além da doc oficial](#onde-este-guia-vai-além-da-doc-oficial)
- [Checklist de boas práticas](#checklist-de-boas-práticas)
- [Fase 2 — o que vem depois](#fase-2--o-que-vem-depois)

---

## Como o NestJS pensa (mapa mental)

Antes de codar, segura esses 4 conceitos — eles explicam 90% do framework:

| Conceito | O que é | Analogia |
|----------|---------|----------|
| **Module** | Caixa que agrupa funcionalidades relacionadas e declara o que entra/sai | uma "pasta com regras de importação/exportação" |
| **Controller** | Recebe a requisição HTTP, valida entrada, **delega** e devolve resposta. **Não tem regra de negócio.** | o "garçom" |
| **Provider/Service** | Onde mora a **regra de negócio** e o acesso a dados | a "cozinha" |
| **Dependency Injection (DI)** | Você **declara** o que precisa no construtor; o Nest **entrega** pronto | você pede o prato, não cozinha |

A regra de ouro do mercado: **controller fino, service gordo.** O controller só orquestra HTTP; toda lógica vai pro service. Isso deixa a lógica testável sem subir um servidor HTTP.

```
Requisição → Controller (valida DTO) → Service (regra + Prisma) → Banco
                                            ↓
Resposta   ← Controller (formata)    ← Service (retorna dado)
```

> 📖 Doc oficial pra ler em paralelo: https://docs.nestjs.com/first-steps

---

## Passo 0 — Dependências

Instale os pacotes (rode no terminal, na raiz do projeto):

```powershell
# Prisma (ORM)
npm install @prisma/client
npm install -D prisma

# Config / validação de ambiente
npm install @nestjs/config

# Validação de DTOs (entrada das requisições)
npm install class-validator class-transformer

# Hash de senha
npm install bcrypt
npm install -D @types/bcrypt

# Autenticação JWT
npm install @nestjs/jwt @nestjs/passport passport passport-jwt
npm install -D @types/passport-jwt

# Swagger / OpenAPI (testar a API no navegador) — usado no Passo 8
npm install @nestjs/swagger
```

> 💡 **Dica Windows:** o `bcrypt` compila código nativo (precisa de build tools). Se der erro na instalação, troque por **`bcryptjs`** (`npm i bcryptjs` + `npm i -D @types/bcryptjs`) — é JavaScript puro, mesma API, sem compilar nada. Em produção séria muita gente usa o `bcrypt` nativo (mais rápido), mas pra aprender o `bcryptjs` evita dor de cabeça.

**Por que cada um?**
- `class-validator` + `class-transformer` → validam o corpo da requisição **declarativamente** (com decorators nos DTOs). É o padrão do Nest.
- `@nestjs/config` → carrega `.env` e dá acesso tipado/centralizado às variáveis. Boa prática: **nunca** ler `process.env` espalhado pelo código.
- `bcrypt` → transforma a senha num hash irreversível. **Nunca** salve senha em texto puro.
- `@nestjs/jwt` + `passport-jwt` → emitem e validam tokens JWT pro login.

---

## Passo 1 — Prisma como módulo injetável

O Prisma já está no projeto (você criou o `schema.prisma`). Agora vamos integrá-lo ao Nest **do jeito certo**: encapsulado num `PrismaService` injetável, em vez de instanciar `new PrismaClient()` espalhado.

### 1.1 — Ajuste o `datasource` e o `model User`

No `prisma/schema.prisma`:

```prisma
generator client {
  provider     = "prisma-client"          // gerador NOVO (recomendado pela doc atual)
  output       = "../src/generated/prisma" // onde o client é gerado (pasta SUA, não node_modules)
  moduleFormat = "cjs"                     // seu projeto é CommonJS (não tem "type":"module")
}

datasource db {
  provider = "mysql"
  url      = env("DATABASE_URL")
}

model User {
  id        Int       @id @default(autoincrement())
  username  String    @unique
  email     String    @unique
  password  String                          // guarda o HASH, nunca o texto
  nick      String?
  birthDate DateTime?
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt

  @@map("users")                            // nome da tabela no banco (convenção: plural, snake_case)
}
```

**Entendendo o gerador novo (`prisma-client`):**
- Ele **não** gera o client dentro de `node_modules` — gera numa **pasta sua** (`src/generated/prisma`). Por isso o `output` é **obrigatório**.
- Consequência prática: você **não** importa mais de `@prisma/client`, e sim de `../generated/prisma/client` (veja o `PrismaService` abaixo).
- `moduleFormat = "cjs"` casa com seu `tsconfig` (`module: nodenext` + sem `"type":"module"` = CommonJS).

> 📌 **Adicione a pasta gerada ao `.gitignore`** (código gerado não se versiona):
> ```
> /src/generated
> ```

> 🔎 **Diferença pro exemplo da doc:** a [recipe oficial](https://docs.nestjs.com/recipes/prisma) usa SQLite com um *driver adapter* (`@prisma/adapter-better-sqlite3`) passado no construtor. Pra **MySQL** dá pra usar o gerador novo **sem adapter** (conexão direta pela `url` do `datasource`), que é mais simples pra começar. Se mais pra frente você quiser usar adapter de MySQL (`@prisma/adapter-mariadb`), me avisa que ajustamos. Se na sua versão do Prisma o gerador novo exigir adapter, também me chama.

No `.env`, garanta a `DATABASE_URL` (usuário comum, não root — lembra da nossa conversa):

```
DATABASE_URL="mysql://football:football@localhost:3306/football"
```

### 1.2 — Suba o banco e rode a primeira migration

```powershell
docker compose up -d          # sobe o MySQL
npx prisma migrate dev --name init_users
```

Isso cria a tabela `users`, gera o Prisma Client e salva a migration em `prisma/migrations/`.

> ⚠️ Se der erro de permissão no "shadow database" (lembra que falamos?), troque a `DATABASE_URL` pra `root:root` **só em desenvolvimento**.

### 1.3 — Crie o `PrismaService` e o `PrismaModule`

`src/prisma/prisma.service.ts`:

```ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '../generated/prisma/client'; // ← gerador novo: importa da pasta gerada, não de @prisma/client

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  // OnModuleInit: hook de ciclo de vida do Nest. Conecta ao subir o app.
  async onModuleInit() {
    await this.$connect();
  }
}
```

> 🔎 **Diferença pro exemplo da doc:** a recipe atual nem usa `onModuleInit` (deixa o connect "preguiçoso"). Mantenho aqui porque conectar explicitamente no boot é um hábito bom — falha cedo se o banco estiver fora. É opcional, mas didático.

`src/prisma/prisma.module.ts`:

```ts
import { Global, Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';

@Global()                        // @Global: disponível em todo lugar sem reimportar
@Module({
  providers: [PrismaService],
  exports: [PrismaService],      // exporta pra outros módulos injetarem
})
export class PrismaModule {}
```

**Por quê assim?**
- `@Injectable()` → registra a classe no sistema de DI; agora qualquer service pode pedir `PrismaService` no construtor.
- `@Global()` → como o banco é usado em quase todo módulo, marcar global evita reimportar toda hora. (Use `@Global` com parcimônia — pra infra transversal como Prisma é aceitável.)
- Encapsular o client num service deixa você adicionar logging, middlewares e mockar em testes facilmente.

> 🔎 **Diferença pro exemplo da doc:** a recipe oficial injeta o `PrismaService` direto, **sem** um `PrismaModule` dedicado. O módulo `@Global` é um upgrade de organização comum em projetos reais — você evita reimportar o Prisma em cada feature.

📝 **Sua vez:** importe o `PrismaModule` no `imports: []` do `AppModule`.

---

## Passo 2 — Config e variáveis de ambiente

Boa prática: variáveis de ambiente passam por **um** lugar centralizado e validado.

No `AppModule`, configure o `ConfigModule`:

```ts
import { ConfigModule } from '@nestjs/config';

@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }), // lê o .env e expõe via ConfigService
    PrismaModule,
    // UserModule, AuthModule virão aqui
  ],
})
export class AppModule {}
```

> 🏆 **Nível mercado:** times sérios validam o `.env` no boot (com `Joi` ou `zod`), pra o app **falhar rápido** se faltar uma variável (ex.: `JWT_SECRET`). Anote como melhoria futura — por ora `isGlobal: true` já basta.

📝 Adicione ao `.env`:
```
JWT_SECRET="troque-isto-por-um-valor-aleatorio-longo"
JWT_EXPIRES_IN="1d"
```

---

## Passo 3 — main.ts: ValidationPipe global

Pra os decorators de validação dos DTOs realmente funcionarem, ligue o `ValidationPipe` globalmente:

```ts
import { ValidationPipe } from '@nestjs/common';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,             // remove campos que não estão no DTO
      forbidNonWhitelisted: true,  // erro 400 se mandarem campo extra
      transform: true,             // converte tipos (ex: "1" string → 1 number)
    }),
  );

  await app.listen(process.env.PORT ?? 3000);
}
```

**Por quê?** `whitelist` + `forbidNonWhitelisted` blindam contra **mass assignment** (alguém mandar `{ "isAdmin": true }` num cadastro). É segurança de graça, padrão em todo projeto Nest sério.

---

## Passo 4 — Módulo User (CRUD)

Gere o esqueleto com o CLI (ele cria arquivos e já registra no module):

```powershell
npx nest g resource user
# Pergunta 1: transport layer → escolha "REST API"
# Pergunta 2: "generate CRUD entry points?" → Yes
```

Isso cria a pasta `src/user/` com `user.module.ts`, `user.controller.ts`, `user.service.ts`, os DTOs em `dto/`, a `entities/user.entity.ts`, os arquivos de teste `*.spec.ts`, **e já registra o `UserModule` no `AppModule`**. Agora vamos preencher com boas práticas.

> 💡 Não quer os arquivos de teste agora? Use `npx nest g resource user --no-spec`. (Mas testar é boa prática — vale manter pra exercitar depois.)

### 4.1 — DTOs com validação

`src/user/dto/create-user.dto.ts`:

```ts
import { IsEmail, IsString, MinLength, IsOptional, IsDateString } from 'class-validator';

export class CreateUserDto {
  @IsString()
  @MinLength(3)
  username: string;

  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)            // regra de negócio: senha mínima
  password: string;

  @IsOptional()
  @IsString()
  nick?: string;

  @IsOptional()
  @IsDateString()         // espera "2000-01-31" (ISO)
  birthDate?: string;
}
```

`src/user/dto/update-user.dto.ts` — reaproveite com `PartialType` (todos os campos viram opcionais):

```ts
import { PartialType } from '@nestjs/mapped-types';
import { CreateUserDto } from './create-user.dto';

export class UpdateUserDto extends PartialType(CreateUserDto) {}
```

> 🏆 **Por que DTO e não usar o tipo do Prisma direto?** O DTO é o **contrato da sua API** (o que o mundo externo pode mandar), separado do **modelo do banco**. Isso te dá liberdade pra evoluir o banco sem quebrar a API, e é onde mora a validação. Acoplar os dois é um erro comum de iniciante.

### 4.2 — Service (regra de negócio + Prisma)

`src/user/user.service.ts` — aqui mora a lógica. Pontos de boa prática:
- **hashear a senha** antes de salvar;
- tratar **e-mail/username duplicado** com erro HTTP adequado;
- nunca devolver o campo `password` (veja Passo 5).

```ts
import { Injectable, ConflictException, NotFoundException } from '@nestjs/common';
import * as bcrypt from 'bcrypt';
import { PrismaService } from '../prisma/prisma.service';
import { CreateUserDto } from './dto/create-user.dto';

@Injectable()
export class UserService {
  constructor(private readonly prisma: PrismaService) {} // ← DI: Nest injeta o PrismaService

  async create(dto: CreateUserDto) {
    const hash = await bcrypt.hash(dto.password, 10); // 10 = "salt rounds"

    try {
      return await this.prisma.user.create({
        data: {
          username: dto.username,
          email: dto.email,
          password: hash,
          nick: dto.nick,
          birthDate: dto.birthDate ? new Date(dto.birthDate) : undefined,
        },
      });
    } catch (e) {
      // P2002 = violação de @unique no Prisma
      if (e.code === 'P2002') {
        throw new ConflictException('username ou email já cadastrado');
      }
      throw e;
    }
  }

  // 📝 Sua vez: implemente findAll, findOne, update, remove
  // Dica: em findOne, se não achar → throw new NotFoundException()
}
```

**Conceitos novos aqui:**
- `ConflictException`, `NotFoundException` → exceções HTTP nativas do Nest. Você **lança** e o Nest converte no status certo (409, 404). Não precisa montar resposta de erro na mão.
- `private readonly prisma: PrismaService` no construtor → **isso é DI**. O `private readonly` já declara *e* atribui a propriedade (atalho do TypeScript).

### 4.3 — Controller (fino!)

`src/user/user.controller.ts`:

```ts
import { Controller, Get, Post, Body, Param, Patch, Delete, ParseIntPipe } from '@nestjs/common';
import { UserService } from './user.service';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';

@Controller('users') // rota base: /users
export class UserController {
  constructor(private readonly userService: UserService) {}

  @Post()
  create(@Body() dto: CreateUserDto) {
    return this.userService.create(dto);
  }

  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {
    // ParseIntPipe: converte e valida que :id é número, senão 400
    return this.userService.findOne(id);
  }

  // 📝 Sua vez: @Get() findAll, @Patch(':id') update, @Delete(':id') remove
}
```

Repare como o controller **só repassa** pro service. Essa é a "altitude" certa de um controller.

> 📖 Doc: https://docs.nestjs.com/controllers e https://docs.nestjs.com/techniques/validation

---

## Passo 5 — Nunca vaze a senha

Hoje seus endpoints devolvem o `User` inteiro — **incluindo o hash da senha**. Isso é vazamento, mesmo sendo hash. Duas formas comuns no mercado:

**Opção A (simples) — `select` no Prisma:** escolha explicitamente o que retornar.
```ts
return this.prisma.user.findUnique({
  where: { id },
  select: { id: true, username: true, email: true, nick: true, createdAt: true },
  // password não está aqui → não volta
});
```

**Opção B (idiomática Nest) — `ClassSerializerInterceptor` + `@Exclude()`** numa entity. Mais elegante e reaproveitável, mas tem mais peças. Vale estudar depois: https://docs.nestjs.com/techniques/serialization

📝 **Sua vez:** comece pela Opção A em todos os métodos de leitura.

> 🏆 Regra de mercado: **trate dado sensível por padrão como "não sai"**. É mais seguro listar o que pode sair (allowlist) do que lembrar de esconder o que não pode.

---

## Passo 6 — Autenticação (JWT)

Fluxo que vamos montar:

```
POST /auth/login (email + senha)
   → AuthService valida senha com bcrypt.compare
   → gera um JWT assinado com JWT_SECRET
   → devolve { access_token }

Requisição protegida → header "Authorization: Bearer <token>"
   → JwtStrategy valida o token
   → injeta o usuário em req.user
```

### 6.1 — AuthModule

```powershell
npx nest generate module auth
npx nest generate service auth
npx nest generate controller auth
```

Configure o `JwtModule` no `auth.module.ts`:

```ts
import { Module } from '@nestjs/common';
import { JwtModule } from '@nestjs/jwt';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { PassportModule } from '@nestjs/passport';
import { AuthService } from './auth.service';
import { AuthController } from './auth.controller';
import { JwtStrategy } from './strategies/jwt.strategy';
import { UserModule } from '../user/user.module';

@Module({
  imports: [
    PassportModule,
    UserModule, // pra reutilizar busca de usuário (exporte o UserService no UserModule!)
    JwtModule.registerAsync({
      // registerAsync: precisamos do ConfigService pra ler o segredo do .env
      imports: [ConfigModule],
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        secret: config.get<string>('JWT_SECRET'),
        signOptions: { expiresIn: config.get<string>('JWT_EXPIRES_IN') },
      }),
    }),
  ],
  controllers: [AuthController],
  providers: [AuthService, JwtStrategy],
})
export class AuthModule {}
```

> 💡 `registerAsync` + `useFactory` é o jeito padrão de configurar um módulo **usando outra dependência** (aqui, o `ConfigService`). Você vai ver esse padrão o tempo todo no Nest.

> 🔎 **Diferença pro exemplo da doc (importante):** o [recipe/passport](https://docs.nestjs.com/recipes/passport) usa `JwtModule.register({ secret: jwtConstants.secret })` com o segredo **escrito num arquivo `.ts`** — e a própria doc avisa *"DO NOT USE THIS VALUE"*. Aqui usamos `registerAsync` lendo `JWT_SECRET` do `.env` via `ConfigService`, que é como se faz em produção. Faça o mesmo na `JwtStrategy` (ela já recebe o `ConfigService` no construtor no exemplo do Passo 6.3).

📝 No `UserModule`, adicione `exports: [UserService]` pra o Auth poder injetá-lo.

### 6.2 — AuthService

```ts
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import * as bcrypt from 'bcrypt';
import { PrismaService } from '../prisma/prisma.service';

@Injectable()
export class AuthService {
  constructor(
    private readonly prisma: PrismaService,
    private readonly jwt: JwtService,
  ) {}

  async login(email: string, password: string) {
    const user = await this.prisma.user.findUnique({ where: { email } });

    // mensagem genérica de propósito: não revele se foi o email ou a senha que errou
    if (!user || !(await bcrypt.compare(password, user.password))) {
      throw new UnauthorizedException('credenciais inválidas');
    }

    const payload = { sub: user.id, username: user.username };
    return { access_token: await this.jwt.signAsync(payload) };
  }
}
```

> 🏆 **Segurança:** a mensagem de erro é **a mesma** pra "email não existe" e "senha errada". Mensagens diferentes deixam um atacante descobrir quais e-mails existem (enumeração de usuários).

### 6.3 — JwtStrategy

`src/auth/strategies/jwt.strategy.ts` — ensina o Passport a **validar** o token nas rotas protegidas:

```ts
import { Injectable } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';
import { ConfigService } from '@nestjs/config';

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(config: ConfigService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(), // lê "Bearer <token>"
      ignoreExpiration: false,
      secretOrKey: config.get<string>('JWT_SECRET'),
    });
  }

  // o que isto retorna vira req.user nas rotas protegidas
  validate(payload: { sub: number; username: string }) {
    return { id: payload.sub, username: payload.username };
  }
}
```

### 6.4 — AuthController

```ts
import { Controller, Post, Body, HttpCode, HttpStatus } from '@nestjs/common';
import { AuthService } from './auth.service';
import { LoginDto } from './dto/login.dto';

@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  @Post('login')
  @HttpCode(HttpStatus.OK) // POST por padrão devolve 201; login faz mais sentido 200
  login(@Body() dto: LoginDto) {
    return this.authService.login(dto.email, dto.password);
  }
}
```

📝 **Sua vez:** crie o `LoginDto` (`email` com `@IsEmail`, `password` com `@IsString`). E pense: o `register` (cadastro) você já tem como `POST /users` — ou pode mover pro `auth`. Decida e justifique pra si mesmo.

> 📖 Doc de auth (leia inteira, é a referência canônica): https://docs.nestjs.com/security/authentication

---

## Passo 7 — Proteger rotas com Guard

Crie um guard reaproveitável `src/auth/guards/jwt-auth.guard.ts`:

```ts
import { Injectable } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {}
```

Use em qualquer rota que exija login:

```ts
import { UseGuards, Get, Req } from '@nestjs/common';
import { JwtAuthGuard } from '../auth/guards/jwt-auth.guard';

@UseGuards(JwtAuthGuard)
@Get('me')
me(@Req() req) {
  return req.user; // veio do validate() da JwtStrategy
}
```

> 🏆 **Padrão de mercado:** em vez de `@Req() req` e cavar `req.user`, cria-se um **param decorator** `@CurrentUser()` pra deixar `me(@CurrentUser() user) {...}`. É um ótimo próximo exercício de Nest avançado: https://docs.nestjs.com/custom-decorators

📝 **Sua vez:** proteja a listagem/edição de usuários com o `JwtAuthGuard`.

---

## Passo 8 — Swagger (testar a API no navegador)

Em vez de ficar montando requisições no Postman/Insomnia, o **Swagger** gera uma UI interativa a partir do seu código. É o jeito mais rápido de testar o CRUD e o login enquanto desenvolve.

### 8.1 — Setup no `main.ts`

```ts
import { SwaggerModule, DocumentBuilder } from '@nestjs/swagger';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalPipes(new ValidationPipe({ /* ...do Passo 3... */ }));

  const config = new DocumentBuilder()
    .setTitle('Football API')
    .setDescription('API de estudo — usuários, auth e dados de futebol')
    .setVersion('1.0')
    .addBearerAuth()                 // habilita o cadeado pra colar o JWT na UI
    .build();

  const documentFactory = () => SwaggerModule.createDocument(app, config);
  SwaggerModule.setup('api', app, documentFactory); // UI em /api

  await app.listen(process.env.PORT ?? 3000);
}
```

Suba o app (`npm run start:dev`) e acesse **http://localhost:3000/api**. Você vê todas as rotas, pode preencher os corpos e clicar em "Execute".

> 💡 `addBearerAuth()` no `DocumentBuilder` + `@ApiBearerAuth()` nas rotas protegidas faz aparecer o botão **"Authorize"** (cadeado). Você faz login, copia o `access_token`, cola lá, e a UI passa a mandar o header `Authorization: Bearer ...` automaticamente nas rotas protegidas.

### 8.2 — Documentando DTOs e rotas

O Swagger lê seus DTOs, mas pra descrever os campos use `@ApiProperty`:

```ts
import { ApiProperty } from '@nestjs/swagger';

export class CreateUserDto {
  @ApiProperty({ example: 'andrey', minLength: 3 })
  @IsString()
  @MinLength(3)
  username: string;

  @ApiProperty({ example: 'andrey@email.com' })
  @IsEmail()
  email: string;
  // ...
}
```

E nos controllers, organize por grupos e marque o que exige token:

```ts
import { ApiTags, ApiBearerAuth } from '@nestjs/swagger';

@ApiTags('users')          // agrupa as rotas na UI
@Controller('users')
export class UserController {

  @ApiBearerAuth()         // mostra o cadeado nesta rota (exige login)
  @UseGuards(JwtAuthGuard)
  @Get()
  findAll() { /* ... */ }
}
```

> 🏆 **Nível mercado:** existe o plugin `@nestjs/swagger` no `nest-cli.json` que **infere** `@ApiProperty` automaticamente a partir dos tipos/decorators, evitando repetição. Ótima melhoria pra estudar depois: https://docs.nestjs.com/openapi/cli-plugin

📝 **Sua vez:** anote os DTOs com `@ApiProperty`, agrupe os controllers com `@ApiTags`, e teste o fluxo completo na UI: cadastrar usuário → login → copiar token → Authorize → acessar rota protegida.

> 📖 Doc: https://docs.nestjs.com/openapi/introduction

---

## Onde este guia vai além da doc oficial

A doc do NestJS é excelente, mas as recipes mostram o **mínimo pra funcionar** — escolhas que num projeto real você não faria. Esta tabela é o seu "mapa de divergências" pra quando você cruzar o guia com a doc e estranhar:

| Tema | O que a doc mostra (básico) | O que este guia faz (mercado) | Por quê |
|------|------------------------------|-------------------------------|---------|
| **JWT secret** | `jwtConstants.secret` num `.ts` (a doc até avisa "DO NOT USE THIS") | `JWT_SECRET` no `.env` via `ConfigService` + `registerAsync` | segredo nunca vai pro código/repositório |
| **Prisma** | `PrismaService` injetado direto, sem módulo | `PrismaModule` `@Global` | não reimportar Prisma em cada feature |
| **Senha** | exemplos comparam senha em **texto puro** (`user.password !== pass`) | `bcrypt.hash` no cadastro + `bcrypt.compare` no login | nunca guardar/comparar senha em texto |
| **Resposta** | retorna o `User` inteiro | `select` escondendo `password` | não vazar dado sensível |
| **Validação** | foco no fluxo, sem DTOs validados em todo lugar | DTO + `class-validator` em toda entrada + `ValidationPipe` global | validar e blindar contra campos extras |
| **Erro de login** | `UnauthorizedException()` sem mensagem | mensagem **genérica** ("credenciais inválidas") | anti-enumeração de usuários |

Resumindo: quando a doc e o guia divergirem, geralmente é porque o guia subiu o nível de **segurança/organização**. Se algo não bater e você ficar na dúvida sobre qual seguir, me pergunta.

---

## Checklist de boas práticas

Use como régua ao revisar seu código:

- [ ] Controller fino, service com a regra de negócio
- [ ] DTO pra **toda** entrada, com `class-validator`
- [ ] `ValidationPipe` global com `whitelist` + `forbidNonWhitelisted`
- [ ] Senha **hasheada** com bcrypt; nunca em texto puro
- [ ] `password` **nunca** retorna nas respostas
- [ ] Erros via exceções HTTP do Nest (`NotFoundException`, etc.), não `try/catch` montando JSON na mão
- [ ] Variáveis sensíveis (`JWT_SECRET`) no `.env`, lidas via `ConfigService`
- [ ] `.env` no `.gitignore`; `.env.example` versionado
- [ ] Mensagens de login genéricas (anti-enumeração)
- [ ] Rotas sensíveis protegidas por `JwtAuthGuard`
- [ ] Pasta gerada do Prisma (`/src/generated`) no `.gitignore`
- [ ] Swagger no ar em `/api`, com DTOs anotados e rotas protegidas com `@ApiBearerAuth`

---

## Fase 2 — o que vem depois

Quando o CRUD + auth estiverem de pé, a Fase 2 adiciona o pipeline de dados:

1. `prisma migrate dev --name add_competitions_teams_standings` com os models `Competition`, `Team`, `Standing` e a relação N:N **User ↔ Team** (times do coração).
2. `HttpModule` (`@nestjs/axios`) + um `FootballApiService` pra bater na football-data.org (header `X-Auth-Token`).
3. `@nestjs/schedule` com `@Cron('0 * * * *')` sincronizando o standings do **BSA** de hora em hora, via **upsert** (graças ao `@@unique([competitionId, teamId])`).
4. Endpoints públicos de leitura servindo a tabela já salva no seu banco.

Mas isso é problema do "você do futuro". Foco agora: **Fase 1**. 🚀

---

### Dúvidas frequentes que vão aparecer

- **"Por que injeção de dependência e não `new`?"** → testabilidade (troca por mock) e o Nest gerencia o ciclo de vida (singletons) pra você.
- **"DTO vs Entity vs model Prisma?"** → DTO = entrada da API; model Prisma = forma do banco; Entity = forma de saída (opcional). Separá-los é o que dá flexibilidade.
- **"Provider é a mesma coisa que Service?"** → Service é o tipo mais comum de Provider. Provider é qualquer coisa injetável (service, repository, factory...).
