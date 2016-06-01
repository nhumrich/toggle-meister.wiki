# Public Endpoints
These are endpoints accessible by anyone and everyone. Should be fast, scalable, and visible.
All examples use syntax for [HTTPie](https://github.com/jkbrzt/httpie)

## Get toggles
This is the api to get the state of toggles for a given user. This is the api other services/UIs would use to get the state of toggles they care about.
### Request

| | |
|-----------|------|
| **Method**| `GET`|
| **Path**| `/api/envs/{env-name}/toggles`|

# Private Endpoints
These are endpoints only used by internal users (employees). They dont need to be performant, but they shouldn't affect performance of public endpoints. These can also be on a different port for security.
