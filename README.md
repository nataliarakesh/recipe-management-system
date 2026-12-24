# Recipe Management System with AWS

A cloud-based platform for managing and sharing recipes. The backend is a Spring Boot REST API that uses Amazon Cognito for authentication, Amazon RDS (MySQL) for recipe data and Amazon S3 for recipe images.

> **Status:** this repository currently holds the project documentation only. The source code has not been added yet.

## Features

- Sign up and sign in through Amazon Cognito
- Create, view, update and delete recipes
- Recipe image upload to Amazon S3, with the image URL stored alongside the recipe
- Comments and ratings
- API documentation with Swagger UI

## Architecture

~~~
Client -> Amazon Cognito -> Spring Boot API (Amazon EC2)
                              |
                              |-- Controller -> Service -> Repository -> Amazon RDS (MySQL)
                              |
                              +-- Recipe images -> Amazon S3
~~~

## Tech stack

| Area | Technology |
| --- | --- |
| Backend | Spring Boot MVC, Spring Data JPA / Hibernate |
| Authentication | Amazon Cognito |
| Database | Amazon RDS (MySQL) |
| Image storage | Amazon S3 |
| Hosting | Amazon EC2 |
| API docs | Swagger UI |

## Main recipe endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/recipes` | Create a recipe (multipart form: recipe data and image) |
| GET | `/recipes` | List all recipes |
| GET | `/recipes/{recipeId}` | Get one recipe |
| PUT | `/recipes/{recipeId}` | Update a recipe |
| DELETE | `/recipes/{recipeId}` | Delete a recipe |

## Security

- Amazon Cognito authentication
- IAM least-privilege access
- HTTPS communication
- Input validation
- RDS security groups

## Future scope

- Recipe search and recommendations
- CloudFront CDN
- Admin dashboard
- Container deployment

## Team

| Member | Contribution |
| --- | --- |
| Aayush Sundaresan | Frontend, EC2 |
| Harish Kumar | Backend, RDS |
| Natalia Rakesh | Cognito, S3, deployment |
