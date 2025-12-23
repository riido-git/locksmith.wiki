# Locksmith Wiki

Welcome to the Locksmith wiki! This documentation provides in-depth guides for using the distributed locking features.

## Quick Links

- [Auto-Renew Lease Time](Auto-Renew-Lease-Time) - Automatic lock extension for long-running tasks

## Getting Started

See the [README](https://github.com/riido-git/locksmith#readme) for installation and basic usage.

## Features

- **[@DistributedLock Annotation](https://github.com/riido-git/locksmith#distributedlock)** - Simple annotation-based locking
- **[SpEL Support](https://github.com/riido-git/locksmith#dynamic-keys-with-spel)** - Dynamic lock keys using Spring Expression Language
- **[Read/Write Locks](https://github.com/riido-git/locksmith#readwrite-locks)** - Concurrent reads with exclusive writes
- **[Auto-Renew](Auto-Renew-Lease-Time)** - Automatic lease extension for unpredictable workloads
- **[Lease Timeout Detection](https://github.com/riido-git/locksmith#lease-timeout-detection)** - Catch methods that exceed lock duration
- **[Custom Skip Handlers](https://github.com/riido-git/locksmith#custom-skip-handlers)** - Advanced lock failure handling
