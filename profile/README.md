# Laravel Kafka

Use Kafka producers and consumers in your Laravel apps with ease. Laravel Kafka gives you a fluent API for publishing messages, consuming topics, adding middlewares and testing it all without a running broker.

The same API is available in PHP, Go and Rust. If you know one, you already know the others.

## Packages

| Package | Language | Install | Docs |
|---|---|---|---|
| [php](https://github.com/laravel-kafka/php) | PHP 8.1+ with ext-rdkafka, Laravel 9+ | `composer require mateusjunges/laravel-kafka` | [laravelkafka.com/docs](https://laravelkafka.com/docs) |
| [go](https://github.com/laravel-kafka/go) | Go 1.27+ with cgo, Laravel for Go 0.2+ | `go get go.laravelkafka.com` | [laravelkafka.com/docs/go](https://laravelkafka.com/docs/go) |
| [rust](https://github.com/laravel-kafka/rust) | Rust 1.99+, Laravel for Rust 0.1.2+ | Coming soon | Coming soon |

## Supporting packages

The PHP package uses these forks for Avro messages and the Confluent Schema Registry:

- [avro-serde-php](https://github.com/laravel-kafka/avro-serde-php), Avro serialization and deserialization for PHP.
- [schema-registry-php-client](https://github.com/laravel-kafka/schema-registry-php-client), an API client for the Confluent Schema Registry.

## Contributing

Found a bug or have an idea? Open an issue or a pull request on the repository of the package you are using. Questions about the PHP package can also go to its [discussions](https://github.com/laravel-kafka/php/discussions).

## Sponsors

Laravel Kafka is free and MIT licensed. If it helps your team, consider [sponsoring its development](https://github.com/sponsors/mateusjunges).
