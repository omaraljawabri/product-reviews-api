# ⭐ Product Reviews API

This project is a product reviews API created to learn more about NoSQL databases like MongoDB and their interaction with Spring. Cloudinary was also used to understand more about image storage services.

## 📋 Requirements 
    Docker installed and running on your local machine
    Or
    JDK 21, Maven 3.9.x, MongoDB and PostgreSQL installed on your local machine

  If you're not sure wheter JDK 21 and Maven 3.9.x are installed, run the following commands in your terminal:
  
    $ java --version
  
    $ mvn --version

## ⚙️ Starting the application

If you're using Docker, follow the instructions below to start the application:
    
    1. Clone this repository or download the zip version and unzip it
    2. Open the terminal in your application
    3. Create the .env file from the example: $ cp .env.example .env
    4. Replace AUTH_TOKEN_SECRET with your own secret: $ openssl rand -base64 32
    5. Type the command: $ docker compose up
    6. Wait until all the containers are up and running
    7. The application is up! http://localhost:8080

If you're not using Docker but have JDK 21 and Maven 3.9.x installed, follow these steps to start the application:

    1. Clone this repository or download the zip version and unzip it
    2. Make sure PostgreSQL and MongoDB are up and running
    3. Open the terminal in your application
    4. Create the .env file from the example and fill in your credentials: $ cp .env.example .env
    5. Type the command: $ ./mvnw spring-boot:run
    6. Wait until the application completely starts
    7. The application is up! http://localhost:8080

## 🔐 Environment variables

The values are read from the `.env` file, which must not be committed. Without the required variables, Docker Compose does not start.

| Variable | Description | Default |
|---|---|---|
| `DB_USERNAME` | PostgreSQL user | required |
| `DB_PASSWORD` | PostgreSQL password | required |
| `MONGO_USERNAME` | MongoDB user | required |
| `MONGO_PASSWORD` | MongoDB password | required |
| `AUTH_TOKEN_SECRET` | Secret used to sign the JWT tokens | required |
| `DB_URL` | PostgreSQL JDBC URL (without Docker) | `jdbc:postgresql://localhost:5432/product-reviews-db` |
| `MONGO_HOST` | MongoDB host (without Docker) | `localhost` |
| `MONGO_PORT` | MongoDB port (without Docker) | `27017` |

The database credentials are only applied when the volumes are created. To change them afterwards, recreate the volumes with `docker compose down -v`, which deletes the data.

## 🖼️ Cloudinary Service

To use cloudinary service in this application, you'll need to create an account on Cloudinary. For that, you can follow the instructions on this link: https://cloudinary.com/ 

Then, populate the fields below in the `.env` file with your cloudinary credentials:

```bash
# Cloudinary configs
CLOUDINARY_NAME=<your-cloudinary-name>
CLOUDINARY_KEY=<your-cloudinary-key>
CLOUDINARY_SECRET=<your-cloudinary-secret>
```

## 🧪 Tests and static analysis

The integration tests need Docker running, since PostgreSQL and MongoDB are started with Testcontainers.

    Tests: $ ./mvnw verify
    SpotBugs: $ ./mvnw compile spotbugs:check

Both run on GitHub Actions for every pull request.

## 📄 Documentation

Springdoc OpenAPI was used to document this API. You can access the documentation at the link below after starting the application:
`http://localhost:8080/swagger-ui/index.html`

    Note: The POST and PUT endpoints at http://localhost:8080/api/v1/products do not work in Swagger. For these, use Postman or another HTTP request tool.

## 💻 Project used technologies

- Java 21
- Maven 3.9.x
- Spring Boot, JPA and Security
- Docker
- PostgreSQL
- FlyWay
- MongoDB
- Swagger
- Jib for docker images
- Testcontainers
- SpotBugs
- GitHub Actions
