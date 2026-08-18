# observe


```
lokiadmin
lokisupersecretpassword
```


``` 
docker compose exec \
  -e SENTRY_POSTGRES_HOST=db \
  -e SENTRY_POSTGRES_PORT=5432 \
  -e SENTRY_DB_USER=sentry \
  -e SENTRY_DB_PASSWORD=sentrypassword \
  -e SENTRY_DB_NAME=sentry \
  sentry sentry upgrade
```