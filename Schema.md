# `Database Schema` 		
## users		
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `email, unique: true` <br/>
* index on `session_token, unique: true`

## `products`	
| column name | data type | details|
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `title` | string | not null, indexed |
| `description` | string | not null |
| `price` | float | not null |
| `story_title` | string |  |
| `story_body` | string |  |
| `maker_name` | string |  |
| `maker_location` | string |  |
| `maker_quote` | string |  |
| `maker_description` | string |  |
| `made_from` | string |  |
| `measurements` | string |  |
| `care` | string |  |
| `notes` | string |  |
| `item_id` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `title, unique: true`		

## `product_images`		
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `product_id` | integer | not null, foreign key |
| `image_url` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `[:product_id, author_id], unique: true`		

## reviews		
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed, foreign key |
| `product_id`| integer | not null, indexed, foreign key |
| `rating` | integer | not null |
| `title` | string | not null |
| `body` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `[:product_id, author_id], unique: true`		

## favorites		
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `product_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `[:user_id, product_id], unique: true`