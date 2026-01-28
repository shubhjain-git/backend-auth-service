# backend-auth-service
Restore packages:
dotnet restore

Make sure SQL Server LocalDB is available:
dotnet ef database update

dotnet run --project AuthService

App will start at:
http://localhost:5267

API endpts:
POST /api/auth/signup 
(Input format:
{
  "email": "user@greenmart.com",
  "password": "Password@123"
}
)
POST /api/auth/login