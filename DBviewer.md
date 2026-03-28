erDiagram
    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : assigned_to
    USERS ||--o{ SYSTEM_LOGS : generates
    USERS ||--o{ STOCK_IMPORTS : processes
    USERS ||--o{ SALES : processes
    CATEGORIES ||--o{ PRODUCTS : categorizes
    SUPPLIERS ||--o{ PRODUCTS : supplies
    SUPPLIERS ||--o{ STOCK_IMPORTS : provides
    PRODUCTS ||--o{ STOCK_IMPORTS : receives
    PRODUCTS ||--o{ SALE_ITEMS : included_in
    CUSTOMERS ||--o{ SALES : makes
    SALES ||--|{ SALE_ITEMS : contains

    ROLES {
        int id PK
        varchar name
    }
    USERS {
        int id PK
        varchar username
        varchar password_hash
        timestamp created_at
    }
    USER_ROLES {
        int user_id PK, FK
        int role_id PK, FK
    }
    CATEGORIES {
        int id PK
        varchar name
        varchar description
    }
    SUPPLIERS {
        int id PK
        varchar name
        varchar phone
        varchar email
    }
    PRODUCTS {
        int id PK
        varchar product_code
        varchar name
        int category_id FK
        int supplier_id FK
        decimal price
        int stock_qty
        int low_stock_threshold
        varchar image_url
    }
    STOCK_IMPORTS {
        int id PK
        int product_id FK
        int supplier_id FK
        int user_id FK
        int qty_added
        timestamp import_date
    }
    CUSTOMERS {
        int id PK
        varchar name
        varchar phone
    }
    SALES {
        int id PK
        varchar receipt_no
        int cashier_id FK
        int customer_id FK
        decimal total_amount
        varchar payment_method
        timestamp created_at
    }
    SALE_ITEMS {
        int id PK
        int sale_id FK
        int product_id FK
        int qty
        decimal unit_price
        decimal subtotal
    }
    SYSTEM_LOGS {
        int id PK
        int user_id FK
        varchar action
        timestamp timestamp
    }
