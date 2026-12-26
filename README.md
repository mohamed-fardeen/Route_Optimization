# Route Optimizer

A delivery-planning MVP that takes a set of addresses and returns an ordered route. The backend separates address geocoding, distance estimation, and stop ordering so each step can be tested independently.

- [Backend setup and API documentation](./route-optimizer-backend/README.md)
- [Implementation index](./PROJECT_INDEX.md)
- [FastAPI application and routing code](./route-optimizer-backend/app/)
- [Backend tests](./route-optimizer-backend/tests/)
- [Frontend](./frontend/)

The implementation documents Nominatim geocoding, Haversine distance estimates, and nearest-neighbor routing with OR-Tools integration. The backend guide covers development setup and CSV workflows.
