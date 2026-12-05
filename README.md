# SBeCom Monolith (v1)

The single-deployable original of the SBeCom e-commerce platform — carts, orders, products and users in one
Spring Boot application. Kept as the **baseline** for the microservices rewrite that followed.

## Why this repository exists

Most portfolios show the finished architecture and skip the reasoning. This is the "before":

| v1 — this repository | v2 — [microservices](https://github.com/badeapaul3/BP3-003_SBeCom_Microservices_EDA_v2) |
| :--- | :--- |
| One application, one deploy | 7 services with separate data ownership |
| Direct method calls between modules | Kafka for order flow |
| Local `application.yml` per environment | Spring Cloud Config server |
| Single process to observe | Prometheus, Loki, Zipkin, Grafana |

The migration was driven by concrete pressure rather than fashion: independent scaling of the order path,
independent deployment of the catalogue, and a need to observe services separately.

## Modules

| Controller | Base path | Responsibility |
| :--- | :--- | :--- |
| `ProductController` | `/api/products` | Catalogue |
| `CartController` | `/api/cart` | Cart lifecycle |
| `OrderController` | `/api/orders` | Checkout and orders |
| `UserController` | — | Account handling |

## Running it

```bash
docker compose up -d        # PostgreSQL
./mvnw spring-boot:run
```

## Known limitations

- No automated tests.
- Configuration is local and development-only; the database password is a local default.
- This code is frozen by design — it is a historical baseline, not a maintained application.

## License

MIT — see [LICENSE](./LICENSE).
