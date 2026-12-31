# NestJS Microservices: TCP Transport

এই গাইডে `order-service` একটি request পেলে **TCP** দিয়ে `auth-service`-কে জিজ্ঞেস করবে user-টি আছে কিনা।

### যা শিখবো
- TCP Transport
- `ClientProxy` ও `ClientsModule`
- `@MessagePattern()` ও `@Payload()`
- `send()` দিয়ে request-response
- এক service থেকে আরেক service-এ user যাচাই

---

## ১. পুরো ব্যাপারটা এক নজরে

```text
Browser ──HTTP──> order-service (:5003) ──TCP──> auth-service (:5005)
```

| শব্দ | সহজ অর্থ |
|---|---|
| `@MessagePattern()` | কোন message এলে কোন function চলবে |
| `@Payload()` | message-এর সাথে আসা data |
| `ClientProxy` | অন্য microservice-এ message পাঠানোর মাধ্যম |
| `send()` | message পাঠিয়ে **উত্তরের অপেক্ষা** করে |
| `emit()` | শুধু জানিয়ে দেয়, উত্তর চায় না (এই গাইডে ব্যবহার হয়নি) |
| `RpcException` | microservice থেকে error পাঠানোর উপায় |

---

## ২. Setup

আগে Nx monorepo তৈরি করে `auth-service` ও `order-service` নামে দুটি app বানাও।
👉 [Nx Monorepo Setup](https://github.com/Omarmdwasimuddin/Nx-Monorepo-Setup)

তারপর:

```bash
npm i @nestjs/microservices@^11
```

---

## ৩. Auth Service

### `auth-service/src/main.ts`

```ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app/app.module';
import { Transport, MicroserviceOptions } from '@nestjs/microservices';

async function bootstrap() {
  const app = await NestFactory.createMicroservice<MicroserviceOptions>(AppModule, {
    transport: Transport.TCP,
    options: {
      host: '127.0.0.1',
      port: 5005,
    },
  });
  await app.listen();

  console.log('Auth microservice is listening on port 5005');
}

bootstrap();
```

এটি HTTP server নয়, তাই browser থেকে সরাসরি call করা যায় না।

### `auth-service/src/app/app.controller.ts`

```ts
import { Controller } from '@nestjs/common';
import { AppService } from './app.service';
import { MessagePattern, Payload, RpcException } from '@nestjs/microservices';

@Controller()
export class AppController {
  constructor(private readonly appService: AppService) {}

  @MessagePattern({ cmd: 'validate_user' })
  handleUserValidation(@Payload() data: any) {
    console.log('Auth service received data: ', data);

    if (data.userId === 1) {
      return { status: 'success', user: { id: 1, name: 'Wasim' } };
    }
    throw new RpcException('User not found!');
  }
}
```

---

## ৪. Order Service

### `order-service/src/app/app.module.ts`

```ts
import { Module } from '@nestjs/common';
import { AppController } from './app.controller';
import { AppService } from './app.service';
import { Transport, ClientsModule } from '@nestjs/microservices';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'AUTH_SERVICE',
        transport: Transport.TCP,
        options: {
          host: '127.0.0.1',
          port: 5005,
        },
      },
    ]),
  ],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

### `order-service/src/app/app.controller.ts`

```ts
import {
  Controller,
  Get,
  Inject,
  Param,
  ServiceUnavailableException,
} from '@nestjs/common';
import { ClientProxy } from '@nestjs/microservices';
import { firstValueFrom, timeout } from 'rxjs';

@Controller('orders')
export class AppController {
  constructor(
    @Inject('AUTH_SERVICE') private readonly authService: ClientProxy,
  ) {}

  @Get(':id')
  async createOrder(@Param('id') userId: string) {
    const pattern = { cmd: 'validate_user' };
    const payload = { userId: Number(userId) };

    try {
      const authResponse = await firstValueFrom(
        this.authService.send(pattern, payload).pipe(timeout(3000)),
      );

      return {
        message: 'User validated successfully!',
        user: authResponse.user,
      };
    } catch (error: any) {
      // auth-service নিজে RpcException পাঠিয়েছে
      if (error?.status === 'error') {
        return {
          message: 'User validation failed!',
          error: error.message,
        };
      }
      // service বন্ধ বা সময়মতো উত্তর দেয়নি
      throw new ServiceUnavailableException('Auth service unavailable');
    }
  }
}
```

> ⚠️ **কেন `try/catch`?** Auth service `RpcException` throw করলে সেটি সাধারণ response হিসেবে আসে না, `firstValueFrom` **error throw** করে। `try/catch` না থাকলে client পাবে `500 Internal server error`।

### `order-service/src/main.ts`

```ts
import { Logger } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app/app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  const globalPrefix = 'api';
  app.setGlobalPrefix(globalPrefix);
  const port = process.env.PORT || 5003;
  await app.listen(port);
  Logger.log(
    `🚀 Application is running on: http://localhost:${port}/${globalPrefix}`,
  );
}

bootstrap();
```

---

## ৫. Run করা

```bash
npx nx serve auth-service
```

আরেকটি terminal-এ:

```bash
npx nx serve order-service
```

<img width="1543" height="340" alt="Services running" src="https://github.com/user-attachments/assets/b05ce1a4-9490-42f8-8ade-a48af27072a8" />

---

## ৬. Test

| URL | কী আসবে |
|---|---|
| `http://localhost:5003/api/orders/1` | `User validated successfully!` |
| `http://localhost:5003/api/orders/2` | `User validation failed!` |
| Auth service বন্ধ করে `/orders/1` | `503 Auth service unavailable` |

<img width="396" height="207" alt="orders/1 response" src="https://github.com/user-attachments/assets/9bcf3739-e8f2-4774-8fe1-ddc0018583fe" />

<img width="1544" height="182" alt="Terminal log" src="https://github.com/user-attachments/assets/f837ae73-fffe-487c-b2c9-dd703e66f1c2" />

---

## ৭. সমস্যা হলে

| সমস্যা | কী দেখবে |
|---|---|
| `503` | `auth-service` চালু আছে কিনা, দুই দিকের port `5005` কিনা |
| Port in use | আগের process বন্ধ করো |
| `no matching message handler` | দুই দিকের `{ cmd: 'validate_user' }` হুবহু এক কিনা |

---

## ৮. আরও ভালো করতে

- `host` ও `port` environment variable থেকে নাও। Docker-এ আলাদা container হলে `127.0.0.1` কাজ করবে না।
- `data: any`-র বদলে **DTO** ও validation ব্যবহার করো।
- User না পেলে `200`-এর বদলে `404` বা `401` দেওয়া বেশি সঠিক।
