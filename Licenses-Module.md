# Módulo Licenses

Esse módulo se encarrega de gerenciar os módulos SaaS que existem no sistema, tão quanto as licensas que os eventos possúem para esses módulos. Vale ressaltar que o módulo em si se chama Licenses, mas o endpoint principal dele é /api/modules. O motivo disso é, infelizmente, para não termos a confusão entre os nossos Modules e os Modules do NestJS, tanto na questão de import, quanto na questão de arquivo (e.g. modules.module.ts).

## Modules

- [x] `POST /api/modules`
Esse método cria um novo módulo
```
{
  name: string // nome do modulo
  description: string // descrição do que esse módulo faz
}
```

Regras de Negocio:
- [ ] Quando implementarmos RBAC: Essa função deve ser limitada à administradores

<hr>

- [x] `GET /api/modules{?event=uuid}`
Esse método retorna todas as licensas filtradas pelos query parameters

Regras de Negocio:
- [ ] Quando implementarmos RBAC: O administrador não é afetado por nenhuma das seguintes limitações
- [ ] Quando implementarmos os módulos Identity, Event: O usúario só pode filtrar por eventos que são seus
- [ ] Quando implementarmos os módulos Identity, Event: O usúario pode ver todos os módulos se não filtrar por evento, porém só são expostos à ele as licensas de Eventos em qual ele é o dono

<hr>

- [x] `GET /api/modules/:name`
Esse método retorna todas as licensas de certo módulo

Regras de Negocio:
- [ ] Quando implementarmos RBAC: Essa função deve estar limitada à Administradores

<hr>

- [x] `PATCH /api/modules/:name`
Esse método atualiza as informações de certo módulo

Regras de Negocio:
- [ ] Quando implementarmos RBAC: Essa função deve estar limitada à Administradores

<hr>

- [x] `GET /api/modules/:name`
Esse método retorna todas as licensas de certo módulo

Regras de Negocio:
- [ ] Quando implementarmos RBAC: Essa função deve estar limitada à Administradores

<hr>

- [x] `DELETE /api/modules{?event=uuid}`
Esse método deleta licensas de certo evento

Regras de Negocio:
- [x] `DELETE /api/licenses` sem nenhuma query retorna Bad Request, inclusive para o Administrador
- [ ] É obrigatorio preencher o campo event na query
- [ ] Quando implementarmos o módulo Event: O campo event enviado pelo usúario precisa ser um evento que existe
- [ ] Quando implementarmos os módulos Identity, Event: O Usúario que enviou a requisição precisa ser dono do evento enviado (exceto se for Administrador)