This page contains all the routes available to regular users without authentication.

### Mods
| Method | Route                          | Returns                                                                                                             |
|--------|--------------------------------|---------------------------------------------------------------------------------------------------------------------|
| GET    | /api/v1/mods                   | `200 OK` - All the registered mods, paginated.                                                                      |
| GET    | /api/v1/mods/recent_releases   | `200 OK` - The 10 most recently released mods                                                                       |
| GET    | /api/v1/mods/popular           | `200 OK` - The 10 most downloaded mods                                                                              |
| GET    | /api/v1/mods/<mod_id>          | `200 OK` - Information about the mod <br> `404 NOT FOUND` - The given `mod_id` does not correspond to any known mod |
| GET    | /api/v1/mods/<mod_id>/download | `200 OK` - Download for the mod <br> `404 NOT FOUND` - The given `mod_id` does not correspond to any known mod      |
| GET    | /api/v1/mods/<mod_id>/reviews  | `200 OK` - Reviews for the mod <br> `404 NOT FOUND` - The given `mod_id` does not correspond to any known mod       |
| GET    | /api/v1/mods/<mod_id>/authors  | `200 OK` - Author(s) of the mod <br> `404 NOT FOUND` - The given `mod_id` does not correspond to any known mod      |

### Users
| Method | Route                             | Returns                                                                                                                |
|--------|-----------------------------------|------------------------------------------------------------------------------------------------------------------------|
| GET    | /api/v1/users                     | `200 OK` - All registered users, paginated.                                                                            |
| GET    | /api/v1/users/<user_id>           | `200 OK` - Information about the user <br> `404 NOT FOUND` - The given `user_id` does not correspond to any known mod  |
| GET    | /api/v1/users/<user_id>/favorites | `200 OK` - All of the user's favorites <br> `404 NOT FOUND` - The given `user_id` does not correspond to any known mod |
| GET    | /api/v1/users/<user_id>/mods      | `200 OK` - All of the user's mods <br> `404 NOT FOUND` - The given `user_id` does not correspond to any known mod      |
| GET    | /api/v1/users/<user_id>/reviews   | `200 OK` - All of the user's reviews <br> `404 NOT FOUND` - The given `user_id` does not correspond to any known mod   |