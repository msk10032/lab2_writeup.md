# 1. Initial Preparation

## 1.1 Python Environment Setup
I have never used Python for backend development in VSCode before. I don't know that I needed to configure environment variables and create a virtual environment for my programme, which are automatically set up in PyCharm.Following the documentation, I completed the configuration.
![Python Environment Setup](image-2.png)
![Python Environment Setup](image-3.png)

## 1.2 Vercel Deployment
Following the documentation, I registered a Vercel account and deployed directly by using GitHub link in Vercel. However, I encountered various types of failures. Later, based on the announcement, I used the Vercel CLI in the VSCode terminal to deploy.

![Vercel Deployment](image.png)
![Vercel Deployment](image-1.png)

## 1.3 Switching to PostgreSQL in Supabase

### 1.3.1 Initialize Database Tables
I registered a Supabase account and copied the table creation SQL from the GitHub project documentation to create the table. However, I encountered a failure because certain MySQL data types do not exist in PostgreSQL. Therefore, I had to modify the table creation SQL.

![Table Creation Error](image-4.png)

### 1.3.2 Connect to Cloud Database
This step took me a lot of time because the default connection URL in Supabase seems to require a subscription for domain resolution in an IPv4 environment. Finally, I switched to another connection method, but then I faced the dependency configuration and encoding issues. Eventually, I was able to resolve it.

![Database Connection](image-7.png)
![Database Connect Successfully](image-6.png)

## 1.4 Debugging in the Initial Setup Phase
I found that I had incorrectly configured the author's email in Git from `.com` to `.om`. As a result, after committing, Vercel recognized that the author had no permission to deploy. I made the correction in Git. With this fixed, I was able to focus on the development of the business features.

![Vercel Deployment](image-8.png)

# 2. AI Feature Integration

## 2.1 Getting GitHub AI API Key
Following the documentation, I obtained the API key and tested sending requests.
![ai demo](image-9.png)

## 2.2 Integrating AI Note Generation Feature
I used Copilot in VSCode for vibe coding. I first described the entire functionality for the AI to implement. Initially, it worked, but as I made incremental modifications, the entire system stopped functioning. So, I made it implement one small feature at a time, which solved the issue. However, the entire process was still time-consuming.
![AI Note Generation Feature](image-10.png)  
![AI Note Generation Feature](image-11.png)  
![AI Note Generation Feature](image-12.png)

## 2.3 Implementing AI Translation Feature
Before implementing this feature, I forgot to commit the previous changes! The AI nearly destroyed all my work, but luckily I was able to recover the files through the conversation history. Otherwise, this would have been a disaster.

## 2.3.1 Implementing AI Translation Feature
Using the same approach, I implemented the AI translation feature.

![AI Translation Feature](image-14.png)  
![AI Translation Feature](image-13.png)
