# trade-service

Core trade entry and management

## Metadata
| Field | Value |
|-------|-------|
| Team  | trading-core |
| Stack | Java 21 / Spring Boot |
| Port  | 8090 |

## Running locally

```bash
docker build -t trade-service .
docker run -p 8090:8090 trade-service
```

Health: <http://localhost:8090/actuator/health/live>
