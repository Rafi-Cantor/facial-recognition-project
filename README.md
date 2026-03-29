# Facial Recognition Project

## Overview
A facial recognition system that detects and identifies faces from uploaded images.

It gave me the opportunity to design a complete full stack solution, bringing together React, Flask, CI/CD and multiple AWS services.

## Architecture



#### Register New Face

- User uploads image and a name field via React frontend
- Flask API validates the image and uploads it to S3, storing the name as metadata
- S3 triggers a Lambda function on upload
- Lambda indexes face in Rekognition and stores the face ID and the associated name in DynamoDB

#### Recognise Face

- User uploads image via React frontend
- Flask API validates the image and Rekognition searches the face against the indexed collection
- The matching face ID is retrieved and mapped to corresponding name in DynamoDB
- The result is returned via the API and displayed in the UI

#### CI/CD

- GitHub Actions pipeline automates build and deployment of the Lambda function
- On merge to Main the workflow packages the code and deploys it to AWS Lambda

## Tech Stack
- React
- Playwright
- Flask
- GitHub Actions
- AWS Lambda
- AWS DynamoDB
- AWS S3
- AWS Rekognition

## Repos
- [Frontend](https://github.com/Rafi-Cantor/facial-recognition-frontend)
- [Backend](https://github.com/Rafi-Cantor/facial-recognition-backend)
- [Lambda](https://github.com/Rafi-Cantor/facial-recognition-lambda)