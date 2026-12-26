# doctrine-session-handler

```bash
composer require adt/doctrine-session-handler
```

```php
<?php

namespace App\Entity;

use ADT\DoctrineSessionHandler\SessionInterface;
use ADT\DoctrineSessionHandler\SessionTrait;
use Doctrine\ORM\Mapping as ORM;

/**
 * @ORM\Entity
 */
#[ORM\Entity]
class SessionStorage extends BaseEntity implements SessionInterface {

	use SessionTrait;

	/**
	 * @var integer
	 *
	 * @ORM\Id
	 * @ORM\Column(type="integer", nullable=false)
	 * @ORM\GeneratedValue
	 */
	#[ORM\Id]
	#[ORM\Column(nullable: false)]
	#[ORM\GeneratedValue]
	public int $id;

}
```

```neon
services:
	sessionHandler: ADT\DoctrineSessionHandler\Handler(\App\Entity\SessionStorage)

session:
	autoStart: smart
	handler: @sessionHandler
```

## Unchanged sessions are not written

`Handler` implements `SessionUpdateTimestampHandlerInterface`. With `session.lazy_write`
(PHP default) PHP calls `updateTimestamp()` instead of `write()` when a request did not change
the session, and the handler then only moves `expiresAt` - and only once it would move by at
least `refreshInterval` seconds (default 60). Most requests (AJAX, polling) therefore write
nothing; a write on every request is expensive, on a Galera cluster each one is replicated to
all nodes. A session that never stored anything gets no row at all.

The row is loaded once per request and shared by `validateId()` (strict mode), `read()` and
`write()`. An expired session is rejected by `validateId()`, so PHP gives the client a new ID.

```neon
services:
	sessionHandler: ADT\DoctrineSessionHandler\Handler(\App\Entity\SessionStorage, refreshInterval: 60)
```

## Index on `expiresAt` (required)

Cleaning up expired sessions filters by `expiresAt`, and without an index it degrades
into a full table scan over the whole (typically large) session table.

`SessionTrait` declares the index, but Doctrine reads `#[Index]` only from the entity
class and ignores it on traits. It reaches the entity through `TraitIndexListener` from
[`adt/doctrine-components`](https://github.com/AppsDevTeam/doctrine-components) (3.7.1+),
registered via its extension:

```neon
extensions:
	doctrineComponents: ADT\DoctrineComponents\DI\DoctrineComponentsExtension
```

`adt/fancyadmin` registers the listener itself when the extension is missing.

Without the listener, declare the index on your entity:

```php
#[ORM\Index(fields: ['expiresAt'])]
#[ORM\Entity]
class SessionStorage extends BaseEntity implements SessionInterface
```

An index the entity declares on the same column takes precedence over the trait's one,
whatever its name.

## Cleaning up expired sessions

PHP's inline garbage collection (`session.gc_probability`) deletes **all** expired
sessions in a single statement in the middle of a request. On a large session table
that holds locks over a wide range and on a **Galera cluster** it overflows the
write-set limit:

```
SQLSTATE[HY000]: General error: 1180 Got error 5 - 'size_exceeded_error' during COMMIT
SQLSTATE[HY000]: General error: 1205 Lock wait timeout exceeded
```

The cleanup then keeps failing, expired sessions are never removed, the table grows
without bound and session I/O saturates PHP-FPM.

Therefore: **turn off inline GC and clean up from cron in batches.**

```neon
services:
	sessionCleaner: ADT\DoctrineSessionHandler\SessionCleaner(\App\Entity\SessionStorage)
	- ADT\DoctrineSessionHandler\CleanupCommand
```

```ini
; php.ini / pool config
session.gc_probability = 0
```

```bash
# cron, e.g. every 10 minutes (silent on success, -v prints the number of deleted sessions)
php bin/console session:cleanup

# options
php bin/console session:cleanup --batch-size=5000 --sleep=0.2 -v
php bin/console session:cleanup --max-batches=10      # bounded run
```

`Handler::gc()` (inline GC) is batched too and by default deletes **at most one
batch**, so even when it does run it cannot overflow the write-set. You can tune it
via the constructor:

```neon
services:
	sessionHandler: ADT\DoctrineSessionHandler\Handler(\App\Entity\SessionStorage, gcBatchSize: 1000, gcMaxBatches: 1)
```

### Keep the session table small

Sessions are created for every visitor without a cookie (including bots), so also
consider a short `session.expiration` and avoid touching the session on requests
that do not need it — anything writing to the session (flash messages,
`storeRequest()`, CSRF tokens) creates a row.

## Tests

```
composer install
composer test
```

The tests run on in-memory SQLite. Set `DATABASE_URL` to run them on another database,
for example MySQL or MariaDB, which use their own atomic `INSERT … ON DUPLICATE KEY UPDATE`
when a session is created, or PostgreSQL (`pgsql://…`), which cannot store NUL bytes in a text
column:

```
DATABASE_URL='mysql://root:secret@127.0.0.1/session_test?serverVersion=8.0' composer test
```

Point it at a throwaway database only: each test drops and recreates the schema, so the
`session_storage` table in it is deleted.
