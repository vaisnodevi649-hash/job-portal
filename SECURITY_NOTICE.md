# Security notice

The source ZIP supplied for review contained local `.env` files with populated credential fields.
Those files have been excluded from this distribution. Configure fresh local `.env` files from
the supplied `.env.example` templates before running the application.

If the values in the uploaded archive were real credentials, rotate them:
- Groq API key
- MongoDB connection credentials
- JWT signing secret
- Cloudinary API key and secret

Do not commit `.env` files or share them in project ZIPs. The final archive intentionally excludes
`.env`, `node_modules`, Python virtual environments, `.git`, bytecode and cache folders.
