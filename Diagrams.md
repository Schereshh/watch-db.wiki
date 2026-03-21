## System Context Diagram
<img width="261" height="281" alt="System Context Diagram" src="https://github.com/user-attachments/assets/67114f0f-3506-46b6-a4e1-038f2a90f1e8" />


## ER Diagram

```mermaid

erDiagram
    users {
        uuid id PK
        text email UK
        text username UK
        text avatar_url
        boolean is_public
        timestamp created_at
        timestamp updated_at
    }

    watched {
        uuid id PK
        uuid user_id FK
        int tmdb_movie_id
        int rating "1-5 stars"
        date watched_at "optional"
        timestamp logged_at
    }

    watchlist {
        uuid id PK
        uuid user_id FK
        int tmdb_movie_id
        timestamp added_at
    }

    follows {
        uuid id PK
        uuid follower_id FK
        uuid following_id FK
        timestamp created_at
    }

    activity {
        uuid id PK
        uuid user_id FK
        text type "watched, rated, watchlisted"
        int tmdb_movie_id
        jsonb metadata "rating, list name, etc"
        timestamp created_at
    }

    reactions {
        uuid id PK
        uuid user_id FK
        uuid activity_id FK
        text type "like, fire, heart, etc"
        timestamp created_at
    }

    lists {
        uuid id PK
        uuid user_id FK
        text name
        text description
        boolean is_public
        timestamp created_at
        timestamp updated_at
    }

    list_items {
        uuid id PK
        uuid list_id FK
        int tmdb_movie_id
        int position "ordering"
        timestamp added_at
    }

    users ||--o{ watched : "logs"
    users ||--o{ watchlist : "saves"
    users ||--o{ follows : "follower"
    users ||--o{ follows : "following"
    users ||--o{ activity : "generates"
    users ||--o{ reactions : "reacts"
    users ||--o{ lists : "creates"
    activity ||--o{ reactions : "receives"
    lists ||--o{ list_items : "contains"

```