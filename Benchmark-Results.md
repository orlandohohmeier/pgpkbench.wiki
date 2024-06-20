## `INSERT_COUNT=100000 SELECT_COUNT=5000 poetry run pytest --benchmark-autosave --benchmark-histogram --benchmark-min-rounds 100`

```
platform darwin -- Python 3.10.14, pytest-8.2.2, pluggy-1.5.0
benchmark: 4.0.0 (defaults: timer=time.perf_counter disable_gc=False min_rounds=100 min_time=0.000005 max_time=1.0 calibration_precision=10 warmup=False warmup_iterations=100000)
configfile: pyproject.toml
plugins: docker-tools-3.1.3, asyncio-0.23.7, benchmark-4.0.0
asyncio: mode=strict
collected 12 items
```
![benchmark overview](https://github.com/orlandohohmeier/pgpkbench/assets/647035/0a95894d-a410-4753-9131-c3b795bce1f5)

| Insert | Relation | Select |
|---|---|---|
| ![benchmark_20240619_091028-insert](https://github.com/orlandohohmeier/pgpkbench/assets/647035/3993dc9f-b236-4126-9e92-a7d80e620097) | ![benchmark_20240619_091028-relation](https://github.com/orlandohohmeier/pgpkbench/assets/647035/6ddaccb5-dbc9-4fe2-aeaf-a5e48e64deca) | ![benchmark_20240619_091028-select](https://github.com/orlandohohmeier/pgpkbench/assets/647035/6c553dea-a620-43f5-a950-51eca9bae8f9) |


