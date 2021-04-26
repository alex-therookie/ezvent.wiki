## Users
| Name    | Data-type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| username      | varchar   | not null, unique              |
| emailAddress       | varchar   | not null, unique              |
| hashedPassword | varchar   | not null              |

## Events
| Name              | Data-type     | Details            |
|-------------------|---------------|--------------------|
| id                | integer    | not null, primary key |
| title             | varchar    | not null, unique      |
| description       | varchar    | not null              |
| date              | datetime   | not null              |
| location   | varchar    | not null      |
| photoUrl             | varchar    |  
| userId              | integer   | not null, foreign key |
| categoriesId              | integer   | not null, foreign key |

## Categories
| Name              | Data-type     | Details            |
|-------------------|---------------|--------------------|
| id                | integer    | not null, primary key |
| name             | varchar    | not null, unique      |

## Favorites
| Name              | Data-type     | Details            |
|-------------------|---------------|--------------------|
| id                | integer    | not null, primary key |
| userId             | integer | not null       |
| eventId             | integer | not null     |

## Registrations
| Name              | Data-type     | Details            |
|-------------------|---------------|--------------------|
| id                | integer    | not null, primary key |
| userId             | integer | not null       |
| eventId             | integer | not null     |
