Welcome to the digital-bank wiki!

digital-bank-system/
├── src/
│   ├── account/                 # Account module
│   │   ├── account.controller.ts   # Account API endpoints
│   │   ├── account.entity.ts       # Account database entity
│   │   ├── account.module.ts       # Account module definition
│   │   ├── account.service.ts      # Account business logic
│   │   └── dto/                    # DTOs for Account module
│   │       ├── create-account.dto.ts
│   │       └── update-account.dto.ts
│   ├── auth/                    # Authentication module
│   │   ├── auth.controller.ts      # Authentication API endpoints
│   │   ├── auth.module.ts          # Authentication module definition
│   │   ├── auth.service.ts         # Authentication business logic
│   │   ├── jwt.strategy.ts         # JWT strategy
│   │   ├── local.strategy.ts       # Local authentication strategy
│   │   └── dto/
│   │       ├── login.dto.ts
│   │       └── register.dto.ts
│   ├── common/                  # Common utilities and filters
│   │   ├── guards/
│   │   │   └── jwt-auth.guard.ts    # JWT guard for protected routes
│   │   ├── interceptors/
│   │   │   └── logging.interceptor.ts # Global logging
│   │   └── pipes/
│   │       └── validation.pipe.ts   # Validation pipes
│   ├── currency/                # Currency Support module
│   │   ├── currency.controller.ts   # Currency conversion API endpoints
│   │   ├── currency.module.ts       # Currency module definition
│   │   ├── currency.service.ts      # Currency conversion logic
│   │   ├── currency.entity.ts       # Currency entity (for supported currencies)
│   │   └── dto/
│   │       └── convert-currency.dto.ts # DTO for currency conversion
│   ├── database/               # Database configuration
│   │   └── database.module.ts     # Database configuration for TypeORM
│   ├── fraud-detection/         # Fraud Detection module
│   │   ├── fraud-detection.controller.ts # Fraud detection API
│   │   ├── fraud-detection.service.ts    # Fraud detection logic (AI, rules)
│   │   ├── fraud-detection.module.ts     # Fraud detection module
│   ├── notification/            # Notifications module
│   │   ├── notification.controller.ts  # Notification API
│   │   ├── notification.service.ts     # Email, SMS logic
│   │   ├── notification.module.ts      # Notification module
│   │   └── templates/                 # Email templates
│   │       └── transaction-notification.html
│   ├── transaction/             # Transaction module
│   │   ├── transaction.controller.ts # Transaction API endpoints
│   │   ├── transaction.entity.ts     # Transaction database entity
│   │   ├── transaction.module.ts     # Transaction module definition
│   │   ├── transaction.service.ts    # Transaction business logic
│   │   ├── limits.service.ts         # Transaction limit logic
│   │   └── dto/                      # DTOs for Transactions
│   │       └── create-transaction.dto.ts
│   ├── user/                    # User module
│   │   ├── user.controller.ts      # User API endpoints
│   │   ├── user.entity.ts          # User database entity
│   │   ├── user.module.ts          # User module definition
│   │   ├── user.service.ts         # User business logic
│   │   └── dto/
│   │       └── create-user.dto.ts
│   ├── app.module.ts            # Main application module
│   ├── main.ts                  # Main entry point
│   └── config/                  # Configuration
│       └── config.service.ts       # Handles environment variables and configs
├── test/                        # Unit and e2e tests
│   ├── account/
│   │   └── account.service.spec.ts  # Unit tests for account service
│   ├── auth/
│   │   └── auth.service.spec.ts     # Unit tests for auth service
│   ├── transaction/
│   │   └── transaction.service.spec.ts # Unit tests for transaction service
│   ├── currency/
│   │   └── currency.service.spec.ts  # Unit tests for currency service
│   ├── notification/
│   │   └── notification.service.spec.ts  # Unit tests for notification service
│   ├── fraud-detection/
│   │   └── fraud-detection.service.spec.ts # Unit tests for fraud detection service
│   └── e2e/
│       └── app.e2e-spec.ts          # End-to-end tests for API routes
├── dist/                        # Compiled output (after build)
├── node_modules/
├── .env                         # Environment variables
├── nest-cli.json                # Nest CLI config
├── package.json                 # NPM dependencies and scripts
├── tsconfig.json                # TypeScript configuration
└── README.md                    # Project documentation
