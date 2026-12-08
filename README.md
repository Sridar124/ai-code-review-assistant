# AI Code Review Assistant

An AI-powered code review backend built using **Java 21, Spring Boot, and Groq API**. This application analyzes source code through a REST API and generates structured code review reports containing quality scores, potential bugs, complexity analysis, security observations, and improvement suggestions.

## 🚀 Live Deployment

**Live API Base URL:**  
https://ai-code-review-assistant-fkdj.onrender.com

**Code Review Endpoint:**  
`POST https://ai-code-review-assistant-fkdj.onrender.com/api/reviews`

**Deployment Platform:** Render  
**Containerization:** Docker

> This project provides a backend REST API. Use Postman or another API client to submit code for review.

---

## ✨ Features

- AI-powered source code analysis using Groq API
- Automated code quality scoring
- Potential bug identification
- Time and space complexity analysis
- Performance issue detection
- Security vulnerability analysis
- Corrected code generation
- Actionable code improvement suggestions
- Structured JSON API responses
- Rule-based checks for TODO comments and `System.out.println` statements
- Credential masking before sending source code to the AI service
- Request validation and error handling

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java 21 | Backend Programming |
| Spring Boot | Backend Framework |
| Groq API | AI Integration |
| REST API | API Communication |
| Jackson | JSON Processing |
| Maven | Build Tool |
| Jakarta Validation | Request Validation |
| Docker | Application Containerization |
| Render | Cloud Deployment |
| Postman | API Testing |
| Git & GitHub | Version Control |

## ⚙️ How It Works

1. The client submits source code and its programming language through the REST API.
2. Spring Boot validates the incoming request.
3. Rule-based checks identify TODO markers and `System.out.println` usage.
4. Recognized credential patterns are masked before external AI processing.
5. The Groq API analyzes the submitted source code using a structured review prompt.
6. The AI response is parsed into Java response models.
7. AI-generated suggestions and rule-based suggestions are combined.
8. The application returns the final code review as a structured JSON response.

## 🧠 Code Review Capabilities

The generated review includes:

- Code quality score
- Review summary
- Potential bugs
- Time and space complexity analysis
- Performance observations
- Security findings
- Code quality observations
- Improvement suggestions
- Corrected source code

The analysis is AI-generated and should be independently reviewed by developers before applying suggested changes.

## 🔐 Security

- Recognizes common credential patterns such as API keys, passwords, and tokens.
- Masks recognized secrets before sending submitted code to the Groq API.
- Masks recognized original secrets in generated review output.
- Treats submitted source code as untrusted input in the AI review prompt.
- Uses an environment variable for Groq API authentication.

**Security Note:** Secret masking is pattern-based and is not a substitute for a dedicated secrets scanner. AI-generated security findings should not be treated as a guarantee that code is secure.

## 📡 API Documentation

### Code Review Endpoint

| Property | Value |
|---|---|
| HTTP Method | POST |
| Endpoint | `/api/reviews` |
| Content-Type | `application/json` |
| Local URL | `http://localhost:8080/api/reviews` |
| Live URL | `https://ai-code-review-assistant-fkdj.onrender.com/api/reviews` |

### Sample Request

**Request Body:**

```json
{
  "language": "Java",
  "code": "public class Main { public static void main(String[] args) { System.out.println(\"Hello World\"); } }"
}
```

### Sample Response Structure

```json
{
  "language": "Java",
  "summary": "A minimal Java program that prints Hello World.",
  "qualityScore": 100,
  "complexityAnalysis": {
    "timeComplexity": "O(1)",
    "spaceComplexity": "O(1)",
    "algorithm": "Printing a constant string",
    "explanation": "Constant time and space usage.",
    "confidence": "HIGH"
  },
  "bugs": [],
  "performanceIssues": [],
  "securityFindings": [],
  "codeQuality": [],
  "suggestions": [],
  "correctedCode": "..."
}
```

*The response above illustrates the response structure. Actual AI-generated results may vary.*

### Request Validation

- Language is required.
- Code is required and cannot be blank.
- Language length is limited to 50 characters.
- Source code length is limited to 20,000 characters.
- Invalid requests return HTTP 400 Bad Request.

## 🐳 Docker Deployment

The application uses a multi-stage Docker build.

**Build process:**

1. Maven build stage compiles the Spring Boot application.
2. Runtime stage uses Eclipse Temurin Java 21 JRE.
3. The generated JAR is copied into the runtime image.
4. The application starts using the configured server port.

This allows the application to be built inside Docker without requiring a pre-existing local `target` folder.

## 💻 Installation and Local Setup

### Prerequisites

- Java JDK 21
- Git
- Maven (or Maven Wrapper)
- Groq API key

### Step 1: Clone the Repository

```bash
git clone https://github.com/Sridar124/ai-code-review-assistant.git

cd ai-code-review-assistant
```

### Step 2: Configure Groq API Key

Set your Groq API key as an environment variable.

**Windows PowerShell:**

```powershell
$env:GROQ_API_KEY = "your_groq_api_key"
```

Keep your API key private. Never commit API credentials to GitHub.

### Step 3: Run Tests

If the Maven Wrapper is available:

```powershell
.\mvnw.cmd test
```

Alternatively:

```bash
mvn test
```

### Step 4: Start the Application

Using Maven Wrapper:

```powershell
.\mvnw.cmd spring-boot:run
```

Alternatively:

```bash
mvn spring-boot:run
```

The application starts at:

`http://localhost:8080`

## 🧪 Testing and Verification

### Automated Tests

Latest local test execution:

| Metric | Result |
|---|---:|
| Tests Run | 11 |
| Failures | 0 |
| Errors | 0 |
| Skipped | 0 |
| Build Status | BUILD SUCCESS |

### Manual API Verification

The following scenarios were tested using Postman:

| Test Scenario | Result |
|---|---|
| Java code review | Passed |
| Python code review | Passed |
| SQL injection detection | Passed |
| Safe SQL query recognition | Passed |
| Complexity and performance analysis | Passed |
| HashSet optimization in corrected code | Passed |
| Hardcoded credential detection and masking | Passed |
| TODO and logging suggestions | Passed |
| Blank input validation | HTTP 400 |
| Sample prompt-injection attempt | Passed |
| Live Render API request | Successful |

Java and Python were manually tested. A single Python review request returned in approximately 2.45 seconds; this is an individual observation, not a performance benchmark.

## 📸 Project Screenshots

### 1. API Review Result

![AI Code Review Result](screenshots/code-review-result.png)

### 2. Detailed Code Review

![AI Code Review Details](screenshots/code-review-details.png)

## 📌 Current Limitations

- The project currently exposes a REST API and does not include a separate frontend UI.
- AI-generated analysis may vary between requests.
- AI findings and corrected code should be independently reviewed before production use.
- The application does not automatically execute or apply generated corrected code.
- The Render free instance may take some time to respond after periods of inactivity.

## 🔮 Future Enhancements

- Develop a frontend interface for submitting and reviewing code.
- Support additional programming languages.
- Introduce authentication and authorization.
- Add API rate limiting.
- Improve automated security scanning.
- Add monitoring and logging.
- Introduce CI/CD automation.

## 👨‍💻 Author

**SRIDAR L S**

- GitHub: [Sridar124](https://github.com/Sridar124)
- Project Repository: [AI Code Review Assistant](https://github.com/Sridar124/ai-code-review-assistant)

---

Developed as a practical project demonstrating Java backend development, REST API design, Docker containerization, cloud deployment, and AI integration.
