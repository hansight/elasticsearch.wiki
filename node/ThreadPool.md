The thread pool module allows to control the thread pool type that will be used by the node in order to execute long or non CPU blocking operations. It also allows for scheduled execution of tasks.

The type of the thread pool can be controlled using `threadpool.type` setting, with the following types supported (`cached` is the default):

# cached

A cached thread pool is an unbounded thread pool that reuses previously constructed threads.

## Settings

Settings for the cached Thread Pool module should be set for within `threadpool.cached`. For example, the `keep_alive` setting should be set using `threadpool.cached.keepAlive`.

* `keep_alive`: A time based settings controlling how long an unused thread can be kept in the pool. Defaults to `60s`.
* `scheduled_size`: The number of threads that will be used to execute scheduled tasks. Defaults to `20`.

# scaling

A bounded thread pool that reuses previously created free threads.

## Settings

Settings for the scaling thread pool should be set for within `threadpool.scaling`. For example, the `keep_alive` setting should be set using `threadpool.scaling.keep_alive`.

* `min`: The minimum number of threads. Defaults to `1`.
* `max`: The maximum number of threads. Defaults to `100`.
* `keep_alive`: A time based settings controlling how long an unused thread can be kept in the pool. Defaults to `60s`.
* `scheduled_size`: The number of threads that will be used to execute scheduled tasks. Defaults to `20`.

# blocking

p. A bounded thread pool that reuses previously created free threads. Pending requests block for an available thread (different than the `scaling` one, where the request is added to a queue and does not block).

## Settings

Settings for the blocking thread pool should be set for within `threadpool.blocking`. For example, the `keep_alive` setting should be set using `threadpool.blocking.keep_alive`.

* `min`: The minimum number of threads. Defaults to `1`.
* `max`: The maximum number of threads. Defaults to `100`.
* `keep_alive`: A time based settings controlling how long an unused thread can be kept in the pool. Defaults to `60s`.
* `scheduled_size`: The number of threads that will be used to execute scheduled tasks. Defaults to `20`.
* `wait_time`: How long a request will block if there is no available thread. Defaults to `60s`.

