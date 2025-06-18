CREATE TABLE users (
    id_user SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    last_name TEXT,
    email TEXT UNIQUE NOT NULL,
    phone TEXT,
    password_hash TEXT NOT NULL,
    jwt_token TEXT,
    status TEXT CHECK (status IN ('register', 'pending', 'active', 'inactive')) DEFAULT 'register',
    role_id INTEGER REFERENCES roles(id_role),
    organization_id INTEGER REFERENCES organization(id_organization),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);


CREATE TABLE face_emb (
    u_id_user INTEGER PRIMARY KEY REFERENCES users(id_user),
    emb_data JSONB,
    cap_type TEXT
);
