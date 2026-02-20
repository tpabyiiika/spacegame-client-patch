# Cloud API Contract

Client config file: `Assets/Resources/backend_config.json`

```json
{
  "Enabled": true,
  "BaseUrl": "https://your-backend.example.com/api",
  "ApiKey": "optional-api-key",
  "AdminKey": "optional-admin-key",
  "AdminUsers": "owner1,owner2",
  "TimeoutSec": 8
}
```

## Endpoints

1. `GET /progress/{username}`
- Response: JSON object compatible with `ProfileProgressData`.

2. `PUT /progress/{username}`
- Request body: JSON object compatible with `ProfileProgressData`.
- Response: `200 OK` (body optional).

3. `GET /admin/users?limit=50&q=abc` (admin)
- Header: `x-admin-key`
- Response: `{ users: [...] }`

4. `POST /admin/grant-coins` (admin)
- Header: `x-admin-key`
- Body: `{ \"username\": \"player1\", \"delta\": 500 }`

5. `POST /admin/reset-user` (admin)
- Header: `x-admin-key`
- Body: `{ \"username\": \"player1\" }`

6. `POST /admin/delete-user` (admin)
- Header: `x-admin-key`
- Body: `{ \"username\": \"player1\" }`

7. `POST /admin/ban-user` (admin)
- Header: `x-admin-key`
- Body: `{ \"username\": \"player1\", \"banned\": true, \"reason\": \"text\" }`

## Payload (`ProfileProgressData`)

```json
{
  "MetaCoins": 1200,
  "CoreHealthLevel": 2,
  "TowerDamageLevel": 3,
  "TowerFireRateLevel": 1,
  "RepairPowerLevel": 2,
  "BestEasy": 15000,
  "BestNormal": 9800,
  "BestHard": 6200,
  "UpdatedUtc": "2026-02-20T21:00:00.0000000Z"
}
```

## Auth header

If `ApiKey` is configured, client sends:

`x-api-key: <ApiKey>`

For admin endpoints:

`x-admin-key: <AdminKey>`
