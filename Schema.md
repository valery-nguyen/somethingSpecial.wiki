# `Database Schema` 		
## users		
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `fname` | string | |
| `lname` | string | |
| `street` | string | |
| `zip` | string | |
| `city` | string | |
| `state` | string | |
| `phone` | string | |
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
| `story_title` | string | not null |
| `story_body` | text | not null |
| `maker_name` | string |  |
| `maker_location` | string |  |
| `maker_quote` | string |  |
| `maker_description` | text |  |
| `made_from` | string |  |
| `measurements` | string |  |
| `care` | string |  |
| `notes` | text |  |
| `item_id` | string | not null |
| `made_in` | string |  |

* index on `title, unique: true`		

## `product_images`		
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `product_id` | integer | not null, indexed, foreign key |
| `image_url` | string | not null, indexed |

* index on `[:product_id, : image_url], unique: true`

## `cart_items`		
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `product_id` | integer | not null, indexed, foreign key |
| `quantity` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `[:user_id, : product_id], unique: true`

## `categories`		
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `product_id` | integer | not null, indexed, foreign key |

* index on `[:name, : product_id], unique: true`	

## reviews		
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `product_id`| integer | not null, indexed, foreign key |
| `rating` | integer | not null |
| `headline` | string | not null |
| `comment` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `[:user_id, :product_id], unique: true`		

## wishes		
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `product_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `[:user_id, product_id], unique: true`