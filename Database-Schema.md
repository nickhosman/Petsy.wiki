# Database Schema

## `users`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| username    | string    | not null,             |
| email       | string    | not null, unique      |
| first_name  | string    | not null,             |
| last_name   | string    | not null,             |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

## `categories`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |

## `tags`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |

## `products`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| description | string    | not null              |
| price       | decimal   | not null              |
| seller_id   | integer   | not null, foreign key |
| category_id | integer   | not null, foreign key |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* 'seller_id' references 'users' table
* 'category_id' references 'categories' table

## `producttags`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| product_id  | integer   | not null, foreign key |
| tag_id | integer   | not null, foreign key |

* 'product_id' references 'products' table
* 'tag_id' references 'tags' table

## `reviews`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| product_id  | integer   | not null, foreign key |
| user_id     | integer   | not null, foreign key |
| stars       | integer   | not null              |
| details     | string    | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* 'product_id' references 'products' table
* 'user_id' references 'user' table

## `userfavoriteproducts`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| product_id  | integer   | not null, foreign key |

* 'user_id' references 'users' table
* 'product_id' references 'products' table

## `productimages`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| product_id  | integer   | not null, foreign key |
| preview     | boolean   | not null              |
| image_url   | string    | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

* 'product_id' references 'products' table

## Visualization
![db schema](https://github.com/nickhosman/Petsy/assets/116920331/982debd7-4749-4f95-b471-46cfdace3897)
