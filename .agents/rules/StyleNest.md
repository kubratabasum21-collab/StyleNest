# StyleNest - Project Rules

## 1. Development Approach
- Work in small, manageable steps.
- Explain each change in simple language.
- Do not modify multiple files unnecessarily.
- Test each feature before moving to the next step.

## 2. API Naming
- Follow REST API conventions.
- Use meaningful resource-based endpoint names.
- Use appropriate HTTP methods such as GET, POST, PUT, PATCH and DELETE.
- Use clear API endpoints for products, users, cart and orders.

## 3. Data Validation
- Use Zod to validate incoming data.
- Return clear validation error messages.
- Never trust unvalidated user input.
- Validate user details, product information and order data.

## 4. Security
- Never commit passwords, API keys or secrets.
- Store sensitive values in environment variables.
- Keep .env out of Git.
- Use .env.example to document required environment variables.
- Protect user authentication and personal information.

## 5. Project Features
- Develop a fashion e-commerce website named StyleNest.
- Provide product listings with images, prices and descriptions.
- Include product categories for easy browsing.
- Implement shopping cart and order management.
- Create a simple and user-friendly interface.
- Maintain a consistent design across all pages.