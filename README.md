# @dataui/crud-typeorm SQL Injection Bypass Verification

This directory contains a self-contained verification for the `sort.field`
SQL injection check in `@dataui/crud-typeorm`.

The script uses the real `TypeOrmCrudService` exported by the installed
`@dataui/crud-typeorm` dependency, a real TypeORM repository, and a local
in-memory `sql.js` database. It does not need any external database service.

## What It Verifies

The vulnerable package stores SQL injection detection regexes on the service
instance:

```js
this.sqlInjectionRegEx = [
  /(%27)|(\')|(--)|(%23)|(#)/gi,
  /((%3D)|(=))[^\n]*((%27)|(\')|(--)|(%3B)|(;))/gi,
  /w*((%27)|(\'))((%6F)|o|(%4F))((%72)|r|(%52))/gi,
  /((%27)|(\'))union/gi,
];
```

Those regexes use the global `g` flag and are reused with `.test()`.
When a request is blocked, `.test()` leaves `lastIndex` advanced. In a reused
service instance, the next request may be checked from that old index and a
shorter malicious sort field can bypass the first blacklist rule.

The script demonstrates:

1. A normal sort field generates a normal `ORDER BY`.
2. A direct `User.id--` sort field is blocked.
3. A longer blocked sort field poisons the regex `lastIndex`.
4. The same `User.id--` payload then bypasses `checkSqlInjection()`.
5. The bypassed value reaches a real TypeORM `ORDER BY` clause.

## Run

```bash
npm install
npm run verify
```

Expected result:

```txt
Loaded @dataui/crud-typeorm from: ./node_modules/@dataui/crud-typeorm
VERIFIED: @dataui/crud-typeorm accepts the injected ORDER BY after the global RegExp state bypass.
```

## Notes

This is a local verification environment only. The payload is intentionally
minimal and uses a SQL comment marker in `ORDER BY` to prove that the sort key
can alter SQL structure after the regex-state bypass.

In a real application, exploitability depends on the host application exposing
CRUD sorting to untrusted users and not enforcing a whitelist of allowed entity
columns for `sort.field`.

The correct fix is to whitelist sortable entity columns and avoid stateful
global regex checks for security validation.
