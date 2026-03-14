### Mockup
https://www.figma.com/design/j7SP6MoafOjVzuCaxhjGrH/Untitled?node-id=0-1&t=Kde6ABBqawhvQmc8-1

### esquema base de datos SQL/usuarios
[Marketplace.drawio.pdf](https://github.com/user-attachments/files/25806273/Marketplace.drawio.pdf)

### Esquema base de datos MONGODB/productos
[Esquema de la Base de Datos en MongoDB.pdf](https://github.com/user-attachments/files/25806849/Esquema.de.la.Base.de.Datos.en.MongoDB.pdf)
[esquemamongo.pdf](https://github.com/user-attachments/files/25806851/esquemamongo.pdf)

### Arquitectura
[Propuesta_chazapp.pdf](https://github.com/user-attachments/files/25988468/Propuesta_chazapp.pdf)
marketplace-app/

├── frontend/

│   ├── public/

│   ├── src/

│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── store/
│   │   ├── routes/
│   │   └── utils/
│   └── package.json
│
├── backend/
│   ├── src/
│   │
│   │   ├── domain/
│   │   │   ├── user/
│   │   │   │   ├── User.ts
│   │   │   │   ├── UserRepository.ts
│   │   │   │   └── valueObjects/
│   │   │   │
│   │   │   ├── product/
│   │   │   │   ├── Product.ts
│   │   │   │   ├── ProductRepository.ts
│   │   │   │   └── valueObjects/
│   │   │   │
│   │   │   ├── business/
│   │   │   │   ├── Business.ts
│   │   │   │   └── BusinessRepository.ts
│   │   │   │
│   │   │   └── transaction/
│   │   │       ├── Transaction.ts
│   │   │       └── TransactionRepository.ts
│   │   │
│   │   ├── application/
│   │   │   ├── user/
│   │   │   │   ├── RegisterUser.ts
│   │   │   │   └── LoginUser.ts
│   │   │   │
│   │   │   ├── product/
│   │   │   │   ├── CreateProduct.ts
│   │   │   │   ├── UpdateProduct.ts
│   │   │   │   └── ListProducts.ts
│   │   │   │
│   │   │   ├── business/
│   │   │   │   ├── CreateBusiness.ts
│   │   │   │   └── ListBusinesses.ts
│   │   │   │
│   │   │   └── transaction/
│   │   │       ├── CreateTransaction.ts
│   │   │       └── ListTransactions.ts
│   │   │
│   │   ├── infrastructure/
│   │   │   ├── database/
│   │   │   │   ├── connection.ts
│   │   │   │   └── repositories/
│   │   │   │       ├── UserRepositoryImpl.ts
│   │   │   │       ├── ProductRepositoryImpl.ts
│   │   │   │       └── BusinessRepositoryImpl.ts
│   │   │   │
│   │   │   ├── http/
│   │   │   │   ├── controllers/
│   │   │   │   │   ├── UserController.ts
│   │   │   │   │   ├── ProductController.ts
│   │   │   │   │   └── BusinessController.ts
│   │   │   │   │
│   │   │   │   ├── routes/
│   │   │   │   │   ├── userRoutes.ts
│   │   │   │   │   ├── productRoutes.ts
│   │   │   │   │   └── businessRoutes.ts
│   │   │   │   │
│   │   │   │   └── server.ts
│   │   │   │
│   │   │   ├── auth/
│   │   │   │   └── jwtService.ts
│   │   │   │
│   │   │   └── storage/
│   │   │       └── imageStorage.ts
│   │   │
│   │   ├── shared/
│   │   │   ├── errors/
│   │   │   ├── utils/
│   │   │   └── types/
│   │   │
│   │   └── main.ts
│   │
│   └── package.json
│
├── docker/
│   ├── Dockerfile.backend
│   └── Dockerfile.frontend
│
├── docker-compose.yml
├── README.md
└── .gitignore